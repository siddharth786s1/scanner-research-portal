# gRPC-Based Scanner Redirection: Linux Host → Linux VDI

**Document type:** Technical approach and architecture  
**Scope:** One physical computer running a Linux host and one or more Linux virtual machines (VDIs)  
**Goal:** Make a scanner connected to the Linux host usable from scanning applications inside a Linux VM, **without RDP/Citrix virtual channels or USB passthrough**.  
**Status:** Proposed architecture; core host-to-guest communication has been demonstrated in a prototype, but a custom guest SANE backend and full end-to-end hardware validation remain future milestones.

## 1. Problem statement

A USB scanner is plugged into the **base Linux host**. A user works in a **Linux VDI guest** on the same physical machine and needs to scan from an ordinary Linux application. The guest is isolated from the host's hardware, so it cannot simply use the host scanner as though it were attached to the VM.

We will keep hardware control on the host and redirect **scanner operations and image data** between two software agents over a virtual IP network.

## 2. Proposed architecture

```text
                    ONE PHYSICAL COMPUTER
┌──────────────────────────────────────────────────────────┐
│                        LINUX HOST                        │
│                                                          │
│   USB Scanner → SANE scanner backend → Host Scanner Agent│
│                                             │            │
│                                      gRPC server         │
│                                             ⇅            │
│                           HTTP/2 + TLS/mTLS + TCP/IP     │
│                                             ⇅            │
│                        VIRTUAL HOST–GUEST IP NETWORK     │
│                                             ⇅            │
│   ┌────────────────────── LINUX VDI ───────────────────┐  │
│   │                                     gRPC client   │  │
│   │                                          ⇅        │  │
│   │                                    Guest Agent    │  │
│   │                                          ⇅        │  │
│   │                               Local Unix socket  │  │
│   │                                          ⇅        │  │
│   │                               Custom SANE Backend│  │
│   │                                          ⇅        │  │
│   │                               Scanning Application│ │
│   └───────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

**Direction matters:** Scan commands travel from the VM **to** the host. Scanner results and image chunks travel from the host **to** the VM. The drawing shows a logical bidirectional path rather than a strict process call stack.

## 3. What each technology does

| Technology/component | Role | Simple explanation |
|---|---|---|
| **SANE** | Scanner access on the Linux host | Detects compatible scanners, configures options, starts scanning, and reads image bytes. |
| **Host Scanner Agent** | Hardware-side service | Receives requests, checks access and device availability, calls SANE, and streams images. |
| **gRPC** | Application-to-application communication | Defines callable operations such as `ListScanners`, `StartScan`, and `CancelScan`. |
| **Protocol Buffers** | Message schema/serialization | Defines the structure of requests, responses, and streamed scan chunks. |
| **HTTP/2** | gRPC wire transport | Carries individual RPCs and streams over a multiplexed connection. |
| **TCP** | Reliable byte transport | Delivers an ordered stream of bytes between host and guest. |
| **IP** | Network addressing/routing | Connects the Linux VM's virtual network interface to a reachable host endpoint. |
| **TLS / mTLS** | Transport security | Encrypts traffic; mTLS additionally authenticates both agents with certificates. |
| **Guest Scanner Agent** | VM-side service | Calls host gRPC methods, manages connectivity, and delivers scan data locally. |
| **Custom guest SANE backend** | App integration | Makes the remote scanner visible through the normal SANE API within the VM. |
| **Local Unix-domain socket** | In-guest IPC | Connects the custom SANE backend to the guest agent without another network hop. |

### The communication stack

```text
Our scanner command / image chunks
            ↓
gRPC RPCs and streaming
            ↓
Protocol Buffers messages (serialized payloads)
            ↓
HTTP/2 frames and streams
            ↓
TLS / mTLS (when enabled)
            ↓
TCP
            ↓
IP over the host–VM virtual network
```

Protocol Buffers defines **message content**, not a separate network layer. Most conventional gRPC implementations use HTTP/2 over TCP; gRPC itself does not operate the scanner.

## 4. How a scan works: step by step

1. **Host initialization:** The host agent starts and discovers available physical scanners using SANE.
2. **Guest connects:** The guest agent establishes a gRPC connection to the host service using a reachable address and port, e.g. `192.168.122.1:50051` (illustrative only). In a production system this connection is authenticated and encrypted.
3. **Discovery:** The guest agent calls `ListScanners`; the host returns only the devices that guest is allowed to use.
4. **Application opens device:** A Linux scanning application calls the VM's custom SANE backend; the backend asks the guest agent to open a scanner session.
5. **Option setup:** The user selects settings such as resolution and color mode. The guest passes these options to the host.
6. **Scan request:** The guest sends `StartScan` over gRPC. The host verifies permissions and locks the physical scanner for that session.
7. **Physical scan:** The host invokes SANE operations (`sane_start`, `sane_get_parameters`, and `sane_read`) against the local scanner.
8. **Image delivery:** The host streams metadata and image bytes in chunks through gRPC. The guest agent passes them to the SANE backend, which returns data in the format expected by the scanning application.
9. **Completion:** The scan finishes, all frames/pages are correctly delimited, the device lock is released, and the application displays or saves the document.
10. **Failure handling:** On timeouts, disconnection, cancellation, or device errors, the agents report an accurate status and release resources. A physical scan is not automatically resumable after a dropped connection.

### Request–response example

```text
Linux VM / Guest Agent                 Linux Host / Host Agent
          |                                        |
          |────── ListScanners ──────────────────►|
          |◄───── AvailableScanners ──────────────|
          |────── OpenScanner ───────────────────►|
          |◄───── SessionID ──────────────────────|
          |────── SetOptions(300 DPI) ───────────►|
          |────── StartScan(SessionID) ──────────►|
          |◄═════ Scan metadata ══════════════════|
          |◄═════ Image chunk 1 ══════════════════|
          |◄═════ Image chunk 2 ══════════════════|
          |◄═════ End-of-frame / completion ──────|
          |────── CloseScanner ──────────────────►|
```

The application-to-backend and backend-to-guest-agent interactions are omitted from this sequence for clarity.

## 5. Host scanner agent: internal structure

```text
Host Agent
├── gRPC Service
│   ├── ListScanners
│   ├── OpenScanner
│   ├── GetCapabilities / SetOptions
│   ├── StartScan (stream chunks)
│   ├── CancelScan
│   └── CloseScanner
├── Authentication + Authorization
├── Session Manager + Device Locking
├── Scanner Registry
├── SANE Adapter (libsane)
└── Streaming / Error Handler
```

**Why:** The agent separates device-specific behavior from networking and isolates access when more than one VM attempts to scan.

## 6. Guest agent and SANE backend

```text
Linux scanning application
         ⇅ SANE API
Custom SANE backend (loaded by the app)
         ⇅ local IPC / Unix-domain socket
Guest Scanner Agent
         ⇅ gRPC client over virtual TCP/IP network
Host Scanner Agent
```

The **guest agent** owns network connectivity, retries, scanner discovery cache, and scan-session tracking. The **custom SANE backend** handles standard application calls such as `sane_get_devices`, `sane_open`, `sane_control_option`, `sane_start`, `sane_read`, and `sane_cancel`.

The custom backend does **not** need to impersonate a physical USB device. It exposes a *SANE-compatible scanner*, which is sufficient for SANE-aware Linux applications.

## 7. Does the VDI need the Linux host IP address?

**For direct gRPC over TCP/IP, the VM must be able to reach a host network endpoint.** That endpoint can be specified using an IP address or resolvable hostname; users do not need to enter it manually if we supply discovery or configuration.

Example addresses (not universal):

| System | Example endpoint |
|---|---|
| Host-side virtual NIC | `192.168.122.1` |
| Linux guest virtual NIC | `192.168.122.100` |
| Host gRPC listening port | `50051` |
| Guest target | `192.168.122.1:50051` |

Notes:
- The connection can remain entirely **inside the physical computer's virtual network**; no internet or public host IP is required.
- The exact routing and firewall rules depend on KVM/QEMU, VMware, VirtualBox, Hyper-V, and the selected VM network mode.
- `127.0.0.1` inside the guest ordinarily identifies the **guest itself**, not the Linux host.
- In production, allow only authorized guest connections; do not expose an unauthenticated scan service broadly.

## 8. Demo and prototype milestones

| Milestone | What to build | Success condition |
|---|---|---|
| **A — Host-only scan** | Host SANE integration | Physical scanner can scan locally. |
| **B — Virtual networking** | Host listener, guest client | Guest can connect to a host gRPC endpoint. |
| **C — gRPC scan demo** | Host and guest agents | Guest requests a scan and saves the returned image. |
| **D — Security** | TLS/mTLS and per-guest authorization | Unauthorized clients cannot scan. |
| **E — Native VM app integration** | Custom SANE backend + IPC | A SANE-aware application inside the guest discovers and operates the host scanner. |
| **F — Reliability** | Sessions, cancellation, locking, reconnect handling | Multiple VM scenarios and failures are handled correctly. |

A **mock-scanner mode** is useful for testing milestones B–D without physical hardware. It validates communication but not scanner compatibility. A working remote image transfer also does **not** prove native Linux application's SANE integration until milestone E is complete.

## 9. Example project layout

```text
linux-vdi-scanner/
├── proto/
│   └── scanner.proto
├── host-agent/
│   ├── grpc_service/
│   ├── scanner_manager/
│   └── sane_adapter/
├── guest-agent/
│   ├── grpc_client/
│   ├── connection_manager/
│   └── ipc_server/
├── guest-sane-backend/
│   ├── backend.c
│   └── ipc_client.c
├── security/
├── scripts/
├── tests/
└── README.md
```

## 10. Virtualization-platform portability

The **application protocol** is hypervisor-independent because it uses ordinary TCP/IP; the **network configuration** is not identical across hypervisors. We must verify connectivity per platform and VM network mode.

**Optional transport alternative:** On supported host/guest virtualization stacks, `AF_VSOCK` can provide host-to-guest socket connectivity without IP addressing. Standard gRPC-over-TCP is still the primary portable implementation; a VSOCK-based approach requires a compatible transport adapter and separate security design.

## 11. Key design decisions and boundaries

- **Chosen default:** gRPC over HTTP/2/TCP/IP with TLS/mTLS, SANE on host, custom SANE backend in guest.
- **No RDP virtual channel:** Scanner traffic uses an independent virtual network connection.
- **No direct USB passthrough required:** Host retains the scanner; guest receives scanner operations and images.
- **Application compatibility:** Target SANE-aware guest applications first; other application APIs require separate integration.
- **Data formats:** The guest backend must preserve required frame metadata, bytes-per-line, image-depth, pixel format, page boundaries, and error semantics.
- **Multiple VMs:** Implement per-guest authorization and physical-device locking; discovery does not imply simultaneous scanning.
- **Security:** mTLS authenticates agents, while explicit authorization defines which VM/user may use which scanner.
- **Performance:** Chunk size, raw versus encoded image transport, buffering, and flow control must be measured on real scans.

## 12. Summary

**Our product flow:**

```text
USB Scanner
   ↓
Host Linux SANE
   ↓
Host Scanner Agent
   ⇅  gRPC + HTTP/2 + TLS/mTLS + TCP/IP
Virtual host–guest IP network
   ⇅
Guest Scanner Agent inside Linux VDI
   ⇅  Local IPC
Custom SANE Backend
   ⇅
Linux Scanning Application
```

**Plain-language takeaway:** SANE knows *how to scan*. gRPC knows *which scanner command or image data to exchange*. HTTP/2 organizes those exchanges. TCP/IP moves the bytes between the VM and host, and mTLS protects the connection.

## Reference documentation

- gRPC introduction and concepts: https://grpc.io/docs/what-is-grpc/introduction/
- gRPC core concepts: https://grpc.io/docs/what-is-grpc/core-concepts/
- Protocol Buffers: https://protobuf.dev/overview/
- SANE project: https://www.sane-project.org/
- SANE standard API: https://sane-project.gitlab.io/standard/1.03/api.html
- libvirt networking: https://libvirt.org/formatnetwork.html
- Linux VSOCK manual: https://man7.org/linux/man-pages/man7/vsock.7.html
