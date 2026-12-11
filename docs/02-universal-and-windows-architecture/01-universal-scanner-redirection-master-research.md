# Universal Scanner Redirection for Virtual Desktops
## Master Research, Architecture, Isolation, Protocols, Competitors, Prototype, and Test Plan

> **Version:** 1.0  
> **Compiled:** 10 December 2026  
> **Primary implementation:** Linux physical host → Linux virtual machine (VDI) on the same computer  
> **Expanded research target:** Windows physical host → Windows VDI, plus potential cross-OS adapters  
> **Reference product:** Tricerat ScrewDrivers  
> **Recommended custom transport:** gRPC over HTTP/2 over TCP/IP with mutual TLS (mTLS)  
> **Source basis:** Five Markdown files and the runnable prototype ZIP/README created earlier in this conversation; links in §22.  
> **Evidence key:** **DOCUMENTED** = supported by cited project source or linked vendor documentation; **PROPOSED** = our engineering design; **DEMO** = functionality implemented by the accompanying Python prototype; **UNVERIFIED** = requires vendor or lab confirmation.

---

## Executive summary

We are designing scanner redirection so a scanning application inside a virtual machine can use a physical scanner connected to the **base operating system on the same physical computer**, without passing through the whole USB device and without depending on an RDP/Citrix virtual channel.

The base OS owns the scanner. A **Host Scanner Service** controls it. A **Guest Scanner Service** inside each VM connects to that host over a VM-to-host network. A guest-side scanner interface makes the remote scanner visible to ordinary applications. For Linux, this interface is a **custom SANE backend**; for Windows it can be a **virtual TWAIN data source**, with WIA support as separate later engineering work.

The startup policy is important: **the host service starts at host boot; guest service connects outbound at guest boot; machine authentication and scanner registration happen before anyone clicks Scan**. A user scan then uses an established authenticated connection. Multiple VMs can stay connected, while access to a physical scanner is serialized and every user's data is isolated.

**Recommended decision:** retain **gRPC over TCP/IP as the primary portable communication path**, support a future optional `vsock` transport where the hypervisor supports it, and use **SANE/SANED or eSCL** as an external baseline rather than pretending they provide complete multi-user VDI isolation.

**Current status:** A Python gRPC prototype exists with a mock scanner, a host-side `scanimage`-based adapter, a guest command-line client, image streaming, demo mTLS, and four automated tests. It does **not** yet implement a guest SANE backend, native Windows scanning, enterprise authorization, automatic startup persistence, or independently verified multi-user isolation.

### Scope in one view

| Concern | Linux phase | Windows phase |
|---|---|---|
| Physical scanner and base host | Linux host, SANE device interface | Windows host, WIA/TWAIN/driver integration |
| Guest | Linux VM, SANE-compatible app | Windows VM, TWAIN-compatible app |
| Communication | gRPC + Protobuf + HTTP/2 + TCP/IP + mTLS | Reuse same protocol and security design |
| Guest scanner facade | Custom SANE backend | Virtual TWAIN data source; WIA later |
| Startup | `systemd` host and guest services | Windows Services and per-user helpers |
| Isolation | VM certificate + verified user identity + job authorization | VM certificate + Windows SID/logon token + job authorization |
| State of work | Prototype backbone exists; end-user integration pending | Research/architecture only |

---

## 1. Problem, purpose and boundaries

### 1.1 The real deployment topology

There is **one physical computer**, not necessarily two separate PCs:

```text
ONE PHYSICAL COMPUTER
+-------------------------------------------------------------+
| BASE LINUX HOST                                             |
|  Physical USB / locally attached scanner                     |
|      -> SANE -> Host Scanner Service                         |
|                                                             |
|  Hypervisor + virtual network                                |
|      |                                                      |
|      +--> LINUX VDI 1: Guest Agent -> SANE -> Scanning App   |
|      +--> LINUX VDI 2: Guest Agent -> SANE -> Scanning App   |
|      +--> LINUX VDI N: Guest Agent -> SANE -> Scanning App   |
+-------------------------------------------------------------+
```

The user inside a Linux VDI should be able to discover the scanner, choose supported scan settings, initiate/cancel scans, and receive the resulting image as if the scanner were available to that Linux session. The scanner stays owned by the base host.

### 1.2 What this solution is not

- Not RDP/ICA/HDX/Blast *virtual-channel* dependence.
- Not mandatory USB passthrough or forwarding a complete USB device into the guest.
- Not necessarily an Internet or DMZ service: the default is a **local virtual network on the same host**.
- Not automatically a product that works on every hypervisor, scanner, Linux distribution, or Windows application without testing.
- Not the same as printing; Tricerat printer-spooler findings cannot automatically be attributed to scanner code.

### 1.3 Primary product requirements

| ID | Requirement | Target behavior |
|---|---|---|
| R-01 | Host ownership | Scanner driver stays on base OS |
| R-02 | Session independence | Scan redirection works without an active RDP virtual channel |
| R-03 | Startup registration | Services connect/discover/authorize before scan is requested |
| R-04 | Scanner visibility | Compatible guest apps see a scanner facade |
| R-05 | Scan operations | Discovery, settings, start, image stream, cancel, close |
| R-06 | Multi-VM support | Multiple guest agents can connect simultaneously |
| R-07 | Multi-user security | Verified user-to-VM-to-scan binding, no cross-session image leakage |
| R-08 | Device arbitration | Exclusive scan ownership, busy response or fair bounded queue |
| R-09 | Recovery | Reconnect, device changes, timeout and cleanup without hidden duplication |
| R-10 | Platform portability | VM-to-host TCP/IP first; hypervisor-specific extensions optional |
| R-11 | Auditability | Record access decision and job outcome without logging document content |
| R-12 | Windows expansion | Reuse transport; swap scanner and virtual-device adapters |

---

## 2. Terminology and the technology stack

| Item | Plain-English meaning | Our role |
|---|---|---|
| **SANE** | Linux scanner framework | Operates physical scanner on Linux host |
| **SANE backend** | Plugin implementing scanner API | Physical scanner plugin on host; custom network facade in Linux guest |
| **WIA** | Windows Image Acquisition | Windows host scanner API, possible guest integration |
| **TWAIN** | Scanner API/ecosystem used by many Windows apps | Host integration and planned Windows guest virtual data source |
| **gRPC** | RPC framework: one program invokes defined operations on another | Commands, events and image streaming |
| **Protobuf** | Defines and serializes typed request/response messages | Shared wire contract, not an extra transport |
| **HTTP/2** | Multiplexed request/stream protocol | Transport used by conventional gRPC |
| **TCP** | Reliable, ordered byte stream | Reliable link between guest and host |
| **IP** | Addressing/routing | Virtual guest-host network endpoints |
| **mTLS** | TLS where both ends authenticate certificates | Guest/host machine identities and encrypted traffic |
| **Unix domain socket** | Local process-to-process communication on Linux | Guest SANE backend ↔ guest agent |
| **Named pipe** | Local IPC commonly used on Windows | Guest virtual TWAIN / per-user helper ↔ guest service |
| **VSOCK** | Host-guest socket addressing without regular IP | Optional future transport, support depends on hypervisor |
| **Virtual channel** | Logical data channel within RDP/ICA/etc. | Competitor baseline; not primary transport |

**Layering, correctly understood:**

```text
Scanner request / image metadata / image bytes
        -> gRPC request/stream (Protobuf message payloads)
        -> HTTP/2 frames and streams
        -> mTLS (encryption and peer authentication)
        -> TCP (reliable byte stream)
        -> IP (virtual guest-host network)
```

SANE/WIA/TWAIN sit at the **scanner integration boundary**, not in the network transport stack. A gRPC server does not discover a scanner unless our code explicitly connects it to SANE/WIA/TWAIN. **mTLS authenticates machines, not automatically human users.**

---

## 3. Rank 1 architecture: Linux host → Linux VDI

### 3.1 Component topology — PROPOSED

```mermaid
flowchart TB
  subgraph P[One physical computer]
    subgraph H[Linux Base Host]
      D[Physical scanner] --> SD[Host SANE backend / libsane]
      SD --> HA[Host Scanner Agent]
      HA --- REG[Device Registry]
      HA --- POL[AuthZ / Session Manager]
      HA --- LOCK[Scanner Lease + Worker Manager]
      HA --- SRV[gRPC Server]
    end
    subgraph VM[Linux VDI / Guest]
      APP[SANE-compatible scanning application] <--> BE[Custom SANE backend]
      BE <-->|Local Unix socket| GA[Guest Scanner Agent]
      GA --- CLI[gRPC Client + reconnect manager]
    end
    CLI <-->|Persistent mTLS gRPC over virtual TCP/IP| SRV
  end
```

**Direction:** the **guest initiates the TCP connection outbound** toward the host listener; control requests go guest → host, and scanned image data returns host → guest on established connections. Diagrams with double arrows represent data direction, *not* two separately opened TCP sessions.

### 3.2 Responsibilities

**Physical scanner and SANE host adapter** — discover hardware, enumerate options, set resolution/color/ADF if supported, start scan, read bytes, cancel, report exact device errors. In initial Python proof-of-concept, the host calls `scanimage` rather than directly linking to `libsane`.

**Host Scanner Service** — expose the authenticated gRPC endpoint, keep a device registry, authorize VM/user access, hold scan leases, schedule physical scans, apply limits, handle image framing and record audit events.

**Guest Scanner Service** — auto-start, connect outbound, keep machine identity credentials, cache authorized scanner metadata, attach to a long-lived gRPC control stream, reconnect with backoff, route calls to the correct local user session.

**Custom guest SANE backend** — implement expected `sane_init`, `sane_get_devices`, `sane_open`, option descriptors and controls, `sane_start`, `sane_get_parameters`, `sane_read`, `sane_cancel`, `sane_close`; use local IPC to talk to the guest service. Keep it thin because it is loaded within applications.

**Scanning application** — uses ordinary SANE APIs; should not need to know the scanner is remote. Compatibility requires correct options, error codes, frame/page semantics, and byte format.

### 3.3 Why the design is ranked first

A gRPC service provides schema versioning, unary RPCs, client/server/bidirectional streaming, cancellation and error status rather than requiring a homegrown TCP framing format. TCP/IP is broadly available in KVM/QEMU, VMware, VirtualBox and similar VDI virtualization environments when the virtual network is configured correctly. The original research assigned this architecture a **subjective 9–9.5/10 suitability rating**; that is not a measured speed, reliability or security benchmark.

---

## 4. Client/server topology, IPs and ports

### 4.1 Default network direction — PROPOSED

```text
Linux VM / gRPC client              Linux Host / gRPC server
192.168.122.100:ephemeral  ------> 192.168.122.1:50051
             TCP connect + mTLS + HTTP/2
        StartScan -------------------------->
        <----------------------- Image chunks
        (responses on same existing connection)
```

All IPs and port `50051` above are **illustrative settings for our product, not Tricerat defaults**. The VM must know a reachable host address or discover a hostname/service endpoint. It does **not** need the host's public IP and Internet access is not required. User-visible manual address entry can be eliminated through enrollment/configuration or vetted discovery, but the TCP client still needs a resolved destination address.

| Path | Source | Destination | Firewall expectation |
|---|---|---|---|
| VM startup | Guest dynamic source TCP port | Host configured TCP listener, e.g. 50051 | Guest outbound and host inbound allowed |
| Image delivery | Host TCP server | Existing guest connection | Stateful established traffic allowed |
| Local Linux guest | SANE backend process | Unix socket owned by guest service | OS file permissions + `SO_PEERCRED` verification |
| Scanner hardware | Host agent/driver | Local scanner | Local device and driver permissions |

### 4.2 Restricted/DMZ environments

If security policy prohibits **inbound to the base host**, our chosen guest-outbound/host-inbound design **will not satisfy that policy**. Alternatives include **host-initiated outbound** to a permitted guest listener or an **approved relay/broker** with authenticated outbound connections on both sides. This changes connection setup and possibly the command-delivery protocol. Never call a VM-outbound connection “outbound only” for the host; it is inbound on the host.

### 4.3 VSOCK option

VSOCK can provide host-to-guest communication without conventional IP addresses on supported hypervisors. It is **not** the same as TCP, and conventional gRPC-over-TCP cannot be assumed to run over VSOCK unchanged. Keep our scanner request schema/logic separate from transport; treat VSOCK as a future transport adapter with its own compatibility/security tests.

---

## 5. Startup-first persistent connectivity

The user explicitly required **connection at startup, not first on Scan**.

```mermaid
sequenceDiagram
  participant P as Scanner
  participant H as Host Scanner Service
  participant G as Guest Scanner Service
  participant A as Guest Application
  Note over P,A: Phase 1: Linux base host starts
  H->>H: systemd starts; listener ready
  H->>P: SANE detect + query capabilities
  P-->>H: Scanner information
  Note over P,A: Phase 2: Linux VDI boots
  G->>G: systemd starts
  G->>H: Guest outbound TCP connection
  G->>H: mTLS peer authentication + registration
  G->>H: Open long-lived gRPC control stream
  H-->>G: Authorized devices + status
  Note over P,A: Phase 3: Ready / idle
  G->>H: Health checks / keepalive as configured
  H-->>G: Status changes / heartbeat result
  Note over P,A: Phase 4: User requests scan
  A->>G: Start scan through SANE facade
  G->>H: StartScan (authorized user context)
  H->>P: Acquire lock, configure + scan
  P-->>H: Raw scan data
  H-->>G: Image metadata and chunks
  G-->>A: Deliver image through SANE backend
  H->>H: Release lock + audit
  Note over G,H: Keep connection/session available for next scan
```

**Implementation choice:** use a long-lived control stream for registration/status; use a dedicated server-streaming scan RPC or another logical HTTP/2 stream for large image data. Both may share the same gRPC channel. Set deadlines, bounded keepalives, idle policies, exponential-backoff reconnects, and status re-synchronization. A *persistent logical session* does not imply the TCP connection can never fail.

**Startup failure behavior:** if guest boots before host agent, retry safely; if scanner is absent, show unavailable; on USB reattach, refresh registry; on guest restart, reauthenticate and restore scanner visibility; on a dropped stream during active scan, report incomplete scan and do not silently duplicate a physical scan.

---

## 6. Detailed scan workflow and image flow

### 6.1 Scan command flow

```mermaid
flowchart LR
  U[User clicks Scan] --> A[Guest scanning app]
  A --> B[Custom SANE backend]
  B -->|local IPC| C[Guest Agent]
  C -->|gRPC StartScan| D[Host Service]
  D --> E{Authorize and lease available?}
  E -->|No| F[PERMISSION_DENIED / BUSY]
  E -->|Yes| G[Host SANE adapter]
  G --> H[Physical scanner]
```

### 6.2 Image return flow

```mermaid
flowchart LR
  H[Physical scanner] --> S[Host SANE adapter]
  S --> AG[Host Service / image chunker]
  AG -->|Authenticated gRPC image stream| GG[Correct Guest Agent]
  GG -->|Local IPC with owner check| BE[Correct SANE backend session]
  BE --> AP[Correct application / user]
```

The host must carry pixel format, width, lines/frames, depth, bytes per line, page boundaries, sequence and status. The guest facade must return data in the representation its app API expects; a PNG-encoded file is not automatically a valid raw SANE read buffer.

### 6.3 Proposed API operations

| Operation | Purpose | Suggested RPC style |
|---|---|---|
| `RegisterGuest` / `OpenControl` | Authenticate registration; receive scanner updates | Bidirectional control stream |
| `ListScanners` | Return only guest-authorized devices | Unary |
| `GetCapabilities` | Device options, sizes, modes | Unary |
| `OpenScanner` | Create bounded scanner-access session | Unary |
| `SetOptions` | Validate/transform supported settings | Unary |
| `StartScan` | Acquire lock, scan, deliver metadata/image frames | Server-streaming or bidirectional |
| `CancelScan` | Cancel only caller-owned job | Unary or control event |
| `CloseScanner` | Release session/lease and resources | Unary |
| `Health` | Service/device health | Unary or control stream |

### 6.4 Example Protobuf contract (illustrative, not production-complete)

```protobuf
syntax = "proto3";
package scanner.v1;

service ScannerService {
  rpc ListScanners(ListScannersRequest) returns (ListScannersResponse);
  rpc StartScan(StartScanRequest) returns (stream ScanEvent);
  rpc CancelScan(CancelScanRequest) returns (OperationStatus);
}
message ListScannersRequest {}
message ScannerInfo { string id = 1; string name = 2; }
message ListScannersResponse { repeated ScannerInfo scanners = 1; }
message StartScanRequest {
  string scanner_id = 1;
  uint32 dpi = 2;
  string color_mode = 3;
  string client_request_id = 4;
}
message ScanMetadata {
  uint32 width = 1;
  uint32 height = 2;
  uint32 bit_depth = 3;
  string pixel_format = 4;
}
message ImageChunk { uint64 index = 1; bytes data = 2; }
message ScanEvent {
  oneof payload {
    ScanMetadata metadata = 1;
    ImageChunk chunk = 2;
    OperationStatus status = 3;
  }
}
message CancelScanRequest { string scan_id = 1; }
message OperationStatus { string code = 1; string detail = 2; }
```

**Important omissions:** enrollment, verified user assertion, opaque server-issued scan lease, multiple pages/frames, quotas, detailed errors, cancellation ownership, replay/idempotency safety, schema versions and capability negotiation. Do not use this snippet as a finished secure production API.

---

## 7. Multi-user, multi-VDI and server-side isolation

### 7.1 Security objectives

One scanner may be visible to multiple authorized VDIs, but only the correct caller should control it at any instant, and images must never cross user/session boundaries. Multiple users may either use **separate VMs** or **share one VM**; the latter requires stronger local guest-side identity routing.

### 7.2 Isolation architecture — PROPOSED

```mermaid
flowchart TB
  subgraph H[Host Scanner Service]
    T[gRPC mTLS endpoint] --> V[Validate VM machine identity]
    V --> U[Verify trusted user identity and policy]
    U --> SE[Scan Session Manager]
    SE --> L[Exclusive scanner lease + bounded queue]
    L --> W[Restricted scanner worker / SANE adapter]
    W --> PH[Physical scanner]
    SE --> R[Owner-bound image routing]
    SE --> AU[Security audit]
  end
  VM1[VDI 1 / User A] <-->|mTLS session A| T
  VM2[VDI 2 / User B] <-->|mTLS session B| T
  R -->|Only authorized A image| VM1
  R -->|Only authorized B image| VM2
```

### 7.3 The seven necessary boundaries

| Boundary | Mechanism | What it stops |
|---|---|---|
| VM identity | Unique mTLS certificate per enrolled guest | Unknown guest impersonation, subject to PKI controls |
| User identity | Linux `SO_PEERCRED` / login context; Windows SID/logon token | Untrusted app claiming another local user |
| Authentication-to-authorization binding | Server verifies policy for VM + user + scanner | Machine certificate granting unrestricted scanner use |
| Scan job isolation | Server-issued job/lease bound to owner and connection | Another user guessing/stealing a job ID |
| Hardware arbitration | Atomic per-scanner lease / mutex, timeout and cancellation | Concurrent operations colliding on scanner |
| Data routing | Stream owner checks, protected buffers/files and quotas | Wrong user receiving image chunks |
| Execution containment | Least-privilege workers, Linux `systemd` hardening/cgroups/seccomp where practical | Scanner driver failure affecting whole system |

**Security warning:** `SO_PEERCRED` verifies local Unix process credentials, not human identity across an untrusted guest. An untrusted/compromised guest with administrative privileges can subvert guest-local checks. For strong cross-VM tenant isolation, add host-verifiable signed identity assertions and protect the trust boundary. A random `session_id` is not permission by itself.

### 7.4 Two users, one scanner

```mermaid
sequenceDiagram
  participant A as VDI A / User A
  participant B as VDI B / User B
  participant H as Host Session Manager
  participant S as Scanner
  A->>H: StartScan - verified identity A
  H->>H: Allow + atomically acquire scanner lease
  H->>S: Scan A
  B->>H: StartScan - verified identity B
  H-->>B: RESOURCE_EXHAUSTED (busy) or queued
  S-->>H: A image
  H-->>A: Only A's image stream
  B->>H: Attempt read of A's scan ID
  H-->>B: PERMISSION_DENIED
  H->>H: Release lease and secure cleanup
```

### 7.5 Multi-user on a **single** Linux guest

The scanning application runs as the user; the SANE backend's Unix socket call reaches a guest service. The guest service should authenticate the local peer (UID, PID, socket permissions), resolve the trusted user/session context and avoid using one shared writable output directory. The host must verify a trustworthy user assertion or apply an explicit VM-bound policy. For Windows the equivalent is a per-user helper in the interactive logon session with token/SID verification and ACL-protected named pipes.

### 7.6 Device-lock lifetime and process isolation

Recommended default: **lock on scan start, release on completed/canceled/timed-out scan**, not for the entire idle VM session. An enterprise policy could choose long-lived ownership if there is a genuine workflow need. A worker subprocess per scan can improve crash containment, but a shared scanner still must be serially owned; process-per-job alone is not a security boundary.

### 7.7 Security audit example

```text
2026-12-10T10:00:00Z vm=vdi-001 user=uid:1001 scanner=desk-01 action=start decision=allow scan=opaque-job-id
2026-12-10T10:00:06Z vm=vdi-002 user=uid:1002 scanner=desk-01 action=start decision=busy
2026-12-10T10:00:14Z vm=vdi-001 user=uid:1001 scanner=desk-01 action=complete pages=1 status=success
```

Avoid logging image bytes, names/contents of private documents or secrets. Define retention, ownership, and secure destruction of temporary files.

---

## 8. Windows extension: host → Windows VDI

**Architecture compatibility:** gRPC/HTTP2/TCP/IP/mTLS/Protobuf can stay shared. **The scanner API and guest facade do not stay the same.** Windows uses WIA and TWAIN rather than Linux SANE for ordinary Windows scanning.

### 8.1 Windows-specific topology — PROPOSED

```mermaid
flowchart TB
  subgraph WH[Windows Physical Host]
    SC[Scanner] --> DR[WIA / TWAIN / vendor driver]
    DR <--> UH[Host per-user scanner helper]
    UH <--> HS[Windows Host Scanner Service]
    HS --- SM[AuthZ + session + locking + audit]
  end
  subgraph WG[Windows VDI]
    APP[Windows scan application] <--> TW[Virtual TWAIN data source]
    TW <--> GH[Guest per-user helper / named pipe]
    GH <--> GS[Windows Guest Scanner Service]
  end
  GS <-->|Persistent mTLS gRPC / TCPIP| HS
```

### 8.2 Why Windows host service alone is insufficient

Windows Services generally run in **Session 0**, isolated from interactive user desktops. A scanner's third-party TWAIN driver or acquisition UI may need an interactive user context. Therefore use a service to control policy/network/leases and a carefully scoped **host per-user helper** for driver/UI interactions when required. Do not assume every TWAIN driver can be operated safely from LocalSystem.

### 8.3 Guest-side virtual scanner

Start with **TWAIN Data Source** integration, particularly for applications that expect TWAIN. Add WIA-compatible integration only after confirming requirements; a virtual TWAIN data source is not automatically a WIA driver. Ensure 32-bit/64-bit TWAIN compatibility, driver UI behavior, scanner option parity, ADF/duplex, and application error semantics.

### 8.4 Windows session security

- Bind every request to guest VM certificate and **Windows user SID + logon session**, verified through trusted OS security contexts.
- Restrict named pipes with ACLs and impersonation/token checks where appropriate.
- Maintain one per-scanner lease at the host; never confuse a Windows `SessionId` with authorization.
- Require server-side policy and owner-bound image delivery; segregate per-user temporary storage.
- Treat Windows service isolation, interactive session isolation and scan job isolation as distinct layers.

### 8.5 Deployment combinations

| Host → Guest | Host scanner adapter | Guest scanner facade | Status |
|---|---|---|---|
| Linux → Linux | SANE | Custom SANE backend | Preferred build target; facade pending |
| Windows → Windows | WIA/TWAIN | Virtual TWAIN; WIA later | Future phase |
| Windows → Linux | WIA/TWAIN | Custom SANE backend | Conceptually possible; unimplemented |
| Linux → Windows | SANE | Virtual TWAIN/WIA facade | Conceptually possible; unimplemented |

---

## 9. Tricerat ScrewDrivers: competitor baseline and isolation research

### 9.1 Separate **documented Tricerat behavior** from internal inference

Tricerat's traditional scanning architecture uses remote desktop **virtual channels** such as RDP/ICA integrations. Tricerat also documents a **ScrewDrivers TCP/IP Client for Endpoint and Scanning when virtual channels are unavailable** and a Gateway using TCP port **4600** (with TLS 1.2 in the referenced v7 port guide). The exact scanner parity and session isolation over that Gateway require testing; **do not describe Tricerat as only virtual-channel-based**.

### 9.2 Conventional Windows topology (conceptual)

```text
Endpoint scanner -> Tricerat endpoint scanning component
             -> RDP / Citrix virtual channel (session associated)
             -> Windows RDS / VDI session-side component
             -> virtual TWAIN/scanner interface -> scanning application
```

Windows server environments have **Session 0 machine services** and separate **Session N user sessions**. In Tricerat printing research, `spoolsv.exe`, `PrintIsolationHost.exe`, ScrewDrivers print driver DLLs, mapped virtual print queues and per-user `DEVMODE` are relevant concepts. These details are **printing-specific** unless tested against the scanner implementation. A per-user `DEVMODE` is a settings structure, not complete security isolation.

### 9.3 Tricerat virtual-channel identifiers

The earlier analysis identified documented channel names `SCREW04`, `SCREWD4` (printing-related) and `VSCAN01` (scanning-related) in Tricerat's Citrix allow-list documentation. **A virtual-channel name is not a TCP port.** The allow-list confirms permitted executable/channel relationships, not an exact proprietary call graph or all Session 0 handle ownership.

### 9.4 Tricerat Windows isolation — what is demonstrated vs not

| Claim | Status / interpretation |
|---|---|
| Per-user/session printer assignment in Windows RDS | Documented Tricerat behavior |
| Windows shared spooler and optional printer-driver isolation | Windows printing mechanism; actual settings vary |
| Older print-server design launches per-print-job children | Historical Tricerat printing description; do not project onto all releases |
| Scanner virtual channel `VSCAN01` | Documented channel name |
| Exact Windows scanner process-per-job isolation | **Unverified** |
| Session 0 opens every scanner channel using print-job SessionId | **Unverified inference** |
| TCP/IP Gateway scanner lock/security parity to virtual-channel mode | **Requires lab validation** |

### 9.5 Tricerat comparison priorities

Evaluate session mapping, endpoint ownership, virtual TWAIN/WIA compatibility, scanner locking, concurrent sessions, reconnect, actual TCP client/Gateway scanning and Gateway security. Use vendor docs first, then authorized lab observations using Process Explorer/Procmon, TCPView, Wireshark, PowerShell, and relevant Tricerat diagnostics. Encrypted channels won't reveal payloads in ordinary packet capture; there is no basis to claim decryption or undisclosed packet structures.

---

## 10. Competitor classification: who uses virtual channels?

| Product / technology | Classification | Documented primary mechanism | Notes |
|---|---|---|---|
| **Tricerat ScrewDrivers (traditional)** | **Virtual channel** | RDP/ICA and supported remote-session integration | Session-associated scanning |
| **Tricerat TCP/IP Client / Gateway** | **No channel in this mode** | Independent TCP/IP Gateway, port 4600 | Scanner functionality documented; behavior/feature parity to evaluate |
| **FabulaTech Scanner for Remote Desktop** | **Virtual channel / remote-session integrated** | RDP/ICA/Blast/PCoIP/DCV plugins | TWAIN/WIA guest scanner interface |
| **TSScan** | **Virtual channel** | Microsoft RDP virtual channel | Windows/RDS-oriented |
| **Citrix scanner redirection** | **Session-integrated** | HDX/ICA scanner virtual transport | Platform and edition dependent |
| **Omnissa Horizon scanner redirection** | **Session-integrated** | Horizon supported remoting transport | Version and client compatibility must be checked |
| **RemoteScan** | **Not conclusively classified here** | Remote desktop scanning | Precise channel mechanics need vendor/lab verification |
| **NAPS2 Scanner Sharing** | **No RDP channel** | eSCL over HTTP/HTTPS | Network scanner sharing, not complete VDI middleware |
| **SANE/SANED** | **No RDP channel** | SANE network protocol over TCP/IP | Linux native |
| **AirSane** | **No RDP channel** | SANE-to-eSCL HTTP service | Linux host reference |
| **sane-airscan** | **No RDP channel** | eSCL/WSD SANE *client backend* | Not a server by itself |
| **scanservjs** | **No RDP channel** | SANE-backed web HTTP interface | Browser workflow, not virtual SANE facade |
| **VirtualHere, USB Network Gate, FlexiHub** | **No RDP channel required** | USB-over-network | Excluded from preferred scanner-level design |
| **Our planned architecture** | **No RDP channel** | gRPC + HTTP/2 + TCP/IP + mTLS | Proposed and partially prototyped |

**Caution:** A product may use several transports by version/deployment. The existence of a virtual scanner UI does not mean the product uses a remote desktop *virtual channel*. A vendor's lack of public gRPC documentation is not proof of all internal implementation choices.

### 10.1 Network-scanner protocol comparison

| Product | Scanner integration | Network application protocol | Port / note |
|---|---|---|---|
| SANE / SANED | Linux SANE | Native SANE network RPC/TCP | **6566 TCP** standard service |
| NAPS2 sharing | WIA/TWAIN or supported local drivers | eSCL over HTTP(S) | Configurable; NAPS2 guide lists HTTP 9801–9850 / HTTPS 9901–9950 ranges |
| AirSane | Linux SANE | eSCL over HTTP | Often 8090; verify config |
| scanservjs | Linux SANE | HTTP web service/API | Often 8080; verify config |
| sane-airscan | Client-side SANE integration | eSCL/WSD HTTP(S) | Target scanner/service port varies |
| Our design | SANE on Linux, WIA/TWAIN on Windows | gRPC over HTTP/2 and TCP | Example configurable **50051** |
| Tricerat Gateway | Proprietary gateway | TCP/IP + TLS | **4600** in referenced vendor port guide |

---

## 11. Alternative communication-mode rankings

These are **qualitative architecture scores for our same-host Linux VDI requirement**, not empirical performance benchmarks.

| Rank | Mode | Rough suitability | Why consider it | Main tradeoff |
|---|---|---:|---|---|
| 1 | **gRPC over TCP/IP (+ SANE)** | **9–9.5/10** | Portable structured commands and streaming | Need custom guest integration and authorization |
| 2 | **VSOCK** | **~9/10** on supported hypervisors | IP-less host/guest sockets | Hypervisor-specific, not automatically standard gRPC/TCP |
| 3 | **SANE network / SANED** | **~8.5/10** | Fast scanner-level baseline | Enterprise session security/control separate |
| 4 | **Raw TCP + TLS** | **~8/10** | Complete control | Own framing, protocol evolution and backpressure |
| 5 | **WebSocket + TLS** | **~7–8/10** | Persistent full-duplex communication | Design own scanner RPC semantics |
| 6 | **QUIC** | **~7/10** for local VM | UDP-based encrypted multiplexing | No proven same-host advantage, more integration |
| 7 | **Virtio-serial** | **~7/10** | Host/guest character-channel transport | Hypervisor integration |
| 8 | **Shared memory** | **~6.5–7/10** | Potential throughput | Synchronization, lifecycle, isolation complexity |

**Recommended experimental comparison:** measure connection setup, first-page latency, bytes/sec and CPU for gRPC/TCP, SANE networking and (where supported) VSOCK, with an identical scanner/workload; use no performance claims until measured.

---

## 12. Prototype: what has actually been built

**Accompanying artifact:** `Linux_VDI_gRPC_Scanner_Prototype.zip` with `linux-vdi-scanner-prototype/README.md`, Python source, `.proto` schema, mock PNG generator, SANE command adapter, demo scripts, certificates script and tests.

### 12.1 Implemented in existing educational demo — DEMO

| Feature | Actual demo status |
|---|---|
| gRPC service for scanner listing and streamed scan | Implemented |
| Protobuf message definitions | Implemented |
| Mock scanner generating marked PNG | Implemented |
| Host scanning via `scanimage` subprocess | Implemented, scanner hardware not validated here |
| Guest CLI lists device and saves PNG | Implemented |
| Basic scanner lock, invalid input and size guards | Implemented at prototype level |
| Demo mutual TLS | Implemented for host-to-VM tests |
| Four automated tests | Included; source README reports four tests passed |
| Automatic startup connection, device events, per-VM/user policy | **Not implemented** |
| Custom SANE backend in guest / normal scan app integration | **Not implemented** |
| Full scanner driver, ADF/duplex/multipage, robust reconnect | **Not implemented** |
| Windows WIA/TWAIN integration | **Not implemented** |

### 12.2 Run mock demo on one Linux machine

```bash
cd linux-vdi-scanner-prototype
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

In terminal one:

```bash
python -m scanner_rpc.host_agent --backend mock --bind 127.0.0.1:50051
```

In terminal two:

```bash
python -m scanner_rpc.guest_agent list
python -m scanner_rpc.guest_agent scan --scanner-id mock:scanner0 --dpi 300 --output demo.png
```

**Local-only plaintext is permitted in this mock example because it binds loopback. Never expose plaintext service to other VMs or networks.**

### 12.3 Run host-to-VM mTLS demo

On host, using the **actual VM-facing host IP** in place of `192.168.122.1`:

```bash
bash scripts/create_certs.sh 192.168.122.1
python -m scanner_rpc.host_agent --backend mock \
  --bind 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/host.crt --key certs/host.key
```

Copy to the guest **only** CA certificate and guest certificate/key using an approved secure method. **Never copy CA private key or host private key to the guest.** In the guest:

```bash
python -m scanner_rpc.guest_agent --target 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/guest.crt --key certs/guest.key list

python -m scanner_rpc.guest_agent --target 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/guest.crt --key certs/guest.key \
  scan --scanner-id mock:scanner0 --dpi 300 --mode Color --output guest-demo.png
```

Certificates here are short-lived **demo credentials**, not production PKI. Ensure the TLS host certificate has a SAN matching the host address/hostname actually dialed.

### 12.4 Real local scanner baseline

On Linux host only:

```bash
sudo apt install sane-utils   # Debian/Ubuntu example
scanimage -L
scanimage --format=png --output-file local-test.png
```

Then run host agent with `--backend sane` and the same TLS flags; inside guest list real device IDs and request a scan. Actual compatibility depends on the scanner backend and supported options.

### 12.5 Existing test command

```bash
python -m unittest discover -s tests -v
```

The existing four checks focus on device discovery, mock image transfer, invalid DPI and refusal of insecure non-loopback. They **do not prove** full physical scanner/VM interoperability or production isolation.

---

## 13. From prototype to product: service and code structure

```text
scanner-redirection/
├── proto/
│   ├── scanner.proto
│   └── scanner_error.proto
├── common/
│   ├── security/         # cert validation, policy metadata
│   ├── sessions/         # identities and job lifecycle
│   └── wire/             # message/frame codecs
├── linux-host/
│   ├── service/          # systemd host agent
│   ├── sane_adapter/     # libsane / scanimage baseline
│   ├── scheduler/        # scanner leases + queue
│   └── workers/          # optional restricted job processes
├── linux-guest/
│   ├── service/          # systemd guest agent
│   ├── ipc/              # Unix-domain socket API
│   └── sane_backend/     # app-facing SANE plugin
├── windows-host/
│   ├── windows_service/  # gRPC + policies
│   ├── wia_adapter/
│   └── twain_user_helper/
├── windows-guest/
│   ├── windows_service/
│   ├── user_helper/      # token/SID session mapping
│   └── virtual_twain/
├── deployment/
│   ├── linux-systemd/
│   ├── windows-services/
│   └── certificates/
├── testing/
│   ├── unit/
│   ├── integration/
│   ├── hardware/
│   ├── virtualization/
│   └── security/
└── docs/
```

**Process count guideline:** don't split every logical module into a separate daemon. Begin with a host service and one guest service, plus guest-local scanner façade. Introduce additional privileged/user helpers or isolated workers only when an OS boundary or driver behavior justifies them.

---

## 14. Development roadmap and milestone gates

| Stage | Work | Exit criteria |
|---|---|---|
| 0. Requirements | Choose first scanner, guest app, hypervisor, user model | Reproducible supported test matrix |
| 1. Host baseline | Detect and operate real device locally | Single page saved correctly |
| 2. Secure network | Host listener + VM outbound mTLS client | Inventory and scan cross actual VM network |
| 3. Startup service | systemd auto-start, registration, status, reconnect | Ready before user opens scanning app |
| 4. Guest SANE facade | API integration with real application | `scanimage`/Document Scanner discovers remote scanner |
| 5. Scanner fidelity | DPI, modes, ADF, duplex, frame boundaries | Defined feature tests pass |
| 6. Isolation | VM cert, trusted user assertion, policy, leases, image ownership | Two VMs/users cannot cross-access |
| 7. Hardening | Device failure, restarts, quotas, auditing, cleanup | Fault and security test plan passes |
| 8. Cross-hypervisor | KVM/QEMU, VMware, VirtualBox as available | Document tested compatibility |
| 9. Windows research POC | WIA host adapter + service + guest TWAIN | One Windows app scans through VM |
| 10. Production | Enrollment, PKI rotation, observability, installers, upgrade | Deployment and operational readiness criteria |

**Recommended first field demonstration:** one Linux host, one scanner, one Linux VM, TLS-authenticated startup connection, scan in VM via CLI; then add real guest SANE integration. Do not promise an off-the-shelf Tricerat replacement before the application and isolation milestones pass.

---

## 15. Positive and negative manual tests

Tests below are **planned**, not actual completed pass results. Each should record test environment, scanner model/driver, expected vs actual, logs and retest result.

### 15.1 Positive manual

| ID | Scenario | Expected |
|---|---|---|
| PM-01 | Host boot with scanner attached | Host agent running; device discovered |
| PM-02 | VM boot without user opening scanner app | Guest outbound mTLS connected, device registered |
| PM-03 | Idle 30 minutes then scan | Connection alive or recovered; scan works |
| PM-04 | Guest `ListScanners` | Only authorized device list returned |
| PM-05 | Open guest SANE application | Scanner appears (after backend implemented) |
| PM-06 | Scan one page at 300 DPI | Correct image size/color/content |
| PM-07 | Image streaming with large document | Complete ordered bytes, accurate metadata |
| PM-08 | Two VMs authenticate | Separate VM identities; both connected |
| PM-09 | User A scan while B waits | A gets image; B busy/queued; release afterward |
| PM-10 | Guest process restart | Reconnect/re-register without stale ownership |
| PM-11 | Scanner replug while idle | Registry refresh, available state correct |
| PM-12 | ADF/duplex on supported device | All pages/sides correctly identified |

### 15.2 Negative manual

| ID | Scenario | Expected |
|---|---|---|
| NM-01 | Unsupported/unplugged scanner | Explicit unavailable status; no crash |
| NM-02 | USB unplug during active scan | Scan fails safely; lease cleaned up |
| NM-03 | Wrong host IP/port | Backoff and meaningful diagnostics |
| NM-04 | Invalid/expired client certificate | TLS rejection, audit event |
| NM-05 | Unknown/unapproved VM identity | Enrollment/authorization denial |
| NM-06 | User with no scanner permission | Permission denied, no scanner interaction |
| NM-07 | Request scan ID owned by other VM | Rejected; no leaked image/metadata |
| NM-08 | Unsupported DPI/mode | Explicit validation failure or negotiated value |
| NM-09 | Two simultaneous scans on same physical device | One lease only; second busy/queue |
| NM-10 | Host crash during scan | No success reported; eventual safe cleanup |
| NM-11 | Network cut during image stream | Detect incomplete result; no automatic duplicate scan |
| NM-12 | Excessive image/request size | Quota enforced without service failure |
| NM-13 | Unauthorized local IPC client | Local credential/ACL rejection |
| NM-14 | Forged user ID inside guest | Verify against trusted session identity; reject forgery |
| NM-15 | Guest reboot mid-job | Reconnect; stale lease expiration and no cross-user image |

---

## 16. Unit and integration tests

### 16.1 Positive unit tests

| ID | Module | Expectation |
|---|---|---|
| PU-01 | Device registry | Supported scanner discovered and registered |
| PU-02 | Capability parser | Known supported modes returned |
| PU-03 | Scan validation | Accept valid resolution/color combination |
| PU-04 | Session manager | Unique opaque job lease created |
| PU-05 | Lock manager | First caller acquires free scanner |
| PU-06 | Image chunker | Reassembled bytes equal input |
| PU-07 | Router | Delivers data to verified owner only |
| PU-08 | Connection manager | Safe reconnect transition |
| PU-09 | IPC identity | Authorized UID/SID accepted |
| PU-10 | Audit | Writes metadata without image contents |

### 16.2 Negative unit tests

| ID | Module | Expectation |
|---|---|---|
| NU-01 | Scan validation | Reject zero/negative/unsupported DPI |
| NU-02 | Registry | Reject unknown scanner ID |
| NU-03 | Lock manager | Second simultaneous owner denied/queued |
| NU-04 | Lock manager | Non-owner cannot release lease |
| NU-05 | Session authZ | Cross-user job ID returns Permission Denied |
| NU-06 | Stream parser | Reject missing/duplicate chunks or incomplete frames |
| NU-07 | Size guard | Oversized payload rejected safely |
| NU-08 | Reconnect manager | Retries bounded with exponential backoff |
| NU-09 | Adapter | Propagates SANE/WIA driver failure |
| NU-10 | IPC | Untrusted local process blocked |

### 16.3 Integration, security and performance checks

- **Actual VM virtual network:** firewall rule, guest outbound/host inbound, TLS SAN, latency and failure tests.
- **Actual hardware:** several scanner makes/models, USB disconnect, paper jam, ADF, duplex, color depth and resolution.
- **Two VDIs:** independent certs, correct user-to-job routing, busy/queue, guest restart during a scan.
- **Windows:** Session 0 vs interactive TWAIN helper, 32/64-bit TWAIN apps, SID/logon ownership, named-pipe permissions.
- **Reliability:** repeated 100+ scan job cycles, service restarts, disk-full, slow guest, interrupted stream, resource limits.
- **Performance:** discovery time, first-page time, throughput, latency distribution, bytes sent, CPU/RAM per job; do not assume gRPC beats SANED/eSCL before benchmarking.

---

## 17. Windows competitor flow and server-side isolation comparison

### 17.1 Competing flow A — remote-session virtual channel

```text
Physical scanner
   -> endpoint driver + product client
   -> RDP / ICA / Blast / supported remote-session channel
   -> session-side scanning integration
   -> virtual TWAIN / WIA scanner
   -> Windows VDI scanning application
```

Relevant: Tricerat traditional mode, FabulaTech Scanner for Remote Desktop, TSScan, Citrix/Omnissa platform scanning. Benefits: integrates into remoting connection and its session lifecycle. Tradeoff: dependency on the supported session transport/client stack.

### 17.2 Competing flow B — independent network scanning

```text
Scanner -> WIA/TWAIN/SANE access -> eSCL server
             <- HTTP/HTTPS -> network client / compatible scanning application
```

Relevant: NAPS2 Scanner Sharing; AirSane for Linux-hosted SANE-to-eSCL. Benefits: no remote desktop channel; standards-based network access. Tradeoff: not equivalent to per-user enterprise VDI scanner virtualization on every application.

### 17.3 Our proposed Windows gRPC flow

```text
Windows Host
  Scanner -> WIA / TWAIN helper -> Host Windows Service
                  ^             |
                  |  gRPC + mTLS TCP/IP  (one guest-initiated connection)
                  v             |
Windows VDI
  Guest Windows Service -> user helper -> virtual TWAIN -> application
```

### 17.4 Three different kinds of isolation

- **Windows session:** Session 0 contains service infrastructure; user applications run in interactive Session N.
- **Job/session ownership:** host policy maps VM certificate + user SID + scan lease to a specific image stream.
- **Process containment:** optional isolated driver/worker processes reduce blast radius; print-driver `PrintIsolationHost.exe` is a Windows **printing** concept, not automatic proof of scanner isolation.

---

## 18. Operational deployment and security checklist

### 18.1 Host service

- Bind only to VM-facing interface, not all interfaces without need.
- Least-privilege service account; only necessary scanner device permission.
- Device inventory and capability cache with hotplug change detection.
- Atomic scan lease manager, bounded queue and cancellation deadlines.
- Per-VM certificate allowlist/enrollment, user policies and trusted identity mapping.
- Protected temp storage, quotas and cleanup on all exit paths.
- Structured log with scan correlation IDs but no document payload.

### 18.2 Guest service

- Auto-start at boot; connect outbound via configured host address/hostname.
- Store private key in protected OS credential location; support rotation.
- Reconnect with exponential backoff and fail closed when identity/policy invalid.
- Restrict local IPC to authorized applications/users; prevent cross-user delivery.
- Keep scanner facade available but signal offline/busy clearly.

### 18.3 Network

- Permit only guest outbound → host listener, e.g. TCP 50051, and established responses.
- Restrict host ingress by VM networks and host firewall policy.
- No Internet required for same-host virtual network.
- For DMZ restrictions, redesign initiation or use an approved authenticated relay.
- Use mTLS; distinguish encryption from authorization and per-user identity.

### 18.4 Windows-specific controls

- Windows Service for transport/policy; per-user helper for interactive WIA/TWAIN driver behavior.
- Windows named-pipe ACLs, token verification and SID/logon-session binding.
- User/session-specific virtual TWAIN data source routing and temporary data.
- No assumption that printer-spooler isolation equals scanner-driver isolation.

---

## 19. Risks, unresolved questions and decision log

| Risk / question | Why it matters | Next validation |
|---|---|---|
| Guest SANE backend not built | Ordinary Linux applications cannot yet use the demo as a native scanner | Implement facade and test `scanimage -L` inside VM |
| Host mTLS cert authenticates guest, not user | Multi-user isolation incomplete | Trusted user claims and server policy |
| Host uses `scanimage` subprocess | Limited capability/format handling and overhead | Move to libsane or robust adapter; benchmark |
| VM networking differs across hypervisors | Guest may not reach base host | Test KVM, VMware, VirtualBox separately |
| Enterprise DMZ denies inbound host | Current guest outbound model cannot connect | Review policy and possible relay/reverse flow |
| ADF/duplex and multipage semantics | Major scanning functionality gap | Build frame/page protocol and tests |
| TWAIN drivers may require interactive desktop | Windows Session 0 service alone may fail | Host user helper POC |
| Tricerat TCP Gateway scanner behavior | Key competitive parity unknown | Vendor/lab comparison on authorized version |
| Multiple tenants share same physical scanner | Document confidentiality and fair access | Lease, queue, authorization, and fault tests |
| Crash in driver or corrupted document data | Reliability and isolation | Restricted workers, fuzzing and limits |

### Architectural decisions at this stage

1. **Primary build is Linux host → Linux VM**, then Windows host → Windows VM.
2. **Hardware stays on host**; no primary USB-level forwarding.
3. **gRPC/HTTP2/TCP/IP/mTLS is our preferred transport**, not proven best through benchmarks.
4. **Guest initiates outbound at VM boot**; host listens on VM-facing configurable port.
5. **Always-on machine connection; per-user authorization when scanning.**
6. **Session manager and scanner lock live at host**, not only in guest.
7. **Guest SANE backend / Windows virtual TWAIN provides ordinary app integration.**
8. **VSOCK optional later**, not mandatory across hypervisors.

---

## 20. A simple explanation to present to the team

> We have one physical machine and a virtual desktop running inside it. The scanner stays attached to the base operating system. At startup, our host scanner service detects the scanner and our VDI service automatically opens a secure outbound gRPC connection to the host. The application inside the VDI sees a virtual scanner through SANE on Linux or TWAIN on Windows. When the user clicks Scan, the VDI asks the host service to scan. The host checks the user's permission, locks the scanner, performs the scan, and sends image data only back to that user's session. The connection stays ready for future scans. Unlike conventional RDP scanner redirection, our primary communication is independent TCP/IP, not an RDP virtual channel.

---

## 21. Deliverables inventory and readiness

| Existing artifact from this chat | Purpose | Status |
|---|---|---|
| `Linux_VDI_Scanner_Redirection_Architecture.md` | Linux architecture and component details | Existing source |
| `gRPC_Linux_Host_to_Linux_VDI_Scanner_Approach.md` | Rank 1 technology breakdown and workflow | Existing source |
| `Linux_VDI_Scanner_Products_Technology_Comparison.md` | Network scanner product comparison | Existing source |
| `Windows_VDI_Scanner_Competitor_Research.md` | Windows market/architecture/security comparison | Existing source |
| `linux-vdi-scanner-prototype/README.md` | Runnable Python demo documentation | Existing source |
| `Linux_VDI_gRPC_Scanner_Prototype.zip` | Mock/SANE host agent + guest CLI + tests | Existing prototype |
| `Linux_VDI_Scanner_Virtualization_Presentation.pptx` | Presentation on same-host virtualization | Existing presentation |
| **This master Markdown document** | End-to-end research and implementation plan | Consolidated output |

---

## 22. References and provenance

### 22.1 Project sources used for this report

This document consolidates and re-organizes the earlier Markdown reports and the prototype README supplied in this conversation. Existing research claims from those documents are **not equivalent to independent testing**. The previous Windows report explicitly separates documented vendor facts from hypotheses and proposed design.

### 22.2 Protocol and platform references

- [gRPC documentation](https://grpc.io/docs/)
- [gRPC Python quick start](https://grpc.io/docs/languages/python/quickstart/)
- [SANE project](https://www.sane-project.org/)
- [SANE API](https://sane-project.gitlab.io/standard/1.03/api.html)
- [SANE network backend](https://manpages.debian.org/stable/libsane-common/sane-net.5.en.html)
- [Linux VM sockets (vsock)](https://man7.org/linux/man-pages/man7/vsock.7.html)
- [Microsoft WIA architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/image/wia-architecture-overview)
- [Microsoft printer driver isolation (printing only)](https://learn.microsoft.com/en-us/windows-hardware/drivers/print/printer-driver-isolation)

### 22.3 Market products and vendor documentation

- [Tricerat — product documentation](https://docs.tricerat.com/explanation/overview/product-overview)
- [Tricerat — scanning client settings](https://docs.tricerat.com/reference/user-guide/scanning-client-scanning-settings-tab)
- [Tricerat — configuration guides](https://docs.tricerat.com/how-to-guides/configuration)
- [Tricerat — Gateway ports](https://docs.tricerat.com/reference/ports-and-firewall)
- [Tricerat — silent installer/TCPClient](https://docs.tricerat.com/how-to-guides/installation/silent-install-switches-v731-or-newer)
- [Tricerat — Citrix virtual-channel allow list](https://docs.tricerat.com/how-to-guides/troubleshooting/citrix-vda-2109-virtual-channel-allow-list)
- [FabulaTech — Scanner for Remote Desktop](https://www.fabulatech.com/scanner-for-remote-desktop.html)
- [FabulaTech — server overview](https://www.fabulatech.com/scanner-for-remote-desktop-server-help/overview.html)
- [Terminalworks TSScan](https://www.terminalworks.com/remote-desktop-scanning/)
- [Terminalworks TSScan support](https://www.terminalworks.com/support/tsscan)
- [NAPS2 — scanner sharing](https://www.naps2.com/doc/scanner-sharing/)
- [AirSane source](https://github.com/SimulPiscator/AirSane)
- [sane-airscan source](https://github.com/alexpevzner/sane-airscan)
- [scanservjs source](https://github.com/sbs20/scanservjs)
- [VirtualHere](https://www.virtualhere.com/)

### 22.4 Interpretation and limitations

- Product support differs by **version, licensing, OS, scanner model and deployment configuration**.
- A named communication port does not prove how a product's scanner payload is internally encoded.
- Tricerat's historical print job process isolation is not evidence of identical scanner process isolation.
- The Python proof of concept is not a release-ready Windows or Linux VDI scanner product.
- All diagrams identified as **PROPOSED** are our architecture, not proprietary vendor internal specifications.
- Market similarity or a possible product gap is **not proof of uniqueness or patentability**.

---

## 23. Final recommendation and immediate next actions

**Keep Rank 1: gRPC + TCP/IP + mTLS + OS-native scanner adapters.** Build a narrow vertical slice first: physical Linux scanner → host service → authenticated startup connection → actual Linux VM → guest scan result. After that, deliver the custom SANE backend for normal applications, then real multi-user/session isolation. Run the Windows WIA/TWAIN prototype only after the common communication, authorization and job model are stable.

**Product success criteria:** A scanner connected to the physical host appears inside an authorized guest application, with no remote desktop virtual channel; the connection is available at startup; user permissions and exclusive scanner ownership are enforced; each scanned page arrives complete and only in the requesting user session; the system handles disconnects, failure and concurrent users safely.

*End of master research and architecture document.*
