# Linux-to-Linux VDI Scanner Redirection

## Detailed Technical Architecture — gRPC over TCP/IP

**Project:** Tricerat-inspired scanner redirection  
**Topology:** One physical Linux computer with a Linux host and one or more Linux VMs/VDIs  
**Primary communication approach:** gRPC over HTTP/2 over TCP/IP, secured by mTLS  
**Scanner integration:** SANE on host; custom SANE backend inside each Linux guest  
**Status:** Proposed design; implementation and benchmarks pending

---

## 1. Objective and Problem

We want a scanning application **inside a Linux virtual machine** to access a **physical USB scanner connected to the Linux host** on the **same physical computer**. We do not want to depend on RDP, Citrix, or other remote-desktop virtual channels. The scanner stays owned by the Linux host; we redirect scanning operations and image data into the guest.

A VM is a separate operating-system environment, even when hosted on the same physical computer. The host and guest therefore need a communication method. Standard virtual TCP/IP networking is our cross-hypervisor baseline.

### High-level architecture

```text
                       ONE PHYSICAL COMPUTER
┌────────────────────────────────────────────────────────────┐
│ LINUX HOST                                                 │
│                                                            │
│ Physical USB Scanner                                       │
│         │                                                  │
│         ▼                                                  │
│ Scanner-specific SANE backend / libsane                    │
│         │                                                  │
│         ▼                                                  │
│ Host Scanner Agent (scanner control, session locking)      │
│         │                                                  │
│         ▼                                                  │
│ gRPC Server                                                │
│         ⇅  HTTP/2 over TCP/IP protected by mTLS            │
│         ⇅  Host-to-VM virtual IP network                    │
│   ┌────────────────────────────────────────────────────┐   │
│   │ LINUX VM / VDI                                     │   │
│   │ gRPC Client / Guest Agent                          │   │
│   │         ⇅                                          │   │
│   │ Local IPC (Unix domain socket)                     │   │
│   │         ⇅                                          │   │
│   │ Custom SANE Backend                                │   │
│   │         ⇅                                          │   │
│   │ Scanning Application (scanimage / Document Scanner)│   │
│   └────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

**Direction matters:** the guest sends scan commands to the host; the host returns image data to the guest. Every arrow denotes logical bidirectional communication, not a single one-way stream.

---

## 2. Component-by-Component Explanation

### 2.1 Physical Linux host

The host is the main Linux operating system installed on the computer. It owns the physically connected scanner and hosts the VM process. Examples include Ubuntu, Fedora and other Linux distributions with an appropriate hypervisor.

**Why needed:** We deliberately keep the scanner attached to the host rather than passing the entire USB device into one VM. This lets the host coordinate access across more than one guest.

### 2.2 SANE on the host

**SANE** stands for **Scanner Access Now Easy**. It is the standard scanner-access API/framework on Linux and other Unix-like systems. Applications call `libsane`; a scanner-specific backend talks to compatible hardware.

Typical operations:

| SANE operation | Responsibility |
|---|---|
| `sane_init()` | Initialize SANE |
| `sane_get_devices()` | Discover scanners |
| `sane_open()` | Open a selected scanner |
| `sane_get_option_descriptor()` | Inspect supported scan options |
| `sane_control_option()` | Set resolution, mode, and other options |
| `sane_start()` | Begin acquisition |
| `sane_get_parameters()` | Read frame and image metadata |
| `sane_read()` | Read image bytes |
| `sane_cancel()` | Cancel acquisition |
| `sane_close()` | Close the device |

**What SANE is not:** It is not the gRPC transport. SANE operates and exposes scanners; gRPC transfers our agent messages.

### 2.3 Host Scanner Agent

A custom C++ background service running on the Linux host. It includes:

- **Scanner manager:** wraps SANE calls and reads physical devices.
- **Device registry:** records scanners, capabilities, connection state.
- **Request handler:** validates requests such as listing devices or starting scans.
- **Session manager:** grants exclusive scan ownership and prevents competing VMs from interfering.
- **Image streamer:** attaches image metadata and transfers data in chunks.
- **gRPC server:** exposes well-defined RPC endpoints.

```text
Host Scanner Agent
 ├── gRPC Service
 ├── Request Handler
 ├── Session/Authorization Manager
 ├── Device Registry
 ├── Scanner Manager
 ├── libsane Adapter
 └── Image Streaming
```

For example, the host receives a request for 300-DPI color scanning, validates permissions and capabilities, reserves the device, calls SANE, and streams the result back.

### 2.4 TCP/IP

**IP (Internet Protocol)** handles addressing and routing between network interfaces. **TCP (Transmission Control Protocol)** provides an ordered, reliable byte stream between two endpoints.

Although both Linux systems run on **one physical computer**, the VM has its own network stack and virtual network interface. The host and guest can use IP addresses inside their virtual network; an internet connection is **not** required.

Illustrative only:

```text
Host virtual IP:  192.168.122.1
Guest virtual IP: 192.168.122.100
Host gRPC port:  50051
Guest connects to 192.168.122.1:50051
```

The actual network addresses and reachability depend on KVM/libvirt, VMware, VirtualBox, Hyper-V and the selected network mode. Guest-to-host reachability must be explicitly tested.

### 2.5 TCP sockets

A **socket** is the programming interface through which applications create and use network connections. With a raw TCP-socket design we would have to build our own message framing, commands, errors and stream management. With standard gRPC libraries, the framework manages the underlying TCP transport for us.

### 2.6 HTTP/2

**HTTP/2** is the application-layer protocol that standard gRPC uses over TCP. It can multiplex multiple logical streams over one TCP connection, allowing concurrent operations such as device discovery, status and image transfer. The gRPC library handles HTTP/2 framing; our scanner code does not need to implement it.

HTTP/2 multiplexing does **not** remove all TCP-level head-of-line blocking if packets are lost.

### 2.7 gRPC

**gRPC (gRPC Remote Procedure Calls)** is a framework allowing one application to invoke functions offered by another application. In our design, the **guest agent** calls methods on the **host agent**.

For example:

```text
Guest: ListScanners()           -> Host: scanner metadata
Guest: StartScan(300 DPI)       -> Host: streamed image chunks
Guest: CancelScan(scan_id)      -> Host: cancellation status
```

Common gRPC call patterns:

| RPC pattern | Meaning | Candidate use |
|---|---|---|
| Unary | One request and one response | Device discovery, capabilities |
| Server streaming | One request and a series of responses | Image data chunks |
| Client streaming | Series of requests and one response | Optional bulk upload |
| Bidirectional streaming | Both sides exchange streams | Future persistent commands/events |

**Recommended first version:** unary RPCs for discovery and control, and **server streaming** for image transfer. Bidirectional streaming can be introduced later as needed.

#### Example Protocol Buffers contract

```protobuf
syntax = "proto3";
package scanner;

service ScannerService {
  rpc ListScanners(Empty) returns (ScannerList);
  rpc StartScan(ScanRequest) returns (stream ScanChunk);
}

message Empty {}
message ScannerList {
  repeated string scanner_ids = 1;
}
message ScanRequest {
  string scanner_id = 1;
  int32 dpi = 2;
  string color_mode = 3;
}
message ScanChunk {
  bytes data = 1;
}
```

This is a **teaching example**, not a production contract. A production implementation needs authorization, scan IDs, errors, scanner option definitions, image metadata, frame/page boundaries, cancellation and device-session state.

### 2.8 Protocol Buffers (Protobuf)

Protobuf defines how structured messages are described and serialized. It is **not** a separate network channel. A common `.proto` contract generates client and server code so both agents agree on fields, data types and commands.

### 2.9 mTLS

**Mutual Transport Layer Security** secures gRPC transport. Both host and guest authenticate using certificates, and traffic is encrypted and integrity-protected.

mTLS proves an endpoint's identity, but it does **not** automatically establish which VM/user may use which scanner. The host's **authorization and session manager** must enforce those rules. Certificate provisioning, rotation and revocation need a deployment plan.

### 2.10 Virtual network between host and VM

The hypervisor exposes virtual network devices and connectivity. Our network-independent scanner logic remains the same across different hypervisors, but firewall rules, addressing and NAT/bridging modes can vary.

| Hypervisor | Standard virtual TCP/IP approach |
|---|---|
| KVM/QEMU | Supported if host/guest network connectivity is configured |
| VMware | Supported if host/guest network connectivity is configured |
| VirtualBox | Supported if host/guest network connectivity is configured |
| Hyper-V | Supported if host/guest network connectivity is configured |

Do **not** assume every default VM network allows direct guest-to-host access; verify it during installation.

### 2.11 Guest Scanner Agent

A C++ service running inside each Linux VM. Its responsibilities include:

1. Connect to and authenticate the host agent.
2. Discover authorized scanners and cache their capabilities.
3. Accept local requests from a custom SANE backend.
4. Forward scanning commands to the host via gRPC.
5. Receive image data/metadata and serve them to the SANE backend.
6. Handle disconnects, errors, cancellation and session cleanup.

```text
Guest Scanner Agent
 ├── gRPC Client
 ├── Connection Manager
 ├── Remote Device Cache
 ├── Scan Request Manager
 ├── Data Buffer / Stream Handler
 └── Local IPC Server
```

A connection drop may interrupt the physical scan; reconnection is not equivalent to automatic scan resumption.

### 2.12 Local IPC: Unix domain socket

**IPC** means inter-process communication. We can use a **Unix domain socket** inside the Linux guest between the custom SANE backend and the resident Guest Scanner Agent.

```text
Scanning App → Custom SANE Backend ⇄ Unix Socket ⇄ Guest Agent
```

This keeps network certificates, connection management and long-lived session logic out of the scanning application's process.

### 2.13 Custom SANE backend inside the guest

This is a SANE-compatible shared-library backend that makes a **remote scanner appear in ordinary SANE scanning applications**. It maps standard SANE calls to operations on the local guest agent:

| Application/SANE call | Guest backend action |
|---|---|
| Discover scanners | Ask guest agent for remote devices |
| Open scanner | Establish an authorized scanner session |
| Configure options | Validate/map scan settings |
| Start scan | Forward start request to host |
| Read image | Return image bytes received from host |
| Cancel scan | Send cancellation request |
| Close scanner | Release guest and host-side resources |

The backend must respect SANE image parameters, data formats, frame/page boundaries, error codes and call ordering. It exposes a **software scanning interface**, not necessarily a USB device.

### 2.14 Scanning application

A SANE-compatible application within the guest, such as `scanimage` or Document Scanner (Simple Scan), should display the remote scanner like another available SANE device. Users choose resolution or color and press **Scan**; the application does not directly interact with gRPC.

---

## 3. End-to-End Scan Sequence

```text
LINUX VM / VDI                                    LINUX HOST
──────────────                                    ──────────
Scanning App
    │
    ▼
Custom SANE Backend
    │ local Unix socket
    ▼
Guest Scanner Agent ---- ListScanners() ----------> Host Agent
Guest Scanner Agent <--- Device List -------------- Host Agent
    │
Scanning App: click Scan
    │
Backend → Guest Agent --- StartScan(options) -----> Host Agent
                                                  │
                                             Session lock
                                                  │
                                             SANE scanner
                                                  │
Guest Agent <========= Image chunk 1 ============= Host Agent
Guest Agent <========= Image chunk 2 ============= Host Agent
Guest Agent <========= Image chunk N ============= Host Agent
Guest Agent <--------- Scan completed ------------ Host Agent
    │
Custom SANE Backend
    │ image bytes + parameters
    ▼
Scanning App displays document
```

Detailed steps:

1. Host's SANE stack detects the physical scanner.
2. Host agent publishes scanner capabilities to authorized guests.
3. Guest agent connects via gRPC over virtual TCP/IP; mTLS authenticates both endpoints.
4. The guest scanning application discovers the device through the custom backend.
5. The user chooses scan options and starts scanning.
6. The backend forwards the request via local IPC to the guest agent.
7. Guest agent invokes a gRPC scan operation on host agent.
8. Host checks authorization, validates options and locks the scanner.
9. Host uses SANE to scan and reads image frames.
10. Host streams image metadata and chunks to guest; the guest makes them available through the SANE API.
11. Completion/error status reaches the application and the lock/session is released.

### Image streaming details

A scan may be several megabytes or more. Streaming chunks (for example an initial test size of **64 KiB**, to be tuned) avoids requiring one massive gRPC message. Required metadata includes dimensions, pixel format, bit depth, bytes per line, page/frame boundaries and completion/error state. Multi-page and ADF operation requires explicit frame transitions and robust cancellation.

---

## 4. The Communication Stack — What Is Above What?

```text
SCANNER APPLICATION LOGIC
  ├── SANE host device control
  ├── Custom gRPC scanner service
  └── Protobuf message definitions (data format)
                  │
                gRPC
                  │
                HTTP/2
                  │
                TLS/mTLS
                  │
                 TCP
                  │
                  IP
                  │
         Virtual network host ⇄ guest
```

- **SANE:** scanner API, not transport.
- **Protobuf:** message format, not transport.
- **gRPC:** application RPC and streaming framework.
- **HTTP/2:** gRPC's usual wire protocol.
- **mTLS:** encrypted/authenticated channel.
- **TCP:** reliable ordered byte delivery.
- **IP:** addressing/routing over virtual networking.

---

## 5. Proposed Codebase Structure

```text
scanner-redirection/
├── common/
│   ├── proto/scanner.proto
│   ├── models/
│   └── security/
├── host-agent/
│   ├── main.cpp
│   ├── grpc_server.cpp
│   ├── request_handler.cpp
│   ├── scanner_manager.cpp
│   ├── session_manager.cpp
│   ├── device_registry.cpp
│   └── sane_adapter.cpp
├── guest-agent/
│   ├── main.cpp
│   ├── grpc_client.cpp
│   ├── connection_manager.cpp
│   ├── scanner_registry.cpp
│   ├── scan_request_manager.cpp
│   └── ipc_server.cpp
├── sane-backend/
│   ├── backend.c
│   ├── scanner_options.c
│   ├── image_reader.c
│   └── ipc_client.c
├── deployment/
│   ├── host-service/
│   └── guest-service/
├── tests/
│   ├── unit/
│   ├── grpc/
│   ├── scanner/
│   └── integration/
└── CMakeLists.txt
```

**Suggested languages:** C++ for host/guest agents, C for SANE backend; CMake for build orchestration.

---

## 6. Development Roadmap

| Phase | Build | Success criterion |
|---|---|---|
| 1. Local scanning | SANE wrapper on host | Host scans one page using our code |
| 2. Virtual networking | Reachable host and VM endpoints | VM can connect to host test service |
| 3. gRPC protocol | `.proto`, generated stubs, host/guest agents | Guest can list devices and request a scan |
| 4. Remote image streaming | Streaming results + image metadata | Image received correctly within VM |
| 5. Application integration | Custom guest SANE backend + IPC | `scanimage`/GUI app can use host scanner |
| 6. Security | mTLS, authorization, access policy | Untrusted guest denied |
| 7. Multiple guests | Session locking + arbitration | Two VMs cannot corrupt one scan |
| 8. Reliability | Reconnect, cancellation, ADF/duplex, tests | Supported scanners work reliably |
| 9. Portability | KVM/VMware/VirtualBox/others | Verified across tested configurations |

### Initial Linux test commands

On the **host** with a SANE-compatible scanner:

```bash
scanimage -L
scanimage --format=png > test.png
```

Test host-to-guest virtual networking before implementing the gRPC connection. Addresses and firewalls depend on your VM environment.

---

## 7. Alternatives to Virtual Channels

| Communication approach | Architectural fit | When to use |
|---|---:|---|
| **gRPC over TCP/IP** | **9.5/10** | Primary portable production design |
| **VSOCK** | **9/10** | Optional direct host-guest transport on supported hypervisors |
| **SANE network protocol** | **8.5/10** | Fast functional proof of concept |
| **Raw TCP sockets + TLS** | **8/10** | Maximum protocol control, more custom work |
| **WebSocket + TLS** | **7.5/10** | Simple persistent messaging or browser integration |
| **Virtio-serial** | **7/10** | Hypervisor-specific host-to-guest integration |
| **QUIC** | **7/10** | WAN/unreliable links; limited local-VM benefit |
| **Shared memory** | **6.5/10** | Specialized performance tuning, platform-dependent |

Ratings are **subjective engineering suitability estimates**, not measured throughput or latency benchmarks. VSOCK is not universally available, and standard gRPC/TCP does not automatically run over VSOCK without transport integration.

---

## 8. Security and Reliability Checklist

- Authenticate host and guests with certificates; authorize per scanner and VM/user.
- Bind listening sockets only to intended interfaces; use firewall rules.
- Keep physical scanner ownership exclusively on host.
- Lock/reserve each scanner during a scan; correctly clean up on crash/disconnect.
- Validate scan capabilities, dimensions and data sizes before allocation.
- Support cancellation, timeouts and bounded image buffering.
- Preserve pixel format and frame/page metadata across transport.
- Test ADF, duplex, grayscale, RGB and interrupted scans.
- Test reconnection after VM restart; don't promise seamless scan resumption.
- Verify guest-to-host connectivity and installation separately for each hypervisor.

---

## 9. Final Recommendation

Use **SANE on the Linux host → Host Scanner Agent → gRPC/HTTP/2 over TCP/IP with mTLS → Guest Scanner Agent → Local IPC → Custom SANE Backend → Linux Scanning Application**.

The single most important milestone:

> **Click Scan inside the Linux VDI → request reaches the Linux host → scanner captures a page → image returns and appears inside the VDI.**

The design supports the goal of **one physical computer** with a **Linux host and Linux VM(s)** and does not require RDP/Citrix virtual channels. It must still be implemented and tested on real scanner and VM combinations.

---

## 10. Technical References

- SANE project: https://www.sane-project.org/
- SANE API documentation: https://sane-project.gitlab.io/standard/
- gRPC core concepts: https://grpc.io/docs/what-is-grpc/core-concepts/
- gRPC C++ docs: https://grpc.io/docs/languages/cpp/
- gRPC over HTTP/2 protocol: https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md
- libvirt networking: https://libvirt.org/formatnetwork.html
- Linux VSOCK manual: https://man7.org/linux/man-pages/man7/vsock.7.html
