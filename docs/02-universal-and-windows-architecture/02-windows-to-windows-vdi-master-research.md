# Windows-to-Windows VDI Scanner Redirection
## Master Research, Competitor Analysis, Architecture, Security, Flow Maps and Implementation Blueprint

**Research baseline:** 10 December 2026  
**Scope:** Physical scanner attached to a Windows base/host machine; scanning application running in a Windows VM/VDI guest, initially on the **same physical computer**.  
**Design goal:** Scanner-level redirection independent of RDP/Citrix virtual channels and without mandatory USB passthrough.  
**Status:** Technical research and proposed solution architecture. No working Windows end-to-end implementation is claimed.

---

## Contents

1. Executive summary and decisions
2. Problem statement, boundaries and topology
3. Terminology and how to distinguish communication layers
4. What is fundamentally different from Linux
5. Requirements: functional and nonfunctional
6. Market landscape: communication categories
7. Detailed competitor matrix
8. Tricerat deep dive: virtual channel versus TCP/IP client
9. Competitor workflows and tradeoffs
10. Recommended technology selection and alternatives
11. Proposed complete Windows architecture
12. Component and process design
13. Network topology and deployment alternatives
14. Trust boundaries and isolation architecture
15. Protocol contracts and proposed gRPC API
16. Startup, discovery and registration sequence
17. Complete scan workflow and error paths
18. Virtual TWAIN implementation blueprint
19. WIA support and compatibility strategy
20. Scanner control, job scheduling and resource ownership
21. Security, privacy and hardening
22. Installation, configuration, service lifecycle and operations
23. Code/repository structure and technology stack
24. Development roadmap and deliverables
25. Test strategy, acceptance criteria and edge cases
26. Performance, observability and resilience
27. Competitor evaluation and reverse-engineering plan
28. Risks, unresolved questions and decision log
29. Glossary
30. References and evidence quality

---

## 1. Executive summary and decisions

**Answer:** For our Windows Host → Windows VDI project, the preferred design is a **host-side scanner adapter using WIA first (TWAIN where required), an authenticated independent gRPC transport over virtual TCP/IP networking, and a guest-side virtual TWAIN data source** so existing TWAIN applications can discover and operate a remote scanner. Add guest-side WIA compatibility separately if required by target applications.

```mermaid
flowchart LR
    subgraph HOST[Physical Windows Host]
      S[USB or network scanner] --> D[WIA / vendor TWAIN driver]
      D --> H[Host acquisition helper]
      H --> HS[Scanner broker service]
      HS --- P[Policy, session registry, lock manager]
    end
    subgraph VM[Windows VM / VDI]
      GA[Guest scanner agent] --> GU[Per-user broker]
      GU --> VT[Virtual TWAIN data source]
      VT --> APP[Scanning application]
    end
    GA <-->|mTLS gRPC over HTTP/2 TCP/IP| HS
```

**Priority decisions:**

- First build a **real host WIA acquisition proof of concept**, then remote image retrieval, then guest TWAIN virtualization. A network file-transfer demo is not full scanner redirection.
- Prefer **guest-initiated, authenticated connections** where practical. A bidirectional command path over an established gRPC stream must be designed explicitly; ordinary gRPC does not automatically reverse arbitrary RPCs.
- Use a virtual switch or host-only/bridged VM network. The guest generally needs a **reachable host endpoint** (IP/DNS or discovery) and firewall permission; it need not know the host's public IP.
- Enforce identity and permissions at the **VM, Windows user, logon session, device, and job** levels.
- Tricerat is **not virtual-channel-only**: public documentation also describes a TCP/IP client for scanning. Its real scanner isolation behavior in that mode needs a vendor trial.

### Source reliability labels used below

- **Documented:** supported by a cited vendor/official page.
- **Reported / configuration dependent:** public materials imply capability but precise behavior/version needs validation.
- **Proposed:** our architecture or implementation plan, not vendor fact or completed code.
- **Unknown:** internal protocol, authentication, scheduling or feature behavior not publicly confirmed.

---

## 2. Problem statement, boundaries and topology

### 2.1 Target use case

One physical Windows host has a working scanner. A Windows VM/VDI runs on that same computer; users open a document-scanning application *inside the VM*. They should see a scanner, select ADF/flatbed, page size, resolution, color and duplex options, and receive pages **inside their own VM user session**. The physical device remains owned by the host.

```mermaid
flowchart TB
  PC[One physical PC] --> HW[USB-connected scanner]
  PC --> OS[Windows host operating system]
  OS --> DRIVER[Scanner driver & host scanner broker]
  OS --> HYP[Hypervisor / virtualization stack]
  HYP --> G1[Windows guest VM A]
  HYP --> G2[Optional Windows guest VM B]
  DRIVER <-->|Virtual network, independent TCP/IP| G1
  DRIVER <-->|Authorized virtual network| G2
```

### 2.2 In scope

- Windows host and Windows guest; USB scanner initially, network scanner as secondary scenario.
- TWAIN-compatible scanning applications as first guest integration target.
- WIA access on host, with fallbacks for vendor TWAIN-only scanners.
- Session-aware device enumeration, acquisition, image transfer, cancellation and recovery.
- Multiple guest VMs or user sessions competing for a single physical scanner.
- No mandatory RDP/ICA/Blast remote-session integration.

### 2.3 Out of scope for first release

- General-purpose USB device passthrough, print redirection and virtual camera devices.
- Windows guest WIA driver parity at first milestone; this is a separate engineering phase.
- Linux support in this **Windows-specific** report (already documented independently).
- Guaranteed support for every proprietary scanner/driver, every hypervisor or all VDI deployment models.

### 2.4 Definition of success

An unmodified target TWAIN application in the Windows guest lists our virtual scanner, obtains capabilities, initiates an acquisition and receives the correct scanned pages. Two independent VM/users cannot control the same active device or see each other's images. Reconnect and cancellation are observable and bounded.

---

## 3. Terminology and communication layers

| Term | Meaning | Is it a remote-session virtual channel? |
|---|---|---|
| **Virtual scanner** | Software interface/device exposed to an application within the guest | Not necessarily |
| **RDP virtual channel** | Logical data stream inside a Remote Desktop session | Yes |
| **Citrix HDX / ICA virtual channel** | Session-integrated redirection path | Yes |
| **Blast / PCoIP redirection** | Remoting-platform-integrated transport | Depends on platform mechanism; session integrated |
| **TCP/IP** | General network transport | No by itself |
| **gRPC** | RPC framework commonly using HTTP/2 over TCP/TLS | No by itself |
| **eSCL / AirScan** | HTTP-based network scanning protocol | No |
| **WSD / WS-Scan** | Windows-oriented network scanner protocol | No by itself |
| **WIA** | Windows imaging architecture/API/service | Local scanner API, not transport |
| **TWAIN** | Application-to-scanner interface/data source architecture | Local API, not transport |
| **USB-over-IP** | Tunnels USB device traffic across network | Not RDP virtual channel, but different abstraction |

**Crucial distinction:** implementing a virtual TWAIN data source on the guest does *not* require a remoting virtual channel. The data source can communicate with a local guest agent that uses independent authenticated TCP/IP.

---

## 4. What changes from Linux to Windows

| Layer | Linux-to-Linux design | Windows-to-Windows design |
|---|---|---|
| Scanner driver/API | SANE backends | WIA API/service; vendor TWAIN data sources |
| Transparent application integration | Custom guest SANE backend | Custom guest TWAIN data source; WIA separately |
| Host process service | systemd daemon | Windows Service / Service Control Manager |
| Interactive scanner UI | SANE options and optional frontends | TWAIN GUI or WIA dialogs may require per-user interactive helper |
| User identity | UID/GID, login/session | SID, access token, logon session/LUID |
| Local IPC | Unix socket + permissions | Named pipe with ACL, client impersonation and token verification |
| Guest virtualization | SANE configuration | TWAIN DSM and appropriate 32/64-bit source installation |
| Shared transport | gRPC + mTLS | Same protocol schema can be reused |

Microsoft documents WIA client/service/minidriver architecture and TWAIN compatibility, but says Windows no longer ships TWAIN data sources. Therefore **our guest data source must actually be built/installed**; it does not appear because a service is running. See references [M1–M3].

---

## 5. Requirements

### 5.1 Functional requirements (FR)

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Discover host scanners and their supported capabilities | Must |
| FR-02 | Register authenticated guest instances | Must |
| FR-03 | Enumerate permitted virtual scanner in guest TWAIN application | Must |
| FR-04 | Configure resolution, color, page size, flatbed/ADF where supported | Must |
| FR-05 | Acquire one and multiple pages with correct metadata | Must |
| FR-06 | Support cancellation, timeout, device error and retry-safe cleanup | Must |
| FR-07 | Prevent unauthorized access and cross-session data leakage | Must |
| FR-08 | Serialize acquisition per physical device | Must |
| FR-09 | Recover from host/VM restart and unplug/replug | Must |
| FR-10 | Duplex/ADF and large scans | Should |
| FR-11 | Native driver UI when necessary, in appropriate interactive context | Should |
| FR-12 | Guest WIA-facing integration | Later |

### 5.2 Nonfunctional requirements (NFR)

- **Confidentiality:** encrypt transport; no document body in ordinary logs; secure temporary files and erase/expire after collection.
- **Authorization:** certificates identify machines; trustworthy Windows tokens identify users; policy binds them to devices.
- **Availability:** bounded reconnect, clear device-unavailable states, crashes release leases.
- **Compatibility:** Windows version, scanner model, WIA/TWAIN bitness, target application and hypervisor verified per supported matrix.
- **Performance:** configurable chunk size, bounded memory, backpressure and multi-page streaming; benchmark against direct host scanning.
- **Observability:** request/job correlation IDs, latency, scanner state and errors, without retaining scanned pages.
- **Operability:** signed installers, safe updates, rollbacks and explicit Windows Firewall rules.

---

## 6. Market categories

```mermaid
flowchart TD
  M[Windows scanner sharing / redirection market]
  M --> A[1. Session-integrated virtual channels]
  M --> B[2. Independent scanner network protocols]
  M --> C[3. USB-over-network]
  A --> A1[Tricerat standard / TSScan / FabulaTech / Citrix / Horizon]
  B --> B1[Tricerat TCP client + Gateway]
  B --> B2[NAPS2 eSCL scanner sharing]
  B --> B3[Our proposed gRPC service]
  C --> C1[VirtualHere / USB Network Gate / FlexiHub]
```

The categories describe *communication architecture*, not an exhaustive list of competitors. A product can span categories (notably Tricerat), and a vendor's exact implementation can vary by version/configuration.

---

## 7. Detailed competitor matrix

| Product | Windows host/guest relevance | Communication mode / protocol | Needs RDP/ICA virtual channel? | Application integration | Key limits / verification |
|---|---|---|---|---|---|
| **Tricerat ScrewDrivers – conventional scanning** | Direct VDI competitor | Remote-session channel/plugin | **Yes in conventional mode** | Scanner redirection, vendor software | Exact internal framing proprietary |
| **Tricerat ScrewDrivers – TCP/IP Client / Gateway** | Direct alternative architecture | Independent TCP gateway, vendor docs list TCP 4600/TLS | **No in configured TCP mode** | Endpoint + scanning documented | Full scanning parity, user isolation and locks need trial |
| **FabulaTech Scanner for Remote Desktop** | Direct | RDP, ICA, Blast, PCoIP, DCV, others | **Yes/session-integrated in documented modes** | Virtual TWAIN/WIA; vendor mentions ISIS | Internal transport and independence not verified |
| **TSScan (Terminalworks)** | Direct for RDP | RDP virtual-channel integration | **Yes in documented mode** | Virtual scanner/scan application flow | Tied to RDP session |
| **Citrix HDX scanner redirection** | Platform-native | HDX/ICA session integration | **Yes/session-integrated** | Policy-managed scanner redirection | Requires Citrix ecosystem; mode/version matters |
| **Omnissa Horizon scanner redirection** | Platform-native | Horizon remoting integration | **Yes/session-integrated** | Session redirection | Requires compatible client/agent/platform |
| **NAPS2 Scanner Sharing** | Independent scanning competitor/reference | eSCL over HTTP/HTTPS | **No** | eSCL clients; local acquisition via WIA/TWAIN | Does not inherently create virtual TWAIN for all guest apps |
| **AirSane** | Indirect, Linux server reference | SANE → eSCL/HTTP | **No** | eSCL consumers | Not a native Windows host driver stack |
| **SANE / SANED** | Indirect Linux reference | SANE network protocol/TCP | **No** | SANE-based applications | Not Windows-native WIA/TWAIN platform |
| **scanservjs** | Browser scanning alternative | SANE-based HTTP web UI | **No** | Browser rather than arbitrary TWAIN | Not a VDI transparency replacement |
| **VirtualHere / USB Network Gate / FlexiHub** | Device-sharing alternative | USB-over-network | **No RDP channel required** | Guest sees remotely shared USB device | Driver install, exclusive ownership, USB robustness |
| **Our proposed design** | Target | mTLS gRPC + VM TCP/IP | **No** | Custom guest virtual TWAIN, later WIA | **Unimplemented Windows design** |

**Evidence note:** the above reflects public materials and the supplied competitor research, not source-code audit or packet captures. The product internal protocol, security and user-mapping semantics are frequently undisclosed. [T1–T4], [F1–F2], [N1], [TW1].

---

## 8. Tricerat deep dive

### 8.1 Conventional channel mode

```mermaid
flowchart LR
  PS[Scanner attached to client] --> SC[ScrewDrivers scanning client]
  SC --> VC[RDP / ICA / remoting channel]
  VC --> SS[Server-side scanning integration]
  SS --> VA[Remote scanning application]
```

**Documented:** Tricerat scanning settings discuss virtual channels and scanner locking, including scanner lock timing. The specific internal message framing is not public. [T1]

### 8.2 TCP/IP client and Gateway mode

```mermaid
flowchart LR
  PS[Physical scanner] --> TCP[ScrewDrivers TCP/IP client]
  TCP <-->|TCP/TLS, vendor port reference: 4600| GW[ScrewDrivers Gateway]
  GW --> ENTERPRISE[ScrewDrivers enterprise components]
  ENTERPRISE --> REMOTE[Remote scanning workflow - validate in trial]
```

**Documented:** Tricerat's configuration guide describes Windows TCP/IP Client support for Endpoint and Scanning **without virtual channels**. Its firewall reference identifies Gateway TCP port 4600 with TLS information. [T2–T4]

**Not established solely from documentation:** whether TCP client mode supports the same scanner models, source options, session locking, multi-user policy, UI, failover and reconnect behavior as conventional virtual channel scanning. Also do not assume our host-to-guest, same-PC topology maps directly to its enterprise Gateway deployment.

### 8.3 Tricerat comparison checklist

| Test | Conventional mode | TCP client mode | Our target |
|---|---|---|---|
| Scanner discovery and capabilities | Benchmark in trial | Benchmark in trial | Must |
| TWAIN target application | Benchmark | Benchmark | Must |
| WIA target application | Benchmark | Benchmark | Later |
| ADF/duplex/resolution | Benchmark | Benchmark | Supported where hardware permits |
| User A vs B scan isolation | Measure | **Critical unknown** | Server-enforced |
| Lock after scan and whole-session lock | Vendor setting exists; test | **Critical unknown** | Configurable lease policy |
| Network disconnect/reconnect | Measure | **Critical unknown** | Explicit recovery |
| RDP disconnected but VM alive | Compare | Compare | Connection independent of RDP |
| Packet transport observed | Validate | Verify TCP/TLS endpoint | gRPC mTLS |

**Conclusion:** Tricerat is the **primary competitor**, and its TCP/IP mode weakens any claim that our architecture alone is unique because it avoids RDP channels.

---

## 9. Competitor workflow diagrams

### A. Remote-session virtual channel

```mermaid
sequenceDiagram
  participant App as App in remote session
  participant RS as Remote scanner interface
  participant VC as RDP/ICA channel
  participant CL as Endpoint client
  participant Dr as Local driver/scanner
  App->>RS: Open + configure scanner
  RS->>VC: Encode request
  VC->>CL: Deliver through desktop session
  CL->>Dr: Acquire document
  Dr-->>CL: Image pages
  CL-->>VC: Image payload
  VC-->>RS: Return pages
  RS-->>App: Image
```

### B. Independent eSCL network sharing

```mermaid
sequenceDiagram
  participant App as eSCL-capable app/client
  participant Server as eSCL scanner share
  participant Driver as WIA/TWAIN/local driver
  App->>Server: HTTP scan capabilities / scan job
  Server->>Driver: Scan physical device
  Driver-->>Server: Pages
  App->>Server: Fetch job/images
  Server-->>App: HTTP image data
```

### C. USB-over-network

```mermaid
flowchart LR
  USB[Scanner USB device] --> USBHOST[USB network server on host]
  USBHOST <-->|Device-level network traffic| USBCLIENT[USB network client in guest]
  USBCLIENT --> GDRV[Driver installed in guest]
  GDRV --> GAPP[Guest scan app]
```

**Tradeoff:** USB forwarding can avoid writing a TWAIN source, but may need exclusive device attachment, guest drivers and compatibility handling. It is *not* our chosen scanner-command-level abstraction.

---

## 10. Technology decision matrix

| Option | Native Windows app transparency | Independent of RDP | Implementation effort | Security flexibility | Fit |
|---|---|---|---|---|---|
| **WIA host + gRPC/mTLS + guest virtual TWAIN** | High for TWAIN apps once built | Yes | **High** | High if implemented properly | **Preferred production target** |
| **Host WIA/TWAIN + eSCL sharing + compatible eSCL client** | Good for eSCL clients | Yes | Low–medium to prototype | Depends on service | **Fast proof of network scanning** |
| **USB-over-IP** | Native to guest if drivers work | Yes | Lower software integration | Device-level isolation complexity | Alternative, not core |
| **RDP/ICA scanner virtual channel** | Good in supported sessions | **No** | Vendor-integration dependent | Inherits remoting context | Comparator |
| **Custom raw TCP + TLS** | Requires same virtual scanner effort | Yes | Medium–high | Must design framing/retries | Not first choice |
| **WebSocket + TLS** | Requires same virtual scanner effort | Yes | Medium | Explicit custom message model | Possible |
| **QUIC/custom protocol** | Requires same virtual scanner effort | Yes | High | More complexity | Later research |
| **Hypervisor-specific vsock** | Requires same virtual scanner effort | Yes | Varies by guest and hypervisor | Host-guest boundary matters | Optional optimization, **not universal Windows guarantee** |

**Why gRPC?** Structured protobuf contracts, generated client/server bindings, streaming, deadlines and interoperable implementations. **What it does not do:** expose TWAIN/WIA, identify the logged-in Windows user, lock scanner hardware or automatically secure a multiparty VM.

---

## 11. Recommended architecture in detail

```mermaid
flowchart TB
  subgraph H[Windows physical host]
    DEVICE[Physical USB/network scanner]
    DRIVER[Vendor scanner driver / WIA service / TWAIN DSM]
    ACQ[Acquisition helper in proper execution context]
    BROKER[Scanner Broker Windows Service]
    INV[Device inventory and capabilities]
    AUTH[VM enrollment + user authorization]
    LOCK[Exclusive device lease manager]
    DRIVER <--> DEVICE
    ACQ <--> DRIVER
    BROKER <--> ACQ
    BROKER --- INV
    BROKER --- AUTH
    BROKER --- LOCK
  end
  subgraph N[Host-only/bridged/nat-routed virtual network]
    NET[mTLS gRPC connection over TCP/IP]
  end
  subgraph V[Windows VM guest]
    AGENT[Guest Agent Windows Service]
    HELPER[Per-user session helper]
    PIPE[ACL-protected local named pipe]
    DS[Virtual TWAIN data source 32/64 bit]
    APP[Existing TWAIN scanning application]
    AGENT <--> HELPER
    HELPER <--> PIPE
    PIPE <--> DS
    DS <--> APP
  end
  BROKER <--> NET
  NET <--> AGENT
```

### End-to-end data and control plane

- **Control plane:** registration, scanner list, options, start/cancel request, job status, authorization and lease.
- **Data plane:** bounded image chunks and per-page metadata correlated to authenticated job.
- **Local integration:** app↔TWAIN source↔trusted helper↔guest service; driver↔host helper↔host service.
- **Administration:** certificate provisioning, session-to-scanner policies, logs and health.

---

## 12. Component responsibilities and Windows process model

| Component | Process location | Role | Notes |
|---|---|---|---|
| Host Scanner Broker | Windows Service, restricted account | gRPC endpoint, inventory, auth, policy, jobs, locks | Avoid running arbitrary vendor UI here |
| Host Acquisition Helper | Controlled interactive or supported service user context | Perform WIA or vendor TWAIN operations | Required for scanners with dialogs/session requirements |
| Guest Scanner Agent | Windows Service | mTLS enrollment, transport, caching, events | Must not trust self-asserted user SID strings |
| Guest Session Helper | One per authenticated Windows logon session | Verify app caller token, map logon session, secure IPC | Use explicit ACLs; avoid Session 0 UI |
| Virtual TWAIN Source | Loaded in target scanning app's process | TWAIN DSM contract, options and transfer | 32-bit/64-bit source support as needed |
| Optional Virtual WIA Driver | Separate future component | Expose interface to WIA-only apps | Driver-development/signing/testing work |
| Policy/admin service | Host-side or separate controller | Enrollment, allowlists, lock policy | MVP can store local policy |

**Windows caution:** Services generally execute in Session 0. A TWAIN driver that opens a modal configuration window may require a legitimate interactive user helper. Do not treat service isolation as an alternative to proper scanner UI handling.

---

## 13. Network design, IP addresses and connection direction

```mermaid
flowchart LR
  HOST[Host scanner broker<br/>Example: host-only address 192.168.56.1]
  VMA[VM A guest agent<br/>Example: 192.168.56.101]
  VMB[VM B guest agent<br/>Example: 192.168.56.102]
  VMA -->|Outbound TCP/TLS to configurable port| HOST
  VMB -->|Outbound TCP/TLS to configurable port| HOST
```

**Addresses above are illustrations, not guaranteed assignments.**

1. **Host-only switch:** strong default for same-PC proof of concept; host and guests have controlled private connectivity. Windows Hyper-V, VMware and VirtualBox use different virtual-switch configurations.
2. **Internal/private switch with routable host endpoint:** requires attention to whether host itself participates and routing is supported.
3. **NAT:** guest-to-host routing depends on hypervisor; must confirm how guest reaches the host-side service (not all virtual NAT addresses are interchangeable).
4. **Bridged/external switch:** flexible but expands exposure; constrain Windows Firewall and certificates.
5. **No network channel at all:** would require hypervisor device-specific alternatives; cannot assume universal vsock support on Windows guests.

### Connection direction nuance

Recommended first design: **guest connects to host** on a configurable TCP listener using mTLS. The host can send events/commands **over a bidirectional gRPC streaming call initiated by the guest**; a normal guest RPC connection alone is not equivalent to arbitrary host-initiated RPCs. Keep this protocol explicit.

### Suggested configuration (proposed, not vendor default)

```yaml
host:
  listen_address: 192.168.56.1
  listen_port: 54443
  require_mtls: true
  allowed_vm_identities: ["vm-a", "vm-b"]
  max_concurrent_jobs_per_scanner: 1
  max_image_chunk_bytes: 1048576
  heartbeat_interval_seconds: 20
guest:
  server_name: "scanner-host.internal"
  server_address: "192.168.56.1:54443"
  reconnect_backoff_seconds: [1, 2, 5, 10, 30]
  certificate_store: "Windows LocalMachine certificate store"
```

**Port 54443 is our example**—not a standard scanner or Tricerat port. TLS certificate validation must match the configured server identity; disable neither hostname validation nor mutual authentication for production.

---

## 14. Trust boundaries and isolation architecture

```mermaid
flowchart TB
  USERA[User A + TWAIN App] --> HELPA[Guest user helper A]
  USERB[User B + TWAIN App] --> HELPB[Guest user helper B]
  HELPA --> GA[Guest service]
  HELPB --> GA
  GA -->|mTLS VM identity + bound user claims| H[Host scanner broker]
  H --> AUTH{Validate VM, SID, logon session, device policy}
  AUTH -->|Allowed| LOCK{Device lease available?}
  AUTH -->|Denied| DENY[Permission denied]
  LOCK -->|Yes| JOB[Bind unique job to owner]
  LOCK -->|No| BUSY[Busy / queue]
  JOB --> SCAN[Physical acquisition]
  SCAN --> ROUTE[Stream only to job owner]
```

### Threat model and controls

| Threat | Required control |
|---|---|
| Unregistered guest impersonates VM | Certificate-based mTLS with VM registration and rotation/revocation |
| User A submits SID belonging to User B | Guest verifies local caller token through trusted OS IPC; host validates bound, authorized context |
| User A consumes another job's stream | Host authorization on every job/read/cancel; owner-bound opaque identifiers |
| Two users scan same scanner concurrently | Exclusive lock/lease with bounded timeout and crash recovery |
| Service reads or writes another user's temporary scan | Per-user ACL temp directory, isolation and cleanup; avoid shared filenames |
| Guest attempts unbounded scan settings | Host validates capability/range and quota limits |
| Network disconnect leaves device reserved | Lease expiry/reconciliation, deterministic cancellation and health checks |
| Malicious image or decoder payload | Bounded parsers, formats, sandboxed helpers as practical, image metadata validation |
| User logs out mid-transfer | Invalidate/expire owner authorization and secure job cleanup |

**Identity design principle:** machine certificate identity alone is not a human identity; Windows SID alone is not a fresh proof of a live logon session. Bind both to a trusted, versioned authentication/authorization decision. A randomly generated session ID is **not sufficient isolation**.

### Proposed scan job state machine

```mermaid
stateDiagram-v2
  [*] --> Created
  Created --> Authorized: policy pass
  Created --> Rejected: policy fail
  Authorized --> Waiting: device busy
  Authorized --> Reserved: lease granted
  Waiting --> Reserved: lease becomes free
  Waiting --> Cancelled: timeout/user cancel
  Reserved --> Acquiring
  Acquiring --> Streaming
  Streaming --> Completed: final page ACK
  Acquiring --> Failed: device error
  Streaming --> Failed: transport/format error
  Reserved --> Cancelled
  Acquiring --> Cancelled
  Failed --> Cleanup
  Cancelled --> Cleanup
  Completed --> Cleanup
  Rejected --> [*]
  Cleanup --> [*]
```

---

## 15. Proposed gRPC contract and image streaming

### Candidate RPCs

| Service call | Purpose | Streaming direction |
|---|---|---|
| `RegisterGuest` | Register VM and advertised agent version | Unary |
| `ControlStream` | Guest-initiated full-duplex events, registration heartbeat and notifications | Bidirectional |
| `ListScanners` | Return devices visible to authorized principal | Unary |
| `GetCapabilities` | Return valid options for device | Unary |
| `StartScan` | Authorize + reserve physical device + return bound job | Unary |
| `StreamImages` | Retrieve pages/metadata for authorized job | Server streaming |
| `CancelScan` | Stop acquisition and release ownership | Unary |
| `GetJobStatus` | Poll/reconcile after interruption | Unary |

### Illustrative protobuf (design sketch, not production-ready)

```proto
syntax = "proto3";
package scanner.v1;
service ScannerBroker {
  rpc RegisterGuest(RegisterGuestRequest) returns (RegisterGuestReply);
  rpc ListScanners(ListScannersRequest) returns (ListScannersReply);
  rpc GetCapabilities(CapabilitiesRequest) returns (CapabilitiesReply);
  rpc StartScan(StartScanRequest) returns (StartScanReply);
  rpc StreamImages(StreamImagesRequest) returns (stream ImageChunk);
  rpc CancelScan(CancelScanRequest) returns (CancelScanReply);
  rpc GetJobStatus(JobStatusRequest) returns (JobStatusReply);
  rpc ControlStream(stream ControlEnvelope) returns (stream ControlEnvelope);
}
message RegisterGuestRequest { string vm_id = 1; string agent_version = 2; }
message RegisterGuestReply { bool enrolled = 1; }
message ListScannersRequest { string session_handle = 1; }
message Scanner { string device_id = 1; string display_name = 2; }
message ListScannersReply { repeated Scanner scanners = 1; }
message CapabilitiesRequest { string device_id = 1; string session_handle = 2; }
message CapabilitiesReply { repeated string supported_modes = 1; }
message StartScanRequest {
  string device_id = 1;
  string session_handle = 2;
  uint32 dpi = 3;
  string color_mode = 4;
  bool duplex = 5;
}
message StartScanReply { string job_id = 1; }
message StreamImagesRequest { string job_id = 1; }
message ImageChunk {
  string job_id = 1;
  uint32 page_index = 2;
  uint64 offset = 3;
  bytes data = 4;
  bool final_chunk_for_page = 5;
  string mime_type = 6;
}
message CancelScanRequest { string job_id = 1; }
message CancelScanReply { bool accepted = 1; }
message JobStatusRequest { string job_id = 1; }
message JobStatusReply { string state = 1; }
message ControlEnvelope { string kind = 1; string correlation_id = 2; }
```

**Security warning:** `session_handle` and `vm_id` shown in the schema must be bound to server-validated mTLS identity and trusted local user verification; they are **not** authorization on their own. In implementation, use typed enums/errors, versioning, scoped credentials and server-side ownership storage.

### Image transfer design

- Stream per-page chunks with sequence/index, length limits, metadata and integrity checking.
- Negotiate or standardize image type (e.g., PNG/JPEG/TIFF) based on target application and scanner output; don't assume any format is accepted by every TWAIN mode.
- Support backpressure; bound in-memory buffers and number of outstanding jobs.
- Do not blindly restart an interrupted physical scan: an ADF could consume documents or return duplicates.
- Use job-level correlation, idempotent control operations when possible, and explicit unknown/partial completion states.

---

## 16. Startup and registration

```mermaid
sequenceDiagram
    participant OS as Windows startup
    participant H as Host broker
    participant D as Acquisition helper
    participant G as VM guest service
    participant U as User-session helper
    participant V as Virtual TWAIN
    OS->>H: Start host Windows Service
    H->>D: Enumerate accessible scanners
    D-->>H: Scanner inventory/capabilities
    OS->>G: Start guest Windows Service
    G->>H: Connect TLS, client certificate
    H-->>G: Verify enrolled VM identity
    G->>H: Register and establish event stream
    H-->>G: Permitted scanner inventory
    U->>G: Secure local session registration
    V->>U: Enumerate scanner on application demand
    U-->>V: Permitted virtual scanner and capabilities
```

**Failure handling:** host not running → guest reports unavailable and retries; invalid certificate → fail closed; scanner disconnected → event updates inventory, cancels incompatible jobs; user not logged in → no interactive acquisition helper unless backend supports headless capture.

---

## 17. Full scan and exception workflow

```mermaid
sequenceDiagram
  participant App as Guest TWAIN app
  participant Twain as Virtual TWAIN source
  participant User as Session helper
  participant G as Guest service
  participant H as Host broker
  participant A as Host WIA/TWAIN helper
  participant S as Physical scanner
  App->>Twain: Open source / request capabilities
  Twain->>User: Secure local request
  User->>G: Verified Windows logon context
  G->>H: GetCapabilities (mTLS)
  H-->>G: Valid scanner options
  G-->>Twain: Options via session helper
  App->>Twain: Start scan
  Twain->>User: Acquire with selected settings
  User->>G: Start scan as authenticated caller
  G->>H: StartScan
  H->>H: Authorize VM/user/device and obtain lock
  H->>A: Validate and invoke physical acquisition
  A->>S: Scanner driver operation
  S-->>A: Image page(s)
  A-->>H: Image with metadata
  H-->>G: Authenticated image chunk stream
  G-->>User: Job-owner-specific page data
  User-->>Twain: TWAIN transfer
  Twain-->>App: Transfer page and status
  H->>H: Release scanner, expire temporary output
```

### Error behavior table

| Situation | Guest-visible result | Host responsibility |
|---|---|---|
| Scanner busy with another owner | Busy or queued (policy) | Never run two uncontrolled physical jobs |
| Scanner unplugged | Device unavailable / acquisition failure | Invalidate inventory, release lease |
| User cancels | Cancellation status | Stop driver if supported, cleanup |
| Paper jam / ADF empty | Specific mapped device error | Preserve diagnostic code, no cross-user data |
| Connection drops after page 2 | Partial scan/unknown completion | Retain only authorized resumable data per policy; no blind rescan |
| Guest user logs off | Abort or bounded safe completion per policy | Revoke session, cleanup cached page data |
| Vendor TWAIN dialog appears | Prompt in valid host interactive context | Never display UI invisibly in Session 0 |
| Unsupported guest app | Explicit unsupported mode | Verify TWAIN source contract and bitness |

---

## 18. Building a virtual TWAIN data source

**This is a major critical-path feature, not a wrapper around gRPC.**

### Responsibilities

1. Register as a TWAIN Data Source discoverable by the appropriate TWAIN Data Source Manager (DSM).
2. Implement expected source state transitions and capability exchange.
3. Map app settings (resolution, pixel type, paper size, ADF, duplex) to the host's *actual* supported device capabilities.
4. Coordinate source open/enable, acquisition, per-page transfer and termination.
5. Support required transfer mechanisms for selected test apps; choose staged image transfer support deliberately rather than claiming universal compatibility.
6. Manage 32-bit vs 64-bit application/source expectations and supported TWAIN versions.
7. Use a **secure local user-broker IPC** rather than letting an untrusted app connect directly to host transport with an arbitrary Windows user name.
8. Handle application closure, status polling, pending transfers, cancellation and device busy states.

### TWAIN compatibility test applications

- A known TWAIN-compliant document capture application and a second app with different source negotiation.
- One 32-bit and one 64-bit test path (when supported).
- Single-page flatbed, ADF, duplex, color/gray, 300 and 600 DPI where device permits.
- Validate that the virtual source is consistently enumerated after user logoff/logon, reboot and agent reinstall.

### Possible staged delivery

- **Milestone A:** guest agent receives scanner inventory (not app-transparent).
- **Milestone B:** guest utility triggers remote scan and writes image (not app-transparent).
- **Milestone C:** virtual TWAIN data source enumerates and acquires in one target app (**first real transparency milestone**).
- **Milestone D:** broaden TWAIN transfer/capability compatibility and add robustness.

---

## 19. WIA support strategy

Microsoft WIA exposes imaging devices through the WIA API/service and driver architecture; it is not identical to TWAIN. A TWAIN source alone is **not** proof that a WIA-only application will discover a virtual scanner. [M1–M3]

### Implementation stages

- **Host acquisition:** prefer WIA for initial physical scanner proof of concept; support vendor TWAIN where hardware/drivers require it.
- **Guest application support v1:** TWAIN data source for apps that support TWAIN.
- **Guest WIA v2:** investigate a compliant virtual WIA device/minidriver and driver signing/Windows compatibility requirements. Evaluate whether app-level eSCL support can meet some use cases without a WIA virtual driver.
- **App compatibility tests:** explicitly record whether each target app discovers TWAIN, WIA, eSCL or USB device interfaces; no blanket compatibility claim.

**WIA/TWAIN coexistence caution:** when two driver stacks target the same physical device, locking/coexistence behavior may vary; Microsoft documents WIA–TWAIN locking issues. [M4]

---

## 20. Device locking and scheduler design

### Ownership model

`ScannerId → Lease { VM identity, Windows SID, logon session, job ID, start, expiry, state }`

- Lock one physical device for the active acquisition; configure whether to hold it during a multi-page job or whole interactive session.
- On a second request, return `BUSY` or enqueue within strict policy/timeout rather than running conflicting driver sessions.
- Never trust a client to release the lock; host retains authoritative ownership and cleanup.
- Enforce limits on scan duration, ADF page count, buffer size, concurrent connections and queue length.
- Distinguish **job cancellation** from **safe physical device release**; some drivers may take time to stop.

```mermaid
flowchart TD
  REQ[StartScan request] --> ID[Validate VM/user and capabilities]
  ID --> POLICY{Authorized?}
  POLICY -->|No| DENY[Reject]
  POLICY -->|Yes| LOCK{Device free?}
  LOCK -->|No| Q{Queue enabled?}
  Q -->|No| BUSY[Busy]
  Q -->|Yes| WAIT[Wait with deadline]
  WAIT --> LOCK
  LOCK -->|Yes| LEASE[Create exclusive lease]
  LEASE --> ACQ[Acquire + transfer pages]
  ACQ --> END[Complete/error/cancel]
  END --> CLEAN[Reconcile driver + clear data + release lease]
```

---

## 21. Security and privacy hardening

- **TLS:** use mutually authenticated TLS with an internal CA and secure certificate storage/rotation; disallow insecure fallback.
- **Service identity:** least-privilege Windows service accounts; separate scanner helper where driver/UI requires user context.
- **Host authorization:** allowlists for device, VM certificate identity and verified user/logon session.
- **Named pipes:** grant only required SIDs; verify actual connected caller, restrict impersonation and session crossing.
- **Memory/data:** avoid durable scan storage by default; encrypt or ACL temporary data; clear on completion/error; avoid sensitive image bytes in logging.
- **Network:** bind only the required interface; Windows Firewall allow restricted VM subnet and service port; prevent external/LAN exposure without deliberate deployment policy.
- **Input validation:** scanner options, page counts, file formats, image dimensions, chunk sizes and protobuf message limits.
- **Audit:** record device/job/user/VM/status/time without raw document contents; appropriate retention and access controls.
- **Installer trust:** signed binaries and update packages; service executable and TWAIN source protected against replacement by ordinary users.
- **Crash safety:** restartable services; detect orphaned leases and helper processes; require explicit recovery policy before refeeding originals.

---

## 22. Installation and operations

### Host installation

1. Install/test manufacturer driver; prove scanner works locally through WIA or TWAIN.
2. Install Host Broker service and acquisition helper.
3. Provision server certificate and trusted guest enrollment authority.
4. Select virtual network interface and explicit listener port.
5. Add narrowly scoped Windows Firewall inbound allow rule.
6. Configure scanner discovery and device allowlist; test policy and logging.
7. Start service and check health endpoint/logs without exposing scan data.

### Guest installation

1. Install Guest Agent Windows Service and per-user helper.
2. Install/register matching x86/x64 virtual TWAIN data source(s) for target apps.
3. Provision unique guest identity certificate and host trust chain.
4. Set reachable host address and verify mTLS; register VM.
5. Verify scanner enumeration as intended Windows user.
6. Perform first complete end-to-end scan in the target app.
7. Test logout/restart, cert failure and scanner busy before widening deployment.

### Operations features to plan

Central policy configuration, device inventory, certificate rollover, app/agent compatibility version, diagnostic bundle with PII redaction, installation logs, change management, rollback and license notices for bundled libraries.

---

## 23. Proposed repository / module structure

```text
windows-scanner-redirection/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── threat-model.md
│   ├── competitor-benchmarks.md
│   ├── scanner-compatibility-matrix.md
│   └── operational-runbook.md
├── proto/
│   └── scanner/v1/scanner.proto
├── common/
│   ├── protocol-contracts/
│   ├── auth-and-identity/
│   ├── scanner-models/
│   └── shared-errors/
├── host/
│   ├── scanner-broker-service/
│   ├── wia-acquisition-adapter/
│   ├── twain-acquisition-helper/
│   ├── user-session-launcher/
│   ├── device-inventory/
│   ├── authorization/
│   ├── lock-manager/
│   └── job-store/
├── guest/
│   ├── scanner-agent-service/
│   ├── per-user-session-helper/
│   ├── virtual-twain-datasource/
│   ├── local-ipc/
│   └── optional-wia-integration/
├── packaging/
│   ├── host-installer/
│   ├── guest-installer/
│   └── certificate-enrollment/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── scanner-hardware/
│   ├── compatibility/
│   ├── security/
│   └── failure-recovery/
└── tools/
    ├── simulated-scanner/
    ├── protocol-debugger/
    └── test-harness/
```

### Suggested stack

- **Host service and guest service:** C#/.NET (Windows APIs, service hosting and gRPC) or C++ where driver-level APIs compel it.
- **Virtual TWAIN:** C/C++ likely appropriate for native TWAIN data source ABI integration; verify SDK/tooling and licensing.
- **Physical capture:** WIA COM interfaces; vendor TWAIN integration via appropriate DSM and execution context.
- **Communication:** protobuf/gRPC over HTTP/2, TLS with client certificate authentication.
- **Local IPC:** named pipes with Windows ACLs; verify impersonation and caller session.
- **Automation:** PowerShell installation/diagnostics and CI Windows runners; signed installers/releases.
- **Storage:** no permanent scan-image DB needed for MVP; durable policy/metadata only where essential.

---

## 24. Implementation roadmap with exit gates

| Phase | Deliverable | Pass/fail exit gate |
|---|---|---|
| **0. Baseline** | Physical scanner + Windows host + Windows VM testbed | Device works locally; guest-to-host virtual network and firewall verified |
| **1. Host acquisition** | WIA scanner inventory and local image capture | Actual hardware captures full page, error and option enumeration |
| **2. Secure transport** | Host broker + guest agent + mTLS | Registered VM lists scanners; invalid cert rejected |
| **3. Remote acquisition** | Guest utility submits scan and receives image over gRPC | End-to-end scan via network with page integrity and cancellation |
| **4. Transparent TWAIN** | Native virtual TWAIN data source installed in guest | At least one unchanged TWAIN app enumerates and scans |
| **5. Isolation and locks** | Per-user helper, SID/token validation, leases | Two users/two guests cannot cross-access page data or overlap acquisitions |
| **6. Resilience** | Reconnect, restart, unplug, cancel, structured errors | Fault-injection tests pass without orphan lease or document leak |
| **7. Compatibility** | Multiple scanner drivers, ADF, duplex, app bitness | Published tested compatibility matrix |
| **8. Production readiness** | Installers, signing, policy, audit, monitoring | Security review and operational rollout checklist passed |
| **9. Optional expansion** | WIA guest integration and additional hypervisors | WIA-only app sees a compliant virtual scanner in verified environment |

No stage beyond initial research is claimed completed in the current Windows environment.

---

## 25. Test strategy and acceptance matrix

| Test ID | Scenario | Expected result |
|---|---|---|
| T01 | Scanner connected, VM and service online | Authorized virtual scanner enumerated |
| T02 | Host scanner not present | Guest shows unavailable without hang |
| T03 | Single-page flatbed scan | Correct image delivered to correct app |
| T04 | ADF multiple pages | Ordered complete pages, bounded memory |
| T05 | Duplex where supported | Proper front/back page order |
| T06 | Settings unsupported by hardware | Capabilities prevent/deny invalid options |
| T07 | Two VMs, same scanner simultaneously | Only one physical acquisition; defined busy/queue |
| T08 | Two users within one Windows guest | Token-bound job ownership and isolation |
| T09 | Unauthorized guest certificate | Connection denied |
| T10 | Wrong host certificate | Guest denies host |
| T11 | Guest app tries another job's ID | Authorization denied |
| T12 | Guest service restart during scan | Explicit failed/partial state, no leak |
| T13 | Host service restart | Leases reconciled, health restored |
| T14 | Scanner unplug mid-page | Error, cleanup, accurate device state |
| T15 | Windows user logs off mid-scan | Policy-defined abort and secured cleanup |
| T16 | Network interruption after page 1 | No silent duplicate rescans |
| T17 | Native TWAIN dialog in driver | Displayed in permitted interactive context |
| T18 | 32-bit TWAIN app on 64-bit OS | Compatible registered source where supported |
| T19 | 64-bit TWAIN app | Compatible registered source where supported |
| T20 | Image very large / multi-page | Backpressure, memory and size limits held |
| T21 | Firewall blocks connection | Clear diagnostic and retry |
| T22 | VM IP changes/reconnect | Guest re-resolves endpoint, identity retained |
| T23 | Driver hangs/cancels poorly | Timeout, helper recovery, no permanent lock |
| T24 | Multiple physical scanners | Correct device-to-user mapping |
| T25 | Update/reinstall | Registration survives or re-enrollment is explicit |
| T26 | Full RDP disconnect while VM stays running | Scanner transport behaves per independent network design |
| T27 | Malformed protobuf or image metadata | Validation error without service compromise |
| T28 | Temp file inspection across users | No unauthorized file/image access |

**Success metrics:** functional scan pass rate by driver/application, median/p95 scan latency compared to local acquisition, memory peak, reconnection success, lease cleanup time, and zero unauthorized image disclosures in isolation tests.

---

## 26. Performance, reliability and observability

### Measurement plan

- Scanner acquisition time vs transfer time vs guest TWAIN transfer time.
- Flatbed 300 DPI grayscale, 600 DPI color, ADF 10/50 pages, duplex and network interruption cases.
- CPU, memory, file I/O, gRPC throughput, chunk retransmission policy and queue wait times.
- Measure scanner hardware bottleneck independently; gRPC can be fast but cannot accelerate the physical scan mechanism.

### Telemetry fields

`timestamp, vm_identity, pseudonymized_user, logon_session, device_id, job_id, state, duration_ms, page_count, error_code, bytes_transferred, lease_duration_ms`.

Avoid storing page pixels, filenames or other document content in normal logs. Add redacted developer diagnostics only after secure opt-in.

---

## 27. Market evaluation and reverse-engineering research plan

This is a **functional/behavioral comparison** intended for authorized trial installations, public docs and interoperability testing—not bypassing vendor licensing, access controls or proprietary protections.

### High-priority evaluations

1. **Tricerat:** compare standard virtual-channel and TCP/IP modes using the same scanner and target app. Observe supported driver types, scanning in TCP mode, how device locking works, concurrent sessions, reconnect and audit behavior.
2. **FabulaTech:** inspect actual virtual TWAIN/WIA enumeration, bitness and app/driver compatibility; test its session mapping and supported remoting protocol configuration.
3. **NAPS2:** build fast eSCL baseline over an independent guest/host network and validate which Windows target apps support eSCL directly.
4. **TSScan:** use as benchmark for RDP-based user experience, scanning options and latency.
5. **USB-over-IP:** benchmark alternative when device-class transparency is essential; evaluate exclusive claims, host driver contention and security.
6. **Citrix/Omnissa:** benchmark enterprise policy, multi-user operation and redirection availability, not as architecture identical to ours.

### Evidence to capture in trial

Product/version, OS build, scanner make/model/driver, hypervisor, channel selection, host/guest IP/port (only authorized endpoint data), endpoint process structure, scanner enumeration, job owner, page hashes, timing, error/restart results and screen captures of supported settings. Do not infer a product's internal encryption mechanism merely from a port scan.

### Gap analysis questions

- Does a product require a remote desktop session to be connected to scan?
- Can it work host-to-VM on the same machine without RDP at all?
- Is the scanner exposed as TWAIN, WIA, USB or eSCL in the Windows guest?
- Can multiple VMs/users share it safely? Is scanner locking per job or per session?
- How are device grants enforced and documents kept private?
- Does it reconnect without duplicate ADF feed?
- What scanner driver UI and bitness are supported?
- What exact versions/licenses permit TCP-mode scanning in Tricerat?

---

## 28. Risks and open decisions

| Risk or open question | Impact | Mitigation / decision gate |
|---|---|---|
| Proprietary scanner drivers require UI | High | Prototype scanner helper in correct user session |
| Virtual TWAIN compatibility complexity | High | Select 1–2 supported apps and implement incremental TWAIN contract |
| WIA-only guest app requirement | High | Confirm early; separate virtual WIA feasibility spike |
| Unclear user identity in multi-session guest | Critical | Trusted IPC caller token + session mapping before multi-user release |
| Cross-VM images from cache/stream | Critical | Job-owner authorization on each operation and transfer |
| Tricerat TCP mode may already satisfy many goals | Market differentiation | Evaluate it first; avoid false exclusivity claim |
| Native USB passthrough may be simpler in some cases | Product strategy | Compare user experience and policy against explicit scanner-layer goals |
| Hypervisor virtual network differences | Medium | Support defined topology and document setup per hypervisor |
| Lost network mid-ADF | High | Explicit partial/unknown state; avoid automatic redo |
| Certificate rollover and service install | High | Implement enrollment, rotation, recovery and signed releases |
| Driver bitness and SDK licensing | High | Confirm vendor TWAIN SDK, 32/64-bit test harness, license review |

### Decision log

- **D1:** Linux-to-Linux and Windows-to-Windows are separate deliverables.
- **D2:** Windows scope is same-physical-host + Windows guest first; multi-host later.
- **D3:** No mandatory RDP/Citrix virtual channels; independent virtual networking is default.
- **D4:** Host WIA proof of concept first; vendor TWAIN fallbacks for compatibility.
- **D5:** Guest virtual TWAIN first; guest WIA separate follow-up.
- **D6:** Explicit identity, leases and stream routing; no implicit gRPC isolation.
- **D7:** Benchmark Tricerat both modes; do not misclassify TCP client as virtual-channel-only.

---

## 29. Glossary

- **VDI:** Virtual Desktop Infrastructure; here a Windows guest VM running the scanning application.
- **SANE:** Scanner Access Now Easy; common Linux scan API/backend ecosystem.
- **WIA:** Windows Image Acquisition; Windows imaging subsystem and API.
- **TWAIN:** Cross-application scanner integration standard using DSM/data source components.
- **DSM:** TWAIN Data Source Manager.
- **eSCL/AirScan:** HTTP-based scanner interface suitable for network discovery and acquisition.
- **HDX / ICA:** Citrix session/remoting technology; virtual-channel facilities are a form of session-integrated transport.
- **RDP virtual channel:** Extra logical stream transported within an RDP session.
- **mTLS:** Mutual TLS, where both ends present and verify credentials.
- **gRPC:** Structured RPC and streaming framework; HTTP/2 is typical transport.
- **SID:** Windows Security Identifier for security principal.
- **LUID/logon session:** Windows logon-session identity, important for per-session isolation.
- **Lease:** Host-authoritative exclusive physical scanner reservation, with expiry/recovery.
- **ADF:** Automatic Document Feeder.
- **WSD:** Web Services for Devices; WS-Scan is the scanning protocol family.

---

## 30. References and evidence quality

### Vendor and official technical sources

**Tricerat**

- [T1] Scanning client settings, virtual channel and scanner lock choices: https://docs.tricerat.com/reference/user-guide/scanning-client-scanning-settings-tab
- [T2] Configuration guide index, including TCP/IP Client for Endpoint and Scanning without virtual channels: https://docs.tricerat.com/how-to-guides/configuration
- [T3] TCPClient installation details: https://docs.tricerat.com/how-to-guides/installation/silent-install-switches-v731-or-newer
- [T4] Ports/Firewall, Gateway TCP 4600/TLS: https://docs.tricerat.com/reference/ports-and-firewall
- [T5] v7 requirements and printer/scanner over TCP/IP: https://docs.tricerat.com/reference/installation-guide/pro-enterprise/requirements

**FabulaTech, TSScan, network scanner sharing**

- [F1] FabulaTech Server overview, supported remote protocols: https://www.fabulatech.com/scanner-for-remote-desktop-server-help/overview.html
- [F2] FabulaTech virtual WIA/TWAIN scanner: https://www.fabulatech.com/scanner-for-remote-desktop-server-help/quick-start.html
- [TW1] Terminalworks TSScan vendor documentation: https://www.terminalworks.com/support/tsscan
- [TW2] Terminalworks remote desktop scanning: https://www.terminalworks.com/remote-desktop-scanning/
- [N1] NAPS2 scanner sharing via eSCL: https://www.naps2.com/doc/scanner-sharing/
- [N2] NAPS2 Windows scanning technology: https://www.naps2.com/windows-scanning

**Microsoft / OS architecture**

- [M1] WIA overview: https://learn.microsoft.com/en-us/windows/desktop/wia/-wia-startpage
- [M2] WIA architecture: https://learn.microsoft.com/en-us/windows-hardware/drivers/image/wia-architecture-overview
- [M3] TWAIN compatibility / data-source notes: https://learn.microsoft.com/en-us/windows-hardware/drivers/image/twain-compatibility
- [M4] WIA–TWAIN locking: https://learn.microsoft.com/en-us/windows-hardware/drivers/image/wia-twain-locking

### Source interpretation and limitations

- Sources were compared against the user's earlier Windows competitor research and refreshed vendor/official results on **10 December 2026**.
- Published vendor statements support **product capability classifications**; they do *not* reveal every proprietary internal protocol, scanner lock or authentication detail.
- Not documenting gRPC in a product does **not** prove a vendor never uses it internally.
- Actual device compatibility, session modes, versions, supported drivers, licensing and required installers must be validated in a controlled trial.
- Our architecture, sample API and deployment values are **proposals**, not completed or vendor-certified integrations.

---

## Final recommendation

Proceed in this order:

**(1)** Set up one Windows host + one Windows VM + one known-good physical scanner; **(2)** acquire locally with WIA; **(3)** connect secure host/guest agents and retrieve a real scan; **(4)** implement and validate a guest TWAIN data source in an unchanged scanning app; **(5)** add verified Windows-user isolation and scanner lease control; **(6)** harden, broaden compatibility and evaluate WIA guest integration.

For market research, **Tricerat conventional versus TCP mode is the most important comparison**, **FabulaTech is the most relevant virtual TWAIN/WIA benchmark**, and **NAPS2 is the most useful independently networked scanner protocol reference**.
