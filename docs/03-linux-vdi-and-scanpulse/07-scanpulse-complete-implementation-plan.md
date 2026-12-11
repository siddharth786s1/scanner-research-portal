# ScanPulse — Complete Architecture, Workflow, Structure & Implementation Plan

**Document type:** Engineering architecture and implementation blueprint  
**Version:** 1.1 (recreated and consolidated)  
**Prepared:** 11 December 2026  
**Primary scope:** Linux endpoint/base machine with physical scanner → Linux virtual desktop/VDI  
**Integration targets:** Accops HyWorks (first), HySecure-protected deployments (conditional), other VDI platforms (future)  
**Status:** Proposed architecture / implementation plan; NOT a record of completed implementation or certified compatibility.

> **Source and evidence boundary.** This document consolidates the product discussions, the supplied `TEST_PLAN.md` (82 cases), and the supplied "ScanPulse – Direct TCP Approach" diagram. The test plan defines intended behavior, not proof that the product already passes its tests. Accops API hooks, supported transport routes, implementation details, and target-version compatibility must be confirmed with authorized internal teams. Values such as IPs, TCP port 7600, timeouts, and directory paths are proposed defaults or illustrative examples unless explicitly identified as test-plan requirements.

---

## Contents

1. Product objective and supported scope
2. Architecture decision summary and open questions
3. Deployment topologies and network boundaries
4. Complete logical architecture
5. Components and responsibilities — endpoint
6. Components and responsibilities — VDI
7. Accops integration layer and ownership
8. Session startup, pairing, and shutdown workflow
9. Scanner discovery and end-to-end scan workflow
10. Network addressing, direct IP connectivity, and gateway strategy
11. Protocol and message contracts
12. Authentication, authorization, and security model
13. Scanner engine and device management
14. Image streaming, integrity, storage, and cleanup
15. Reliability, retry, lifecycle, and failure recovery
16. Repository / source-code structure
17. Deployment, services, configuration, and operations
18. Implementation work plan, phases, milestones, and work ownership
19. Test strategy, test-to-feature mapping, and acceptance
20. Risks, pending decisions, and production-readiness gate
21. Appendix A — Complete supplied test plan (82 cases)

---

## 1. Product objective and supported scope

### 1.1 What ScanPulse does

ScanPulse enables a scanning application inside a Linux VDI to use a physical scanner attached to the user's Linux endpoint, without USB passthrough or a scanner-specific RDP virtual channel. The endpoint retains physical device control. The VDI receives authenticated scanner inventory, options, scan results, and progress through a separate secure data path.

**Core data flow:**

`Physical USB scanner → Linux SANE → ScanPulse endpoint agent → authorized encrypted transport → Linux VDI service → protected local IPC → ScanPulse application → preview / PDF / image export`

**Control direction:** Application commands originate at the VDI and travel back to the endpoint on the already-established bidirectional connection. **Image data direction:** Endpoint → VDI.

### 1.2 Initial delivery boundary

- Linux scanner endpoint with compatible SANE backend.
- Linux guest with ScanPulse guest service and Qt application.
- A dedicated Linux VDI assigned to one authenticated user for the first release; shared multi-user session hosts are a distinct future workstream.
- Direct, routable endpoint-to-VDI network for the first prototype.
- User-bound authenticated session pairing and scanner ownership.
- Correct device discovery, scanning, integrity verification, preview and export.
- Defensive handling of network interruption, scanner error, app restart, VDI restart, and logout.

### 1.3 Explicitly not guaranteed by the first prototype

- Automatic operation through every HySecure gateway or arbitrary firewall.
- Universal compatibility with all Accops, Citrix, Horizon, or other VDI releases.
- Windows TWAIN/WIA compatibility.
- Transparent integration into every third-party Linux scanning application (requires an optional virtual SANE backend).
- Support for multiple concurrent users inside the same Linux VDI OS image without additional service/session isolation design.

### 1.4 Nonfunctional goals

- Strong per-endpoint and per-session authorization, not identity inferred from source IP.
- No unauthenticated scanner requests; no privileged/root network-facing components.
- Bounded memory and transfer queues even for large scans or slow links.
- No stale partial scan shown as a completed page.
- No retained scanned-page files on the endpoint in the baseline design.
- Instrumented, repeatable behavior against all 82 existing test cases.

---

## 2. Architecture decision summary and open questions

| Question | Baseline decision | Status / evidence needed |
|---|---|---|
| Scan engine | SANE / libsane on Linux endpoint; isolated scanner worker | Proposed; validate real scanner/driver |
| Network protocol | Custom framed TCP over mTLS | Chosen for direct TCP baseline; wire schema to finalize |
| TCP initiator | Endpoint/Base Agent connects **to** VDI listener | Matches `TEST_PLAN.md` and supplied diagram |
| TCP listener | Guest Service listens on configurable TCP **7600** | Test-plan target; confirm firewall/policy |
| Desktop connection | Separate desktop connection; FreeRDP → xrdp in test setup | Other HyWorks desktop paths may differ |
| Guest application connection | Local Unix-domain socket with peer permission checks | Proposed; implement and test |
| Connection startup | Launcher/session event starts agent pairing at VDI launch, before app | Test-plan requirement |
| Process lifetime | Persistent scanner path while authorized VDI session is active | Test-plan requirement; disconnect policy pending |
| Security | TLS client + server cert verification AND trusted session mapping | Required; exact identity claims TBD |
| Direct networking | Preferred for reachable endpoint–VDI networks | Check actual routes and firewall |
| Gateway scenario | Approved separate relay/tunnel transport when direct path unavailable | Proposed; do not assume HySecure forwards custom traffic |
| Scan ownership | One physical scanner job at a time; enforce endpoint/user/session | Proposed critical control |
| Product integration | Accops adapter obtains session assignment/expiry and policy | Authorized integration hooks TBD |

**Important caveat:** Earlier product discussions also considered VDI → Base. This blueprint intentionally chooses **Base → VDI** because the uploaded test plan specifies that direction. A bidirectional TCP stream still carries control requests from guest to agent and images from agent to guest.

---

## 3. Deployment topologies and network boundaries

### 3.1 Local Linux host + Linux VM (single physical computer)

```mermaid
flowchart LR
  subgraph H["Physical Linux Host"]
    S["USB scanner"] --> SA["SANE + ScanPulse Agent"]
    R["FreeRDP client"]
  end
  subgraph V["Linux Guest / VDI"]
    X["xrdp desktop endpoint"]
    GS["ScanPulse Guest Service :7600"] --> APP["Local IPC / ScanPulse App"]
  end
  R -->|"Desktop channel; e.g. TCP 3389"| X
  SA <-->|"Separate TCP/IP + mTLS"| GS
```

Example **only**: host virtual bridge `192.168.122.1`; Linux guest `192.168.122.50`; guest ScanPulse listener `192.168.122.50:7600`. VM and host normally have different private addresses. NAT or a host bridge can provide a reachable host↔guest path, depending on network setup. Do not hard-code these example addresses.

### 3.2 Remote HyWorks desktop / enterprise data center

```mermaid
flowchart LR
  U["Remote Linux endpoint + scanner"] --> D["Desktop client"]
  D --> GW["VDI access gateway if configured"] --> V["Assigned Linux VDI"]
  U <-->|"Direct scanner TCP only when route allowed"| V
  U -.->|"Alternative: approved ScanPulse relay/tunnel"| REL["Authorized relay service"]
  REL -.->|"Encrypted, authorized transport"| V
  CTRL["HyWorks session/control plane"] -.->|"User + endpoint + VDI + session claims"| U
  CTRL -.->|"Authorized session mapping"| V
```

**Remote deployment difference:** The endpoint's ability to open the desktop does **not** prove it can reach the VDI on `:7600`. HySecure-related network access, gateway transport capabilities, and integration permissions must be separately established. A relay is **our proposed service** unless Accops confirms an approved, reusable mechanism; it is not claimed as a built-in HySecure pass-through.

### 3.3 Assumptions that need explicit validation

1. Can a nonprivileged endpoint user process access a SANE scanner via device ACL/udev permissions?
2. Can the assigned guest IP be reached from the endpoint, including after guest reallocation?
3. Can a permitted process bind TCP 7600 on the guest and accept traffic from an authorized endpoint?
4. Is the assigned guest dedicated to one login session? For shared hosts, isolate the network-facing service by OS user/session or redesign the broker.
5. How are session credentials and endpoint certificate identities provisioned and revoked?
6. Does VDI session startup actually create a user systemd session and its `XDG_RUNTIME_DIR` in the test environment?

---

## 4. Complete logical architecture

```mermaid
flowchart TB
  subgraph C["ACCOPS CONTROL / POLICY PLANE — integration proposed"]
    HW["HyWorks assigned VDI + session lifecycle"] --> AD["ScanPulse platform adapter"]
    HS["HySecure gateway / access policy"] -.-> AD
  end
  subgraph E["LINUX ENDPOINT / BASE MACHINE"]
    P["Physical scanner"] <--> S["SANE driver / libsane"]
    S <--> W["Scanner worker"]
    W <--> J["Job manager / device lock"]
    J <--> A["ScanPulse endpoint agent / TLS client"]
    L["VDI launcher / pairing bootstrap"] --> A
  end
  subgraph T["TRANSPORT ABSTRACTION"]
    CH{"Allowed route"}
    DI["Direct TCP/mTLS"]
    RE["Approved relay/tunnel — future"]
    CH --> DI
    CH --> RE
  end
  subgraph G["LINUX VDI"]
    V["ScanPulse Guest Service / TLS server"]
    AU["Authorization + session manager"]
    U["Unix-domain IPC socket"]
    APP["ScanPulse Qt app"]
    ALT["Optional virtual SANE backend"]
    V <--> AU <--> U
    U <--> APP
    U <--> ALT
  end
  A <--> CH
  DI <--> V
  RE <--> V
  AD -.->|"Trusted pairing + policy"| A
  AD -.->|"Session authorization context"| AU
```

**Separate channels:** A desktop protocol/connection transports screen, keyboard, and mouse. The ScanPulse secure transport separately transports scanner requests, metadata, and page bytes. Neither xrdp changes nor an RDP virtual channel are required for the baseline direct IP design, but enterprise gateways can still control whether that IP route is accessible.

---

## 5. Components and responsibilities — endpoint

| Module | Main responsibility | Key APIs / actions | Failure boundary |
|---|---|---|---|
| `launcher` | Start VDI and authorized ScanPulse pairing together | `on_session_assigned`, `on_session_end` | Must not guess endpoints from untrusted user input |
| `endpoint-discovery` | Obtain signed/authorized guest endpoint and session token | `resolve_endpoint(session_id)` | Retry safely when missing or expired |
| `agent` | Persistent client connection, TLS, framing, retries | `connect`, `send`, `receive`, `stop` | Restart independent of GUI |
| `protocol` | Encode/decode versioned frames and strict size limits | `parse_frame`, `serialize_frame` | Reject unknown critical/malformed frames |
| `scanner-catalog` | SANE scanner inventory and supported capabilities | `list_devices`, `get_options` | Device can change between list and scan |
| `scanner-worker` | Execute and cancel physical scans | `start_scan`, `cancel_scan`, `read_page` | Hung scanner must not hang transport/UI |
| `job-manager` | Enforce ownership and device-exclusive locks | `acquire`, `release`, `expire` | Reject cross-user/concurrent jobs |
| `file-streamer` | Chunk and hash image bytes | `FILE_BEGIN/CHUNK/END` | Backpressure and memory bound |
| `observability` | Structured logs, tracing, health and diagnosis | events, counters, correlation IDs | Never log image payloads or secrets |

### Endpoint runtime requirements

- Run the agent as the logged-in endpoint user, following the supplied test plan.
- Restrict physical scanner access through appropriate device permissions; do not simply run agent as root.
- Start/restart through a tested systemd user service or approved desktop launcher.
- Keep captured image data in memory only within explicitly bounded limits; spool only if security and cleanup requirements are revised.
- Terminate a stuck `scanimage` subprocess or isolate a blocked SANE backend from the main network process.
- Reject scan requests lacking current session authorization, even if TLS connects successfully.

---

## 6. Components and responsibilities — VDI

| Module | Responsibility | Implementation direction |
|---|---|---|
| `guest-service` | Listen for endpoint TLS connection, own device/session state | C++17 / Qt 6 network or TLS stack; Linux systemd user service where practical |
| `guest-authz` | Verify certificate identity and session association | Short-lived session claims + policy checks |
| `guest-job-router` | Route list, option, scan and cancel requests; prevent mixed-up jobs | Per-session request and job IDs |
| `guest-page-receiver` | Bound file receive, enforce SHA-256, ACK/NACK and cleanup | Stream-to-temp only if explicitly approved; otherwise bounded RAM |
| `guest-ipc` | Expose scanner operations to same user's local clients | Unix-domain socket in user runtime directory, verify peer credentials |
| `scanpulse-qt-app` | Scanner picker, options, scan, progress, cancel, preview, PDF/image export | Qt 6 Widgets or equivalent approved UI |
| `virtual-sane-backend` | Optional bridge for arbitrary SANE-compatible Linux guest apps | Separate P2 feature; must follow SANE backend ABI |
| `guest-diagnostics` | Show connection, session, device and scanning status | No secrets or document payload in logs |

### Correct xrdp relationship

The desktop client (**FreeRDP**) connects to **xrdp** in the VDI (example TCP 3389). xrdp manages/authenticates the graphical desktop session; it is **not** the ScanPulse scanner service. The ScanPulse application runs *in* that session and contacts the ScanPulse service via local IPC. In an Accops environment using another desktop protocol or agent, the platform adapter must respond to that platform's actual session lifecycle instead of assuming xrdp everywhere.

### One-VDI-per-user restriction

The test diagram identifies **one VDI per user**. Keep that as an MVP deployment assumption. If multiple Linux users connect concurrently to one VM, a single process listening on one port cannot safely assume the OS's currently logged-in user. Introduce an authorization broker, per-session binding, or distinct service endpoints and retest session isolation before claiming support.

---

## 7. Accops integration layer and ownership

### 7.1 Functional integration contract (proposed, subject to internal API validation)

The ScanPulse platform adapter needs the following **trusted** data, not merely a VDI IP string:

```text
SessionAssignment {
  platform: "accops_hyworks";
  endpoint_id: opaque_trusted_identity;
  user_subject: immutable_authenticated_user_id;
  desktop_id: opaque_vdi_identifier;
  session_id: unique_session_identifier;
  guest_endpoint: host_or_IP + port + transport_policy;
  expires_at: absolute_timestamp;
  policy: scanner_redirection_allowed + scanner_scope;
  signed_or_authorized_provenance: verified;
}
```

The actual internal HyWorks event or API names above are **not known** from the provided materials. These are *our required interface fields*; map them to real supported integration interfaces during Phase 1. Avoid inventing private API URLs.

### 7.2 Required lifecycle events

- **VDI assigned:** Pair endpoint and guest to the correct user/session and hand out authorized network endpoint.
- **Session active:** Enable or maintain scanner channel after both sides verify access.
- **Reconnect:** Revalidate current session and rebind scanner channel if permitted.
- **Desktop reassigned / VM replaced:** Stop using old IP; revoke old pairing, establish fresh session.
- **Logout / session expiry:** Close channel and revoke capability; cancel active jobs.
- **Administrative policy change:** Re-evaluate scan permissions immediately or at a bounded interval.

### 7.3 HySecure deployment policy

A secure access gateway controls which routes are available. Our direct TCP listener cannot be assumed reachable from an internet endpoint. Choose an **explicitly approved** option:

1. Direct scanner TCP over permitted VPN/private route, if confirmed by security and networking teams.
2. A documented, supported gateway extension if Accops provides it and approves usage.
3. A dedicated ScanPulse relay with mutually authenticated outbound connections where approved.

Do not expose guest port 7600 broadly on the public internet or bypass platform policy simply to make a demo work.

---

## 8. Session startup, pairing, and shutdown workflow

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant Launch as ScanPulse/HyWorks Launcher
  participant Ctrl as HyWorks Session Adapter
  participant RDP as Desktop Client
  participant Desk as VDI Desktop/xrdp
  participant Agent as Endpoint Agent
  participant GS as Guest Service
  User->>Launch: Start VDI
  Launch->>Ctrl: Request authorized assignment
  Ctrl-->>Launch: Endpoint + user + VDI + session + expiry
  Launch->>RDP: Start desktop session
  RDP->>Desk: Desktop connection
  Desk-->>User: User desktop established
  Launch->>Agent: Provide verified pairing context
  Agent->>GS: Connect guest IP:7600 + mTLS
  GS->>GS: Verify cert, session authorization and limits
  GS-->>Agent: HELLO_ACK / session accepted
  loop Idle connection
    Agent->>GS: PING
    GS-->>Agent: PONG
  end
  Note over Agent,GS: Qt app may be closed; authorized path stays available
  User->>Desk: Log out
  Ctrl-->>Agent: End/revoke session
  Agent->>GS: Close connection and cancel jobs
```

**Startup behavior from supplied tests:** Agent should retry as service starts later, use growing retry delays (illustrative 2 → 4 → 8 seconds to about 30 seconds maximum), and be ready before the app opens. The app can close and reopen without tearing down the authenticated transport. Logging out must terminate the authorized scanner path. Closing only the RDP window **without** logout is an outstanding policy decision (test `CONN-06`).

### 8.1 Pairing algorithm

1. Obtain session assignment from an authorized platform source or a secure MVP bootstrap mechanism.
2. Validate issuer/signature, expiry, user identity, guest identity, and permitted scanner policy.
3. Resolve guest endpoint; ensure it is allowed by deployment network policy.
4. Establish TLS and validate the guest server certificate against a configured trust anchor and expected guest identity.
5. Guest validates the agent client identity and maps it to **this** authorized session (not merely the machine).
6. Exchange protocol version, capabilities, maximum frame sizes and session binding proof.
7. Advertise scanner availability only after successful authorization.
8. Track session revocation and reconnection with new binding proofs as needed.

### 8.2 Connection state machine

```mermaid
stateDiagram-v2
  [*] --> WaitingForSession
  WaitingForSession --> ResolvingGuest: Authorized assignment
  ResolvingGuest --> Connecting: Endpoint known
  Connecting --> Authenticating: TCP connected
  Authenticating --> Active: mTLS + HELLO + session auth
  Active --> Reconnecting: Network/heartbeat failure
  Reconnecting --> ResolvingGuest: Backoff, fresh endpoint
  Connecting --> Reconnecting: Connection failure
  Authenticating --> Quarantined: Invalid identity/session
  Quarantined --> WaitingForSession: New approved assignment
  Active --> Closed: Logout / revocation
  Reconnecting --> Closed: Logout / revocation
  Closed --> [*]
```

**Safety:** Do not retry unauthorized identities aggressively; fail closed and require renewed trusted session context. Network failures may retry with backoff and jitter; invalid credentials or mismatched users should not be treated as transient network errors.

---

## 9. Scanner discovery and end-to-end scan workflow

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant UI as Qt App
  participant IPC as Local IPC
  participant GS as Guest Service
  participant AG as Endpoint Agent
  participant JM as Job/Device Lock
  participant SANE as SANE Worker
  participant HW as Scanner
  User->>UI: Open app / list scanners
  UI->>IPC: LIST_SCANNERS
  IPC->>GS: Authorized local request
  GS->>AG: LIST_SCANNERS (session-bound)
  AG->>SANE: sane_get_devices / discovery
  SANE-->>AG: List + device IDs
  AG-->>GS: SCANNER_LIST
  GS-->>UI: Available scanners
  User->>UI: Select scanner and settings
  UI->>GS: GET_SCANNER_OPTS / SCAN_START
  GS->>AG: SCAN_START_OPTS + job_id
  AG->>JM: Validate session + lock scanner
  JM->>SANE: Acquire page
  SANE->>HW: Scan with options
  HW-->>SANE: Page bytes
  SANE-->>AG: Image stream / status
  AG->>GS: FILE_BEGIN / numbered FILE_CHUNK / FILE_END
  GS->>GS: Validate bounds, size and SHA-256
  GS-->>AG: FILE_ACK or FILE_NACK
  GS-->>UI: Verified page only
  UI-->>User: Preview / export PDF or image
  AG->>JM: Release lock and image buffers
```

**Practical rule:** Before `SCAN_START`, refresh or validate the scanner's current capabilities because the device may have been unplugged or replaced since discovery. Request settings must be checked against SANE-supported option descriptors, never accepted as arbitrary command-line arguments to a privileged process.

### 9.1 Scan job lifecycle

```mermaid
stateDiagram-v2
  [*] --> New
  New --> Validating: SCAN_START
  Validating --> Rejected: Invalid permission/device/options
  Validating --> Queued: Resource allowed
  Queued --> Acquiring: Device lock acquired
  Acquiring --> Scanning: Scanner starts
  Scanning --> Transferring: Page acquired
  Transferring --> Verifying: FILE_END received
  Verifying --> Complete: Hash/size verified + ACK
  Verifying --> Retry: NACK within retry budget
  Retry --> Transferring
  Scanning --> Failed: Timeout/unplug/error
  Transferring --> Failed: Disconnect/timeout
  New --> Cancelled: Cancel
  Queued --> Cancelled: Cancel
  Scanning --> Cancelled: Cancel
  Transferring --> Cancelled: Cancel
  Complete --> [*]
  Rejected --> [*]
  Failed --> [*]
  Cancelled --> [*]
```

### 9.2 User-visible states

`Connecting`, `Scanner unavailable`, `Ready`, `Scanning`, `Receiving page`, `Verifying`, `Preview ready`, `Cancelled`, `Scan timed out`, `Scanner busy`, `Network disconnected`.

### 9.3 Multipage / ADF extension

Represent a scan as one `job_id` containing multiple `page_id`s. Validate page ordering, feeder empty vs jam, duplex, number of pages, cancellation across pages, and page-wise ACK. Do not advertise ADF/duplex if the physical SANE device does not support it.

---

## 10. Network addressing, direct IP connectivity, and gateway strategy

### 10.1 What an IP address means

A Linux VDI usually has its own IP address on a virtual or enterprise network; it does not automatically use the physical host's IP for incoming connections. Local virtualization may provide NAT, a bridge, or an isolated host/guest network. A remote enterprise VDI may only have a private data-center address unreachable from the endpoint without a permitted route.

For the **selected Base → VDI direction**, the Agent must learn the **VDI endpoint** (IP/DNS plus port) from a **trusted session assignment**. The VDI does **not** need to know the Base's IP in advance to accept the TCP connection. The guest still learns the peer network address on connection but must not use that address as authentication.

### 10.2 Network ports

| Flow | Source → destination | Example port | Required when |
|---|---|---:|---|
| Desktop access (test setup) | Endpoint FreeRDP → guest xrdp | TCP 3389 | xrdp is selected desktop endpoint; can differ in Accops deployments |
| Scanner control and data | Endpoint Agent → guest Service | TCP 7600 | Direct TCP transport is used |
| Guest app IPC | Guest app ↔ guest service | Unix socket, no TCP port | Always for standalone app |
| Accops session control | Platform-specific clients ↔ controllers | **TBD** | Platform integration; don't invent endpoints/ports |
| Relay alternative | Endpoint and VDI → authorized relay | **TBD** | Direct path blocked and relay approved |

**Firewall posture:** Allow TCP 7600 only from authorized endpoint/network segments, not from arbitrary internet sources. The endpoint needs no inbound **ScanPulse** listener for this design; it can still have unrelated inbound services. The guest may also have desktop and management listeners; therefore, do not state that 7600 is the guest's only inbound port.

### 10.3 Direct / relay selection

```mermaid
flowchart TD
  A["VDI assigned by trusted platform"] --> B{"Direct endpoint-to-VDI path approved?"}
  B -->|"Yes"| C["Resolve current guest address and port"]
  C --> D{"Reachability + mTLS + authorization pass?"}
  D -->|"Yes"| E["Direct TCP scanner session"]
  D -->|"No"| F["Report unavailable / policy-controlled fallback"]
  B -->|"No"| G{"Approved relay or tunnel exists?"}
  G -->|"Yes"| H["Mutually authenticated relay session"]
  G -->|"No"| F
  H --> I["End-to-end authorized scan protocol"]
```

A relay design may have outbound TLS connections from both endpoint and guest, but it introduces deployment, auditing, availability and certificate-management requirements. Never tunnel through HySecure or other gateway paths without explicit permission and supported integration.

### 10.4 First connectivity checks (test environment only)

On the guest, validate the service bound to the correct interface and confirm port policy using `ss -lntp` and service logs. From the endpoint, test a TCP connect to the assigned guest address, then perform a **real mTLS handshake with validated identities**. A successful ping alone does not prove TCP 7600 works, and a successful TCP connect alone does not prove session authorization works.

---

## 11. Protocol and message contracts

### 11.1 Framed message envelope (proposed; final wire spec required)

The application protocol runs **inside TLS**, over a persistent, bidirectional byte stream. TCP is stream-oriented: one `recv` is not guaranteed to correspond to one message. Define explicit frame boundaries, per-type length limits and maximum in-flight work.

```text
Frame {
  version: uint16;               // negotiated protocol version
  type: enum;                    // see below
  flags: uint16;
  request_id: UUID;              // correlates request/reply
  session_id: opaque_id;         // authenticated/bound separately
  job_id: UUID_or_empty;
  payload_length: uint32;        // bounded before allocation
  payload: binary_or_structured;
}
```

This is a **logical schema**, not an interoperable, already-implemented binary layout. The engineering team must choose message encoding, byte order, magic/version, header/checksum policy, and compatibility rules before coding both sides.

### 11.2 Core message types

| Group | Message | Direction | Purpose |
|---|---|---|---|
| Pairing | `HELLO`, `HELLO_ACK`, `ERROR` | Both | Version, capabilities, session proof, rejection |
| Health | `PING`, `PONG`, `GOODBYE` | Both | Idle health, clean termination |
| Discovery | `LIST_SCANNERS`, `SCANNER_LIST` | Guest ↔ endpoint | Inventory |
| Options | `GET_SCANNER_OPTS`, `SCANNER_OPTS` | Guest ↔ endpoint | Device-specific scan capabilities |
| Scan | `SCAN_START_OPTS`, `SCAN_ACCEPTED`, `SCAN_STATUS` | Guest ↔ endpoint | Start and track job |
| Cancellation | `SCAN_CANCEL`, `SCAN_CANCELLED` | Guest ↔ endpoint | Stop safe work |
| Results | `FILE_BEGIN`, `FILE_CHUNK`, `FILE_END` | Endpoint → guest | Bounded page transfer |
| Reliability | `FILE_ACK`, `FILE_NACK` | Guest → endpoint | Verify / reject complete page |
| Failure | `SCAN_ERROR`, `PROTOCOL_ERROR` | Both | Clear typed error condition |

### 11.3 Proposed controls

- Require monotonic chunk sequence numbers per page, explicit offset and total size.
- Each page declares SHA-256 over the final byte sequence; guest validates before ACK.
- Version negotiation fails safely when a required feature is unsupported (`PATH-05`).
- **Transport ACK is not user export:** The guest ACK means it has a verified page; exporting to local disk remains a separate app operation.
- Reject impossible lengths and state transitions before allocating large buffers.
- Bind `request_id`, `job_id`, `page_id`, scanner ID, user, endpoint and session together.
- Enforce maximum active connections, jobs, chunks, and traffic per session.
- Use explicit cancellation and timeout responses to prevent UI hangs.
- Retry whole verified pages or resumable chunks only under a specified idempotent policy; do not accidentally operate the physical scanner twice for duplicate `SCAN_START`.

### 11.4 Suggested typed errors

`AUTH_FAILED`, `SESSION_EXPIRED`, `VERSION_UNSUPPORTED`, `DEVICE_NOT_FOUND`, `DEVICE_BUSY`, `INVALID_SCAN_OPTION`, `NO_PAPER`, `PAPER_JAM`, `SCAN_TIMEOUT`, `SCAN_CANCELLED`, `TRANSFER_TIMEOUT`, `INTEGRITY_FAILURE`, `NETWORK_UNAVAILABLE`, `RESOURCE_LIMIT`, `POLICY_DENIED`.

---

## 12. Authentication, authorization, and security model

### 12.1 Trust layers

1. **Transport identity:** Mutual TLS verifies service/agent certificates against configured trust roots and their expected identities. TLS 1.2+ is the minimum in the supplied test plan; prefer modern TLS 1.3 where available.
2. **Platform session:** Separately verify user identity, endpoint identity, assigned guest, session ID and expiry using a trusted Accops integration or secure prototype binding.
3. **Operation authorization:** Check whether this user/session may access this scanner and start/cancel this particular job.
4. **Local app identity:** Unix-socket permissions plus peer credentials to ensure guest operations come from the correct local OS user.

A **valid company-issued certificate by itself is insufficient**: test `SEC-09` explicitly rejects user B's valid Agent connecting to user A's VDI. The guest must compare a trusted user identity claim to the currently authorized session. Do not rely on usernames alone if identities are not globally unique; use immutable principals.

### 12.2 Certificate lifecycle

- Provision per-agent and per-guest service credentials through approved management.
- Protect private keys using OS file permissions/keystores and appropriate service users; never distribute the company CA private key.
- Configure expected server name/identity checks; no "trust all certificates" mode in production.
- Plan rotation, expiry warning, revocation/re-enrollment, and policy expiry.
- Avoid copying a single private key into every base machine.
- Reject unknown CA, expired/not-yet-valid certificates and unsupported TLS versions, in line with `SEC-01..04` and `SEC-10`.

### 12.3 Local service isolation

A possible local IPC path is `$XDG_RUNTIME_DIR/scanpulse/guest.sock`. Use `0700` runtime directory and a restrictive socket mode, then verify connecting `SO_PEERCRED` UID or equivalent kernel-issued peer identity. Check operation permissions regardless of socket access. The exact path depends on the supported distro and session manager.

### 12.4 Data handling

- Minimize scan data retention; avoid endpoint disk writes in the baseline.
- If images are buffered in memory, size bounds and explicit zeroization best-effort policies are required; don't guarantee that C++ automatic object destruction securely erases all memory.
- Do not log document bytes, credentials, secret session tokens, or personal data.
- An authorized export on the **VDI** may create a PDF/image on disk; distinguish this from prohibited residual files on the **endpoint**.
- On logout, cancellation, transfer timeout and failed hash, clear temporary receiver state and release job/device ownership.

### 12.5 Threats to cover

- Rogue endpoint with a valid but wrong user's certificate.
- Stale session token reused after desktop reassignment.
- Cross-VDI scanner request or cross-user page routing.
- Unexpected/oversized protocol messages and chunk reordering.
- Local IPC access by another Linux user.
- Resource exhaustion through repeated scans, transfers or simultaneous connections.
- Exposed TCP listener through gateway or firewall misconfiguration.
- Denial of service via hung SANE driver / scanner unplugging.

---

## 13. Scanner engine and device management

### 13.1 Linux backend baseline

The endpoint can call SANE via `libsane` for scanner enumeration, option inspection, acquisition and cancellation; alternatively, `scanimage` can be used in an early prototype with **fixed, validated arguments** and a controlled subprocess. Confirm SANE library and scanner permissions with the actual target hardware.

### 13.2 Minimal operations

```text
list_scanners() -> Scanner[]
get_scanner_options(scanner_id) -> OptionDescriptor[]
start_scan(session, scanner_id, validated_options, job_id) -> JobStatus
read_page_stream(job_id) -> BoundedChunkStream
cancel_scan(job_id) -> Result
release_scanner(job_id) -> Result
```

### 13.3 Device identity and locks

- Device IDs should be stable where possible, but hardware may present temporary backend names.
- Recheck device presence and options when a scan starts; don't trust a stale UI list.
- Ensure one active physical acquisition per device (and handle external local applications returning busy).
- Acquire a device lock before acquisition, release in a `finally`/RAII-style cleanup after all terminal states.
- Handle unplugging, power off, empty feeder, paper jam, swapped scanner model, backend timeout.
- Use a worker or subprocess boundary that permits termination of a hung operation without killing the agent network loop.

### 13.4 Virtual SANE backend — future option

The first UI-only product works through the ScanPulse Qt app. To make other SANE-compatible applications in the Linux VDI see remote scanners, implement a **guest virtual SANE backend** that exposes the expected backend interface and forwards operations to the guest service. That adds a separate ABI/API compatibility surface and should not be assumed part of Phase 2.

---

## 14. Image streaming, integrity, storage, and cleanup

### 14.1 Transfer lifecycle

```mermaid
flowchart LR
  A["Scan page acquired"] --> B["FILE_BEGIN: job, page, size, limits"]
  B --> C["Send bounded numbered chunks"]
  C --> D["FILE_END: SHA-256"]
  D --> E{"Guest verifies exact bytes + expected hash?"}
  E -->|"Yes"| F["FILE_ACK; make page visible"]
  E -->|"No"| G["FILE_NACK / controlled retry"]
  G --> H{"Retry budget available?"}
  H -->|"Yes"| C
  H -->|"No"| I["Fail, discard partial output"]
  F --> J["Release endpoint buffer/lock"]
  I --> J
```

### 14.2 Test-plan concrete details

- File-size test examples: ~1 MB, ~100 MB at 600 dpi, and a high-resolution oversize case.
- Suggested chunk example: 64 KiB. `FT-03` explicitly tests sizes divisible by 64 KiB. Final chunk size logic must handle exact multiples and sub-chunk files correctly.
- Validate SHA-256 and issue `FILE_ACK` on a verified page; `FILE_NACK` when corrupt.
- Slow-network handling must not let bulk page data starve heartbeat (`BW-02`).
- The supplied test plan expects a file stall to time out after about 30 seconds without a chunk (`NET-06`), but a slow connection still needs a realistic progress-based timeout policy rather than a simple wall-clock cutoff.
- On loss before ACK, decide whether buffered page data are retained for bounded retry or discarded; the test plan expects no persistent files and clean recovery, but the exact bounded resend mechanism needs a product-level decision.

### 14.3 Capacity and backpressure

A single ~100 MB page should not imply unbounded RAM copies on both processes. Prefer a bounded producer/consumer queue and streamable consumer. If the receiver's proposed in-memory page-size limit is smaller than required image sizes, either (a) use an approved secure temporary receiver file with strict cleanup and disk-space handling, **only on the VDI**, or (b) provide a controlled size-limit error. Align memory, maximum file size, and allowed on-disk staging with security owners before implementation.

### 14.4 Exactly when to discard

- Endpoint: after verified ACK, failed/aborted transfer, session expiry, app cancel or explicit recovery policy deadline.
- Guest: on mismatched checksum, missing/duplicate chunk, size overflow, crash recovery and incomplete transfer.
- Do not present partially transferred data as a completed scan.
- Confirm no scan bytes in endpoint filesystem and no image payloads in logs (`CLN-01..04`).

---

## 15. Reliability, retry, lifecycle, and failure recovery

### 15.1 Retry and heartbeat targets from supplied tests

- Endpoint attempts to connect after VDI launch, even before opening the app.
- Backoff examples: 2 s, 4 s, 8 s, ... capped near 30 s; add jitter if operating at fleet scale.
- PING/PONG while idle; mark dead after a configured prolonged heartbeat timeout (test plan suggests ~30 s without PONG).
- Restart the agent and guest service after a crash using systemd and revalidate the session.
- On connection loss, show `Scanner disconnected` rather than freezing the app.
- After reconnection, complete **new** scans reliably; automatic continuation of an interrupted old scan requires an explicit state/replay decision.

### 15.2 Failure response table

| Failure | Expected behavior | Tests |
|---|---|---|
| Guest not ready | Retry in background; no busy-loop | `PATH-02/03` |
| Guest IP stale | Re-resolve trusted assignment; no crash | `PATH-04`, `CONN-05` |
| TLS identity fails | Reject, log reason without secret, no scan | `SEC-01..04`, `SEC-09/10` |
| Scanner unplugged during scan | Stop job, error, preserve transport, release lock | `UNP-01/02/03` |
| Scanner hangs | Timeout worker/process; app responsive | `UNP-05` |
| Scanner busy | Fail/queue according to policy; no double acquisition | `SCE-01/02` |
| Network loss during transfer | No partial display, safe cleanup; reconnect later | `NET-01..06` |
| Slow / lossy network | Bounded data flow; heartbeats remain serviced | `BW-01..05`, `CONN-04` |
| Guest disk full on export | Explicit export error | `RES-01` |
| Application crash | Preserve authorized channel, cancel orphaned work | `CRASH-03` |
| Agent/Service crash | Systemd restart and reauthorize | `CRASH-01/02` |
| Desktop logout | Revoke session and shut scanner path | `PATH-08` |

### 15.3 Retry semantics and idempotency

- Each `SCAN_START` has a unique job ID, authorized user and scanner ID.
- Duplicate requests must not produce duplicate physical scanning.
- `FILE_NACK` can trigger a bounded page resend *from existing data*, not a duplicate scan unless the user explicitly chooses to rescan.
- Cancellation must work during acquisition and slow transfer, preserving the secure session for later work.
- If an endpoint reconnects into a different assigned VDI/user session, destroy old job state and refuse reuse of stale page chunks.

### 15.4 Session disconnect policy (open)

The source test plan does not settle what happens if the RDP window closes but the server-side desktop session survives. Either **close ScanPulse connection on desktop detach** or **retain while logged-in and policy permits**. Select one and test consistently under `CONN-06`. Don't conflate desktop window closure with OS logout.

---

## 16. Repository / source-code structure

```text
scanpulse/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── protocol.md
│   ├── accops-integration-contract.md
│   ├── threat-model.md
│   ├── deployment-guide.md
│   ├── operations-runbook.md
│   └── compatibility-matrix.md
├── cmake/
├── proto/                       # versioned message schema or wire-format spec
│   ├── messages.md
│   └── compatibility.md
├── common/
│   ├── include/scanpulse/
│   └── src/
│       ├── protocol/
│       ├── framing/
│       ├── tls/
│       ├── identity/
│       ├── logging/
│       └── errors/
├── endpoint/
│   ├── include/scanpulse/endpoint/
│   ├── src/
│   │   ├── agent_main.cpp
│   │   ├── connection_manager.cpp
│   │   ├── session_pairing.cpp
│   │   ├── sane_scanner_catalog.cpp
│   │   ├── scanner_worker.cpp
│   │   ├── device_lock_manager.cpp
│   │   ├── scan_job_manager.cpp
│   │   └── page_chunk_sender.cpp
│   └── packaging/
├── guest/
│   ├── include/scanpulse/guest/
│   ├── src/
│   │   ├── service_main.cpp
│   │   ├── tls_listener.cpp
│   │   ├── session_authorizer.cpp
│   │   ├── ipc_server.cpp
│   │   ├── job_router.cpp
│   │   └── page_receiver.cpp
│   └── packaging/
├── app/
│   ├── src/
│   │   ├── main.cpp
│   │   ├── scanner_list_model.cpp
│   │   ├── scanner_options_dialog.cpp
│   │   ├── scan_controller.cpp
│   │   ├── scan_progress_widget.cpp
│   │   ├── preview_widget.cpp
│   │   └── export_controller.cpp
│   └── resources/
├── integrations/
│   ├── platform_adapter_api/
│   ├── accops_hyworks/          # after internal hook/API validation
│   ├── accops_hysecure/         # approved route integration only
│   └── mock_platform/
├── transports/
│   ├── direct_tcp/
│   └── approved_relay/          # future / separate milestone
├── virtual_sane/               # optional, later
├── config/
│   ├── endpoint.example.toml
│   └── guest.example.toml
├── systemd/
│   ├── scanpulse-agent.service
│   └── scanpulse-guest.service
├── tests/
│   ├── unit/
│   ├── protocol_fuzz/
│   ├── integration/
│   ├── e2e_scanner/
│   ├── accops_integration/
│   ├── network_faults/
│   ├── security/
│   └── fixtures/
│       └── fake_scan_page.bin
└── CMakeLists.txt
```

**Separation goal:** UI must never parse raw TLS bytes or operate physical SANE devices; the endpoint agent must not need a GUI; the platform adapter must not define the scanner wire protocol; transport selection must not change scanner-job behavior.

### 16.1 Suggested C++ class boundaries

```text
IPlatformSessionProvider
ITransport                    // connect, sendFrame, receiveFrame, close
ITlsIdentityVerifier
IScannerBackend              // list, options, start, cancel
IScanJobManager              // ownership, locks, lifecycle
IChunkSource / IChunkSink
IGuestSessionAuthorizer
ILocalIpcEndpoint
```

Write unit tests against interfaces with fake scanner and fake transport implementations, then run real device and network integration tests.

---

## 17. Deployment, services, configuration, and operations

### 17.1 Illustrative endpoint config (NOT final schema)

```toml
[session]
provider = "accops_hyworks"    # or "mock" in isolated POC
auto_connect_at_vdi_launch = true
require_signed_assignment = true

[transport]
mode = "direct_tcp"
guest_port = 7600
connect_timeout_ms = 5000
retry_initial_ms = 2000
retry_max_ms = 30000
heartbeat_interval_ms = 10000
heartbeat_deadline_ms = 30000

[tls]
ca_bundle = "/path/to/scanpulse-ca.pem"
client_certificate = "/path/to/endpoint-client.pem"
client_private_key = "/protected/path/endpoint-client.key"
verify_peer_name = true

[scan]
max_simultaneous_jobs_per_device = 1
scan_timeout_s = 120
max_page_bytes = 125829120
chunk_bytes = 65536
max_page_resends = 1
```

`scan_timeout_s`, `max_page_bytes`, heartbeat cadence and resend count above are example implementation proposals, **not** settled requirements from `TEST_PLAN.md`. The required example 64 KiB chunks and ~30 s stall behavior are discussed in the original tests. Runtime session IDs, guest IP addresses and tokens must come from a trusted dynamic session assignment, not be permanently embedded in this config.

### 17.2 Illustrative guest config (NOT final schema)

```toml
[server]
listen_address = "0.0.0.0"  # use a restricted assigned interface/firewall policy in production
listen_port = 7600
max_connections = 8

[session]
require_trusted_mapping = true
mode = "dedicated_vdi_user"

[ipc]
path = "%t/scanpulse/guest.sock" # placeholder: expand with user's XDG_RUNTIME_DIR
restrict_to_session_uid = true

[tls]
ca_bundle = "/path/to/scanpulse-ca.pem"
server_certificate = "/path/to/guest-server.pem"
server_private_key = "/protected/path/guest-server.key"
require_client_certificate = true

[transfer]
max_page_bytes = 125829120
chunk_bytes = 65536
chunk_stall_timeout_s = 30
```

Avoid binding `0.0.0.0` in production if a narrower VDI interface is appropriate, and in all cases restrict reachability with firewall policies. Do not rely on TCP address filtering in place of authentication.

### 17.3 Illustrative systemd user services

**Endpoint:**

```ini
[Unit]
Description=ScanPulse Endpoint Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=%h/.local/bin/scanpulse-agent --config %h/.config/scanpulse/endpoint.toml
Restart=on-failure
RestartSec=3s
NoNewPrivileges=true

[Install]
WantedBy=default.target
```

**Guest:**

```ini
[Unit]
Description=ScanPulse Guest Scanner Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=%h/.local/bin/scanpulse-guest --config %h/.config/scanpulse/guest.toml
Restart=on-failure
RestartSec=3s
NoNewPrivileges=true
UMask=0077

[Install]
WantedBy=default.target
```

These are examples, not verified service units. Validate systemd user-manager behavior under the **actual xrdp/HyWorks login mechanism**, especially whether a per-user listener starts early enough and stops on logout. In a dedicated guest, per-user service might be appropriate. Multi-user guests require a separate service and port-ownership design.

### 17.4 Minimal deployment checklist

- [ ] SANE drivers and scanner read/scan permissions verified on endpoint.
- [ ] Guest service installed for correct user context and lifecycle.
- [ ] Authorized pairing data available from platform; do not guess guest IP.
- [ ] PKI trust anchors and endpoint/guest identities provisioned securely.
- [ ] Configured TCP port reachable only on approved network route.
- [ ] Unix socket restricted to correct guest user.
- [ ] Host-to-guest TLS handshake and user authorization tested.
- [ ] Real scanner and `SCANPULSE_FAKE=1` tests both run.
- [ ] Logs and metrics available without image data or credentials.
- [ ] Logout, VM restart, endpoint sleep, network switch and app close tested.
- [ ] Deployment rollback and uninstall procedures documented.

### 17.5 Operations runbook ideas

- **Desktop works, scanner unavailable:** Test guest listener, port ACL, route, mTLS, and session mapping separately.
- **Scanner listed but scan fails:** Check SANE permissions, device presence and lock state.
- **Transfer stalls:** Check chunk progress, receiver backpressure, heartbeat and network shaping.
- **Wrong user/device visible:** Treat as security incident; disable affected pairing and collect sanitized trace IDs.
- **Repeated reconnects:** Check guest reassignment, token expiry, clock drift, certificate lifecycle, and service restart counts.

---

## 18. Implementation work plan, phases, milestones, and work ownership

### 18.1 Recommended sequence

```mermaid
flowchart LR
 P0["0. Confirm requirements + Accops hooks"] --> P1["1. SANE agent with local fake/real scan"]
 P1 --> P2["2. Guest service + direct mTLS + app"]
 P2 --> P3["3. HyWorks pairing + session enforcement"]
 P3 --> P4["4. HySecure-approved transport"]
 P4 --> P5["5. Hardening + 82 tests + compatibility matrix"]
 P5 --> P6["6. Optional Windows / virtual SANE extensions"]
```

### Phase 0 — Validate architecture and integration contracts

**Tasks:** Confirm guest host networking and TCP direction, actual platform session event hooks, authorization data provenance, service process ownership, image-size limits, multi-user constraints, and the four unresolved test-plan decisions. Build the test topology. Confirm direct route access with security team.

**Deliverables:** approved component diagram; signed-off session contract; network/firewall diagram; security threat model; test rig.

**Exit gate:** Host connects to assigned guest with verified mTLS and a trusted mapped session; unauthorized sessions are rejected.

### Phase 1 — Endpoint scanner subsystem

**Tasks:** Install SANE; list real and fake scanners; get supported options; scan at 150/300/600 dpi where supported; device lock; worker isolation; unplug/busy/hang behavior; no endpoint disk residues.

**Deliverables:** headless endpoint agent and scanner unit/integration tests.

**Exit gate:** 50 repeat scans are stable locally; worker cancellation/error reporting works.

### Phase 2 — Guest service, protocol, and Qt application

**Tasks:** Implement TLS server, framed protocol, HELLO negotiation, PING/PONG, requests and typed errors; protected local IPC; Qt scanner UI; file chunks; SHA-256; ACK/NACK; preview and export; progress/cancel.

**Deliverables:** first end-to-end Linux endpoint → Linux VDI scan using direct TCP.

**Exit gate:** A real page is acquired through the endpoint and previewed/exported in the VDI; corrupt/partial pages never appear.

### Phase 3 — HyWorks session integration

**Tasks:** Implement authorized session assignment provider; bind user/endpoint/VDI/session; initialize on session launch before app; expire/revoke on logout; handle desktop reassignment and reconnect; test two users/two agents.

**Deliverables:** Accops adapter and approved integration test harness.

**Exit gate:** Scanner resources and scanned pages cannot cross user/session boundaries; restart and reconnect preserve correct authorization.

### Phase 4 — HySecure-protected routes

**Tasks:** With internal network/security teams, verify actual permitted routes and supported transport extension points; use direct TCP only if permitted; otherwise implement approved outbound relay/tunnel; preserve end-to-end session binding and scanner protocol semantics.

**Deliverables:** tested gateway deployment mode, operational configuration, firewall and certificate guide.

**Exit gate:** End-to-end scan demonstrably works in an approved gateway-protected deployment, with security reviews complete. If no approved route exists, explicitly mark scenario unsupported rather than bypass controls.

### Phase 5 — Stability, packaging, security, and compatibility

**Tasks:** Run all supplied 82 tests; add platform integration tests; fuzz message parser; test memory/CPU and 8-hour sessions; simulate `tc` loss/delay; verify logout cleanup; package binaries/services; document supported versions and scanners.

**Deliverables:** test evidence, release candidate, deployment/runbook, compatibility matrix, threat-model review.

**Exit gate:** 82/82 source cases pass in the reference setup **or** each deviation is explicitly accepted as a revised test requirement; all release-blocking security and data-integrity cases pass, and supported deployment matrix is signed off.

### Phase 6 — Future expansion

Guest virtual SANE backend; Windows endpoint with TWAIN/WIA bridging; Windows guest scanning; additional VDI platform adapters; higher scale and sophisticated deployment automation. Treat each as a distinct compatibility deliverable.

### 18.2 Suggested roles for planning (names are not assignments)

| Workstream | Suggested accountable role | Immediate output |
|---|---|---|
| Session/control-plane integration | Accops platform integration engineer | verified API/event interface contract |
| Linux endpoint/SANE | Linux systems engineer | scanner worker, locks, fake mode |
| Guest backend and transport | C++ networking engineer | TLS + framing + authorized guest service |
| Application/UI | Qt application engineer | scanner UI, IPC, preview/export |
| Identity/security | Security/PKI engineer | authorization model, certificate provisioning, threat model |
| Gateway route | Accops HySecure/network engineering | confirmed route or approved relay architecture |
| QA | Test engineer | 82 test case evidence + regression automation |

### 18.3 Practical demonstration checkpoints

1. **D0:** Guest listener and endpoint connect through mTLS, with wrong-identity connection refused.
2. **D1:** List scanner and scan one fake page to the VDI.
3. **D2:** Scan one real physical page and export PDF/image inside VDI.
4. **D3:** HyWorks launches session and correct scanner auto-pairs before app opens.
5. **D4:** Two different users cannot see, request or receive each other's scans.
6. **D5:** Approved HySecure-protected scenario demonstrably works.
7. **D6:** Reference compatibility and regression test package approved.

---

## 19. Test strategy, test-to-feature mapping, and acceptance

### 19.1 Supplied test-plan baseline

The provided `TEST_PLAN.md` defines **82** cases: **28 positive and 54 negative**. It covers startup and reconnect, scan discovery/settings, normal scanning, unplugged and failing scanners, file integrity, network loss, slow networks, port availability, crashes, security, protocol corruption, resource limits and endpoint cleanup.

**Important:** These are specified cases; the current materials do not establish that any case has been executed or passed. The complete original plan appears in **Appendix A** below so this single Markdown file can serve as a self-contained blueprint.

### 19.2 Test matrix grouped by concern

| Test category | Relevant IDs | Implementation dependency |
|---|---|---|
| Path setup | `PATH-01..08` | lifecycle, discovery, retry, version, logout |
| Heartbeat/reconnect | `HB-01..06` | timers, state machine, restart |
| Scanner discovery/options | `SCN-01..04` | SANE adapter, live device model |
| Normal scanning/export | `SCAN-01..04` | worker, UI, PDF/image export |
| Device unplug/hang | `UNP-01..05` | cancellation/timeouts, locks |
| Scanner errors | `SCE-01..05` | busy guard, typed errors, re-enumeration |
| Page integrity | `FT-01..07` | chunk frame, SHA-256, ACK/NACK |
| Network interruption | `NET-01..06` | bounded retry, cancellation, resource cleanup |
| Slow network | `BW-01..05` | backpressure, progress, heartbeat responsiveness |
| Other connectivity | `CONN-01..06` | firewall, multiple agent policy, session detach |
| Crashes | `CRASH-01..04` | systemd restart, IPC/app lifecycle |
| Security | `SEC-01..10` | mTLS, identity binding, protocol limits, user context |
| Malformed data | `DATA-01..04` | parser/state validation and fuzz testing |
| Resources | `RES-01..04` | size/disk limits, long session, sleep |
| Cleanup | `CLN-01..04` | buffer lifecycle, no endpoint scan files/log data |

### 19.3 Test environments

- **Unit:** scanner/catalog mocks; parser state machine; session verifier; frame bounds; job idempotency.
- **Local VM:** endpoint Linux host + guest Linux VM, assigned guest private IP; SANE fake mode and real USB device; direct TCP.
- **HyWorks integration:** actual supported guest and launcher/session interface in controlled environment.
- **Gateway:** authorized HySecure deployment with confirmed routing and policy.
- **Failure injection:** constrained/lossy network (`tc`), scanner unplug/hang, process termination, data corruption, clock drift.
- **Security negative:** wrong user, wrong cert, expired cert, malformed frame, oversized payload, cross-user IPC, port scanning.

### 19.4 Go/no-go quality bar

- Every negative case yields a safe, clear failure without a process hang or data leak.
- A complete, verified page is the only page shown as successfully acquired.
- No unauthorized endpoint/user or expired session gets scanner access.
- The endpoint has no ScanPulse inbound listening port in this direct mode.
- Endpoint retains no residual page files after scans; logs do not contain page bytes.
- All supported scanner models and Accops deployment versions are tested and listed, not merely assumed compatible.

---

## 20. Risks, pending decisions, and production-readiness gate

### 20.1 Architecture risk register

| Risk | Impact | Mitigation / owner to assign |
|---|---|---|
| HySecure blocks direct endpoint-to-VDI TCP | Product fails outside direct network | Verify approved network path early; build relay only with authorization |
| HyWorks integration hook unknown | Cannot reliably obtain guest IP/session binding | Confirm actual internal API/events and lifecycle |
| Multi-user guest conflicts with one per-user listener | Cross-session data exposure or port conflict | Restrict MVP to one user per VDI, design multi-user broker separately |
| Scanner device permissions inconsistent across distros | Scanner discovery/acquisition fails | Test udev/logind groups/ACL behavior on supported OS matrix |
| SANE driver hangs | Agent becomes unresponsive | Isolate worker/subprocess and timeouts |
| Large scan + slow link causes excessive memory | OOM or process crash | Bounded queues, page limits, approved guest staging policy |
| TLS certificate is valid but wrong user | Cross-user scanner access | Enforce authorized session binding; `SEC-09` |
| VDI IP changes after reassignment | Stale endpoint and misrouting | Trust platform assignment, re-resolve + re-authenticate |
| Session closes while transfer active | Stale image/state | Cancel and release locks, clear partials |
| Reconnect duplicates a scan | Extra pages or wrong ownership | Idempotent job IDs and defined replay rules |

### 20.2 The four decisions explicitly requested by the uploaded test plan

1. **User identity in certificate / pairing:** Define immutable user claim and trusted comparison to authorized guest session. `SEC-09` requires rejection when different users are involved.
2. **Two Agents connected to one VDI:** Reject second connection, or atomically replace earlier connection? Select an explicit policy, then validate `CONN-02` with no page mixing.
3. **RDP window closed while session stays logged-in:** Keep path or close path? Define session detach policy, then test `CONN-06`.
4. **Two App windows:** Refuse second app instance or allow multiple clients with correct job routing? Define behavior, then test `CRASH-04`.

### 20.3 Additional decisions needed before coding

- The exact authorized HyWorks event/API shape and access permissions.
- Direct guest endpoint discovery and DNS/IP/port update contract.
- Protocol serialization, binary framing, minimum/maximum size, version evolution, and maximum job concurrency.
- Initial TLS library and certificate-identity scheme; certificate storage, rotation, revocation.
- Scanner worker API: `libsane` native or hardened `scanimage` subprocess, and timeout strategy.
- Page-size/memory budget, retransmission policy, and (if needed) VDI-only temp file rules.
- Guest service lifecycle under actual Accops desktop protocol; whether `systemd --user` reliably starts/stops.
- HySecure-approved connection strategy and whether a relay service will be operated by your team.
- Supported distros, scanner models, Accops versions, and deployment patterns.

### 20.4 Sign-off checklist

- [ ] Product scope and one-user-per-VDI policy signed off.
- [ ] Endpoint → guest direction and TCP 7600 policy signed off.
- [ ] Accops session contract and identity mapping verified in actual internal environment.
- [ ] PKI, certificate enrollment, trust, revocation and session authorization reviewed.
- [ ] Same-host/remote network flow and gateway route approved by network/security teams.
- [ ] Scanner job lock, cancellation, timeout and page retention policies implemented.
- [ ] Parser/transport limits, page integrity, local IPC access and error handling tested.
- [ ] 82 supplied tests have execution evidence and release-blocking issues resolved.
- [ ] Actual versioned compatibility matrix published.
- [ ] Monitoring, rollout, rollback and incident response guide reviewed.

### 20.5 Final recommended implementation baseline

**Linux Endpoint:** SANE → worker + locks → agent (TLS client)  
**Secure connection:** Direct TCP/IP + mutual TLS on configurable guest port (example `7600`), with session authorization  
**Linux VDI:** TLS listener → guest service + session authorization → restricted Unix socket → Qt ScanPulse app  
**Accops:** Authorized HyWorks session adapter for assignment/identity/lifecycle; HySecure deployment requires explicit approved route or separate relay.  
**MVP proof:** One physical scanner → one assigned Linux VDI → one authenticated user → one verified scanned page displayed/exported, with wrong-user access rejected.

---

## 21. Appendix A — Original supplied ScanPulse test plan (82 cases)

The following appendix reproduces the content of the supplied `TEST_PLAN.md` for reference. It is included so this document is self-contained. Where the original test plan expresses an unresolved choice or a proposed feature, that status remains unresolved until the project team approves it.

# ScanPulse – Test Plan

**Related document:** `../02_ARCHITECTURE.md` (architecture and flow).
**Scope:** Linux Base Machine (scanner) → Linux VDI (ScanPulse App), with the
Base Machine opening the path to the VDI on port 7600.

---

## 1. What we are testing

| Area | What it proves |
|---|---|
| Path setup | The path opens at VDI launch, even before the App is opened |
| Retry & heartbeat | The path recovers by itself after failures |
| Scanning | Scanner list, settings and scans work end to end |
| File transfer | Pages arrive complete and exact (chunks + SHA-256 + ACK) |
| Failures | Scanner problems, crashes, network drop and slow network are handled cleanly |
| Security | Only trusted machines of the right user connect; nothing runs as root |
| Data cleanup | No scanned page is left on the Base Machine |

**Test types:**

| Type | Meaning |
|---|---|
| **P** – Positive | Everything is normal; we check that it **works** |
| **N** – Negative | Something goes wrong on purpose; we check it is **handled safely** (no crash, no freeze, clear error) |

---

## 2. Test setup

| Item | Detail |
|---|---|
| Base Machine | Linux, ScanPulse Agent installed, USB scanner attached |
| VDI | Linux with xrdp, ScanPulse Service + App installed |
| Network | Base Machine can reach VDI on 3389 and 7600 |
| Certificates | Both sides have certificates from the same ScanPulse CA |
| Fake mode | `SCANPULSE_FAKE=1` on the Agent – returns a test page without a real scanner |

**Tools to simulate problems (on a test network only):**

| Problem | How to simulate |
|---|---|
| Network drop | Unplug the cable / disable Wi-Fi, or block port 7600 with the firewall |
| Slow / lossy network | Linux `tc` (traffic control): limit speed, add delay and packet loss |
| Scanner unplug / off | Pull the USB cable, or switch the scanner off, during a scan |
| Scanner hang | A test scanner/driver that stops responding, or pause the `scanimage` process |
| Program crash | `kill -9` the Agent, Service or App process |
| Corrupted / bad data | A test build or test tool that flips bytes, reorders chunks or sends garbage |

---

## 3. Test cases

### 3.1 Path setup (VDI launch)

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| PATH-01 | P | Path opens at VDI launch | Launch VDI, log in, do **not** open the App | Agent log shows "path open"; Service shows Agent connected |
| PATH-02 | N | Service not ready yet | Launch VDI, wait 30 s before logging in | Agent keeps retrying, then connects soon after login |
| PATH-03 | N | Retry gaps grow | Keep VDI unreachable for 2 minutes | Retry gaps grow (2 s, 4 s, 8 s … max ~30 s); low CPU on Base Machine |
| PATH-04 | N | Wrong / unreachable VDI IP | Agent given an IP with nothing on 7600 | Agent retries quietly, no crash, clear log message |
| PATH-05 | N | Version check | Agent and Service with different protocol versions | `HELLO` rejected with a clear message; no scanning allowed |
| PATH-06 | P | App opened late | Open App 10 minutes after VDI launch | Scanner list appears immediately (path already open) |
| PATH-07 | P | App closed and reopened | Close App, reopen it | Path stays open; scanner list appears again |
| PATH-08 | P | VDI logout | Log out of the VDI | Path closes; Agent stops calling |

### 3.2 Heartbeat & reconnect

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| HB-01 | P | Heartbeat while idle | Leave path idle for 30 minutes | PING / PONG continue; path stays open |
| HB-02 | N | Short network blip while idle | Drop network for 3–5 s | Path survives, or reconnects by itself |
| HB-03 | N | Long network drop while idle | Drop network for 2 minutes | Path marked dead; App shows "Scanner disconnected"; Agent retries |
| HB-04 | P | Network comes back | Restore network after HB-03 | Agent reconnects; App shows scanner again; scan works |
| HB-05 | N | VDI reboot | Reboot the VDI | Agent retries until VDI is up and user logs in, then reconnects |
| HB-06 | P | Base Machine reboot | Reboot the Base Machine, relaunch VDI | Agent starts again and path opens |

### 3.3 Scanner list & settings

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| SCN-01 | P | Scanner list | Open App | Connected scanner shown by name |
| SCN-02 | N | No scanner attached | Open App with no scanner | "No scanner found" message; no crash |
| SCN-03 | P | Scanner plugged in later | Plug scanner in, refresh list | Scanner appears |
| SCN-04 | P | Scanner settings | Select scanner, open settings | Real dpi / color / source options of that scanner shown |

### 3.4 Scanning

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| SCAN-01 | P | Normal scan | 300 dpi color, click Scan | Page appears in App; preview and export work |
| SCAN-02 | P | Different settings | 150 / 300 / 600 dpi, color / gray | Each scan matches the chosen settings |
| SCAN-03 | P | Many scans in a row | 50 scans one after another | All succeed; memory on both sides stays stable |
| SCAN-04 | P | Export | Save as PDF and as image | Files open correctly on the VDI |

### 3.5 Scanner unplugged

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| UNP-01 | N | Unplug **during** scan | Click Scan, pull USB mid-scan | Error shown; no partial page; path stays open |
| UNP-02 | P | Re-plug and scan again | After UNP-01, plug back, scan | Scan works; no reconnect needed |
| UNP-03 | N | Unplug **before** scan | Unplug, then click Scan | "Scanner not found" error; scanner gone from list after refresh |
| UNP-04 | P | Unplug **after scan, during transfer** | Pull USB while page is transferring | No effect – page already scanned, arrives normally |
| UNP-05 | N | Scanner hangs | Scanner stops responding mid-scan | After scan timeout, "Scan timed out" error; App does not freeze |

### 3.6 Scanner errors

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| SCE-01 | N | Scan clicked twice quickly | Double-click Scan | Second click ignored or "scan already in progress"; no crash |
| SCE-02 | N | Scanner busy | Another program on the Base Machine is using the scanner, then scan | Clear "scanner busy" error |
| SCE-03 | N | Feeder empty / paper jam | Scan from ADF with no paper, or cause a jam | Clear error ("no paper" / "paper jam") |
| SCE-04 | N | Scanner switched off | Switch scanner off (not unplug) mid-scan | Same as unplug: clear error, no freeze |
| SCE-05 | N | Scanner swapped | Replace scanner with a different model between list and scan | "Scanner not found" error; refreshed list shows the new scanner |

### 3.7 File transfer & integrity

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| FT-01 | P | Small page | ~1 MB page | Arrives; SHA-256 matches; `FILE_ACK` sent |
| FT-02 | P | Large page | 600 dpi color (~100 MB) | Arrives; progress bar smooth; SHA-256 matches |
| FT-03 | P | Size exactly N × 64 KB | Test file of exact multiple of chunk size | Last chunk handled correctly; nothing missing or extra |
| FT-04 | P | Smaller than one chunk | Very small test file | Sent as one chunk; arrives correctly |
| FT-05 | N | Corrupted chunk | Test build flips one byte | SHA-256 mismatch → `FILE_NACK` → Agent resends → page OK |
| FT-06 | N | Corruption repeats | Every attempt corrupted | After resend fails, App shows error; no bad page shown |
| FT-07 | N | Missing chunk | Test build skips one chunk | Detected; page rejected; no bad page shown |

### 3.8 Network problems during transfer

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| NET-01 | N | Short blip during transfer | Drop network 2–5 s mid-transfer | Transfer pauses, then completes; SHA-256 OK |
| NET-02 | N | Long drop during transfer | Drop network 2 minutes mid-transfer | Partial file discarded; error shown; App does not freeze |
| NET-03 | P | Reconnect after drop | Restore network after NET-02 | Agent reconnects; next scan works |
| NET-04 | N | Drop during scanning | Drop network while scanner is scanning | Same as NET-02; user scans again after reconnect |
| NET-05 | N | VDI reboot during transfer | Reboot VDI mid-transfer | Same as NET-02; Agent retries until VDI is back |
| NET-06 | N | Transfer stalls | Chunks stop, connection not closed | After ~30 s with no chunk, transfer aborted with error |

### 3.9 Slow network (bandwidth drop)

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| BW-01 | N | 100 Mbps → 100 kbps mid-transfer | Limit speed with `tc` during transfer | Transfer slows but completes; SHA-256 OK |
| BW-02 | N | No false disconnect | Same as BW-01, watch heartbeat | Path is **not** marked dead during the slow transfer |
| BW-03 | P | Speed restored | Remove the limit mid-transfer | Transfer speeds up automatically |
| BW-04 | N | Cancel slow transfer | Click Cancel during BW-01 | Transfer stops cleanly; path stays open; next scan works |
| BW-05 | P | RDP during slow transfer | Use the VDI desktop during BW-01 | Desktop slower but usable |

### 3.10 Connection & network (other cases)

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| CONN-01 | N | Port 7600 blocked, RDP works | Block 7600 in the firewall, launch VDI | Desktop works; App shows "scanner path not available"; no hang |
| CONN-02 | N | Two Agents on one VDI | Launch the same VDI from two Base Machines | Agreed rule applied (newest replaces old, or second rejected); pages never mixed |
| CONN-03 | N | Port 7600 already in use on VDI | Another program holds 7600, start Service | Service fails with a clear log message |
| CONN-04 | N | High delay / packet loss | `tc`: 300 ms delay, 5 % loss, then scan | Slower, but scan completes correctly |
| CONN-05 | N | Base Machine changes network | Switch Wi-Fi → LAN mid-session | Path drops, Agent reconnects, next scan works |
| CONN-06 | N | RDP window closed, session kept | Close the RDP window without logging out, then reconnect | Agreed behaviour: path closes, and reopens when the user reconnects |

### 3.11 Program crashes

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| CRASH-01 | N | Service killed during transfer | `kill -9` the Service mid-transfer | Agent detects and retries; Service restarts automatically; next scan works |
| CRASH-02 | N | Agent killed during scan | `kill -9` the Agent mid-scan | App shows "Scanner disconnected"; Agent restarts and reconnects |
| CRASH-03 | N | App closed during transfer | Close / kill the App mid-transfer | Transfer stops; Agent frees memory; path stays open |
| CRASH-04 | N | Two App windows | Open the App twice on the VDI | Second one refused, or both work safely; no mixed-up pages |

### 3.12 Security

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| SEC-01 | N | Connect without certificate | Connect to VDI:7600 with a plain TCP/TLS client | Rejected; nothing processed |
| SEC-02 | N | Certificate from another CA | Use a cert not signed by the ScanPulse CA | Rejected |
| SEC-03 | N | Expired certificate | Use an expired cert | Rejected with a clear log message |
| SEC-04 | N | Old TLS version | Try TLS 1.0 / 1.1 | Rejected (TLS 1.2+ only) |
| SEC-05 | N | Oversized message | Send a header claiming a huge size | Connection dropped; no memory blow-up |
| SEC-06 | P | Base Machine has no open port | Port-scan the Base Machine | No ScanPulse port listening |
| SEC-07 | P | Runs as user, not root | Check processes on both sides | Agent, Service and App all run as the logged-in user |
| SEC-08 | N | Local socket protected | Another user on the VDI tries to open the Service's local socket | Access denied |
| SEC-09 | N | **Another user's Agent** | An Agent with a valid ScanPulse cert of **user B** connects to **user A's** VDI | **Rejected** – the cert's user must match the VDI's logged-in user |
| SEC-10 | N | Wrong clock on Base Machine | Set Base Machine clock far off (cert "not yet valid") | Connection refused; clear error in the log, no silent failure |

### 3.13 Bad or unexpected data

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| DATA-01 | N | Garbage bytes after TLS | Test tool sends random bytes over a valid TLS connection | Connection dropped; no crash |
| DATA-02 | N | Unknown message type | Send a message type that does not exist | Ignored or connection dropped; no crash |
| DATA-03 | N | Chunks out of order / duplicated | Test build reorders or repeats chunks | File rejected; no bad page shown |
| DATA-04 | N | `FILE_END` without `FILE_BEGIN` | Test build skips `FILE_BEGIN` | Rejected; no crash |

### 3.14 Resources & long running

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| RES-01 | N | VDI disk full | Fill the VDI disk, then export | Clear "not enough space" error |
| RES-02 | N | Very large scan | 1200 dpi color, or larger than the size limit | Clear error or safe limit; no memory crash |
| RES-03 | N | Base Machine sleep / resume | Close laptop lid, reopen | Path reconnects after resume; scan works |
| RES-04 | N | Long session | 8+ hours with periodic scans | No memory growth; heartbeat stable; scans still work |

### 3.15 Data cleanup (Base Machine)

| ID | Type | Test | Steps | Expected result |
|---|---|---|---|---|
| CLN-01 | P | No scan files left | After scans, search home and `/tmp` on Base Machine | No scanned page files found |
| CLN-02 | P | Logs have no image data | Inspect Agent logs | Only "scan OK, X bytes"-style lines |
| CLN-03 | P | Memory freed | 50 scans, watch Agent memory | Memory does not keep growing |
| CLN-04 | N | Path drops before ACK | Drop network right before `FILE_ACK` | Page discarded on Base Machine; nothing on disk |

---

## 4. Test count

| Type | Count |
|---|---|
| Positive (P) | 28 |
| Negative (N) | 54 |
| **Total** | **82** |

---

## 5. Features these tests depend on

Some tests need behaviour that must be built as part of the new design:

| Feature | Needed by |
|---|---|
| Retry with growing gaps (2 s → max ~30 s) | PATH-02/03, HB-03/04/05, CONN-05 |
| Heartbeat (PING / PONG, dead after ~30 s without PONG) | HB-01…05, BW-02, RES-04 |
| **Scan timeout** (stop a hung `scanimage`) – *not in current code* | UNP-05, SCE-04 |
| **Transfer timeout** (no chunk for ~30 s) | NET-06 |
| **Send chunk by chunk** (next chunk only after previous has left) | BW-02 |
| Chunked transfer + SHA-256 + `FILE_ACK` / `FILE_NACK` | FT-01…07, NET-01/02, DATA-03/04 |
| Cancel button | BW-04 |
| One scan at a time (busy guard) | SCE-01 |
| systemd auto-restart of Agent and Service | CRASH-01/02 |
| Page kept in memory only until `FILE_ACK` | CLN-01…04, CRASH-03 |

## 6. Design decisions needed before testing

| # | Decision | Affects |
|---|---|---|
| 1 | **User identity check:** the certificate must carry the user's identity, and the Service must check it matches the VDI's logged-in user | SEC-09 |
| 2 | **Two Agents on one VDI:** newest replaces the old one, or the second is rejected | CONN-02 |
| 3 | **RDP window closed but session kept:** close the path, or keep it until logout | CONN-06 |
| 4 | **Two App windows:** allow or refuse the second one | CRASH-04 |

---

## 7. Pass criteria

- All test cases pass on the reference setup (Linux Base Machine + Linux VDI).
- No crash, freeze or hang in any negative test.
- No bad or partial page is ever shown to the user.
- No scanned data left on the Base Machine after a scan.
- No connection accepted from an untrusted machine or another user's Agent.
