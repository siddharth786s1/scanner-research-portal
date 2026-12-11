# Windows VDI Scanner Redirection — Competitor and Architecture Research

**Research date:** 10 December 2026  
**Primary target:** Physical scanner connected to a Windows host, used by an application inside a Windows VDI/VM on the same physical machine, **without requiring RDP/Citrix virtual channels or USB passthrough**.  
**Status:** Market/architecture research. Proposed product behavior below is a design, not a tested implementation.

## Executive summary

There are three distinct scanner-redirection approaches:

1. **Remote-session virtual channels:** scanner commands/image data travel within a desktop remoting transport such as RDP or ICA. Examples: TSScan, FabulaTech Scanner for Remote Desktop, and Tricerat's conventional scanning client.
2. **Independent scanner-level network protocols:** scanning services communicate over HTTP/eSCL or a scanner-specific network protocol, not an RDP virtual channel. Example: NAPS2 Scanner Sharing; Linux-side examples include AirSane and SANE/SANED.
3. **USB-over-network:** the remote system is given access to the USB device, not a scanner-specific virtual interface. Examples: VirtualHere, USB Network Gate and FlexiHub. These are included for category completeness, not as the preferred implementation.

**Tricerat is important because it spans the first two categories:** its documentation explicitly describes conventional virtual-channel scanning **and** a ScrewDrivers TCP/IP client that supports Endpoint and Scanning without virtual channels. Its Gateway listens on TCP 4600 using TLS 1.2 according to its published port reference. The exact isolation/security semantics of scanner operations in that mode require evaluation.

**Design recommendation:** Use a Windows Host Scanner Service + scanner-access helper, mTLS-authenticated gRPC over TCP/IP, a Windows Guest Service + per-user helper, and a virtual TWAIN data source in the VM. Add WIA-compatible guest integration in a later phase. No claim is made that existing products use our specific gRPC design.

## 1. Product classification by transport

| Product / technology | Category | Virtual channel? | Documented transport / integration | Windows relevance | Research confidence |
|---|---|---|---|---|---|
| **Tricerat ScrewDrivers — standard scanning mode** | Remote-session integration | **Yes** | Traditional remoting virtual channel; scanning client exposes channel settings | High | Confirmed in vendor docs |
| **Tricerat ScrewDrivers — TCP/IP client / Gateway** | Independent enterprise connection | **No, in TCP client mode** | ScrewDrivers Gateway, TCP 4600, TLS 1.2; TCP client supports Endpoint and Scanning without virtual-channel plugin | High | Documented; exact scanning feature parity / isolation to test |
| **FabulaTech Scanner for Remote Desktop** | Remote-session integration | **Yes, in documented RDP/ICA/Blast/PCoIP/DCV modes** | Session transport plugins; virtual TWAIN/WIA scanners on remote side | High | Confirmed vendor functionality; internal protocol unpublished |
| **TSScan** | Remote-session integration | **Yes** | Microsoft RDP virtual channels, virtual TWAIN scanner | High | Explicit vendor statement |
| **Citrix Virtual Apps and Desktops scanner redirection** | VDI platform | **Session-integrated** | Citrix HDX/ICA redirection | High for Citrix environments | Verify for specific Workspace/VDI editions |
| **Omnissa Horizon scanning** | VDI platform | **Session-integrated** | Horizon scanner redirection using supported remoting protocols | High for Horizon deployments | Verify by client/server release and feature |
| **NAPS2 Scanner Sharing** | Scanner-level network service | **No** | eSCL over HTTP/HTTPS; background scanner sharing option | High as protocol reference; not complete VDI middleware | Confirmed vendor docs |
| **AirSane** | Scanner-level network service | **No** | SANE-to-eSCL over HTTP (primarily Linux host) | Indirect for Windows | Architecture reference, not Windows-native server |
| **SANE/SANED** | Scanner-level network service | **No** | SANE network protocol over TCP/IP (primarily Linux) | Limited natively on Windows | Architecture reference |
| **scanservjs** | Web scanning service | **No** | Browser / HTTP service over SANE | Indirect | Browser workflow, not virtual TWAIN/WIA |
| **VirtualHere / USB Network Gate / FlexiHub** | USB-over-network | **No RDP channel required** | USB device forwarding over network | Potentially usable, but different layer | Not scanner-specific |
| **Our proposed product** | Scanner-level service | **No** | gRPC + HTTP/2 + TCP/IP + mTLS, Windows scanner adapters | Target | Not yet implemented |

**Terminology:** A virtual scanner (TWAIN/WIA interface in the guest) is *not* the same thing as an RDP virtual channel. A product may have a virtual scanner while communicating over ordinary TCP/IP.

## 2. Focused comparison: Tricerat against alternatives

| Comparison criterion | Tricerat ScrewDrivers | FabulaTech Scanner for Remote Desktop | TSScan | NAPS2 Scanner Sharing | Our design |
|---|---|---|---|---|---|
| Main purpose | Enterprise printer/scanner redirection | Dedicated remote scanner redirection | RDP scanner redirection | Network scanner sharing | VM-native scanner redirection |
| Standard transport | Remoting virtual channel | RDP/ICA/Blast/PCoIP/DCV session transport | Microsoft RDP virtual channel | eSCL HTTP/HTTPS | gRPC over TCP/IP |
| Additional independent transport | **TCP/IP client + Gateway documented** | No equivalent independent scanner pathway verified | No equivalent independent pathway verified | Yes, native independent protocol | Primary design |
| Scanner API/integration | Vendor scanning client; TWAIN/WIA-related scanner support | Virtual TWAIN and Virtual WIA | TWAIN-oriented virtual scanner and dynamic redirection | Local WIA/TWAIN acquisition; eSCL sharing | Host WIA/TWAIN, guest virtual TWAIN initially |
| Session locking | **Documented option: lock scanner during entire session** | Product-managed, implementation details to verify | Product-managed, implementation details to verify | Not enterprise VDI isolation by default | Explicit lock lease + owner binding |
| Security | Remoting channel security; Gateway TLS | Remoting transport security | RDP security | HTTP or HTTPS according to configuration | mTLS, authenticated VM/user identity, authorization |
| Multi-user handling | Session-oriented; exact TCP-mode semantics to test | Remote-session product | Remote-session product | Needs extra authorization and session controls | Designed explicitly |
| Fit for no-virtual-channel requirement | **Candidate in TCP client mode; test scanning** | Weak for conventional documented integration | Poor | Good protocol reference, partial solution | Intended target |

### Tricerat evidence and open questions

**Published facts:**

- Its Scanning Client settings discuss virtual channel errors and scanner lock modes.
- Its configuration index describes configuring the **ScrewDrivers TCP/IP Client for Windows to support Endpoint and Scanning without using virtual channels**.
- The installer documentation states the `TCPClient` extends the virtual-channel Endpoint or Scanning Client for connections to the Gateway when a virtual-channel plugin cannot be used.
- The port reference lists **ScrewDrivers Gateway: TCP 4600, TLS 1.2**.
- The v7 requirements reference printer/scanner redirection over TCP/IP.

**Still requires verification in a Windows-to-Windows proof of concept:** scanner compatibility in TCP mode; how a scanner is assigned to a Windows user/session; authentication and authorization flow; scanner lock lifetime; whether multiple sessions share the same physical scanner safely; reconnect behavior; exact compatibility across editions and licenses. These are not proven merely by the existence of TCP mode.

## 3. Data flows and architecture

### A. Virtual-channel competitor workflow

```mermaid
flowchart TD
    A[Physical Scanner on Endpoint] --> B[Local Scanner Driver / Client]
    B --> C[RDP / ICA / Supported Remoting Virtual Channel]
    C --> D[Remote Session Scanner Component]
    D --> E[Virtual TWAIN / WIA Interface]
    E --> F[Windows VDI Scanning Application]
```

**Typical advantage:** reuse the authenticated remote desktop session and its connection.  
**Typical limitation:** scanning feature is coupled to supported remote-session protocols and clients. Exact behavior differs per product.

### B. Independent network scanning workflow

```mermaid
flowchart TD
    A[Physical Scanner] --> B[Local Scanner Driver]
    B --> C[Scanner Sharing Service: eSCL]
    C <-->|HTTP / HTTPS over TCP/IP| D[eSCL Client]
    D --> E[Scanning Application]
```

NAPS2 is a useful reference for the eSCL network-scanning model and a background-sharing option. This alone does **not** deliver a virtual TWAIN interface to every VDI application or enforce a custom Windows user-to-VM isolation model.

### C. Proposed Windows host-to-Windows VDI architecture

```mermaid
flowchart TB
    subgraph HOST[Windows Physical Host]
        SC[Physical USB or Network Scanner]
        DR[Manufacturer Driver / WIA or TWAIN]
        UH[Host Per-User Scanner Helper]
        HS[Windows Host Scanner Service]
        SM[Authorization + Session Manager]
        LM[Device Lease / Lock Manager]
        SC --> DR --> UH --> HS
        HS --- SM
        HS --- LM
    end
    subgraph GUEST[Windows VDI / Guest]
        GS[Windows Guest Scanner Service]
        GU[Guest Per-User Helper]
        TW[Virtual TWAIN Data Source]
        APP[Scanning Application]
        GS <--> GU
        GU <--> TW
        TW <--> APP
    end
    HS <-->|mTLS gRPC / HTTP2 / TCPIP| GS
```

A host helper is needed especially when third-party TWAIN drivers require interactive UI. Windows services run in Session 0; they are not interchangeable with a user's interactive desktop process. Do not assume every scanner or TWAIN driver is safe to operate from a SYSTEM service.

## 4. Windows component responsibilities

| Component | Runs where | Responsibility | Suggested technology |
|---|---|---|---|
| Host Scanner Service | Windows host | device inventory, authenticated transport, policy, locks, scan job scheduling | C++ or .NET Windows Service |
| Host Scanner Helper | Host interactive session / controlled user context | WIA/TWAIN driver interaction, native scanner dialogs where necessary | COM/WIA, TWAIN integration |
| Guest Scanner Service | Windows VDI | host connection, request forwarding, streaming, reconnection | gRPC client, Windows Service |
| Guest Per-User Helper | Each authorized VDI user session | maps authenticated local application to actual Windows logon identity | Named pipe/IPC with ACLs and token verification |
| Virtual TWAIN Data Source | Windows VDI user environment | surfaces scanner to TWAIN-compatible apps | TWAIN Data Source implementation |
| Optional WIA integration | Windows VDI | support applications that require WIA | Separate WIA driver/integration work; not automatic |

## 5. Session isolation and scanner locking design

**Security goal:** User A in VDI A must not control User B's scan or receive User B's image data. Authentication of the VM alone is insufficient if multiple Windows users share one guest.

1. **Authenticate VM:** accept mTLS identities from enrolled guest machines; map certificate identity to a registered VM.
2. **Authenticate user:** the guest helper identifies the calling Windows logon using a trusted OS token, not a user-supplied string. Associate the user SID and logon session with the request.
3. **Authorize device:** the host checks whether that VM/user/session is permitted to access the scanner.
4. **Create scan session:** generate an unpredictable session/job identifier bound server-side to the authorized identity, device and connection.
5. **Lock device:** grant one exclusive scan lease per physical scanner (or a bounded authorized queue); reject other users while it is busy.
6. **Execute scan:** validate options; hand off to the scanner helper only through controlled IPC and permissions.
7. **Route output:** stream image chunks solely to the authenticated owner; avoid cross-user temporary file reuse.
8. **Cleanup and recovery:** release locks on completion, timeout, error, disconnect or process failure; audit operations without unnecessarily storing document content.

**Isolation mechanisms:** mTLS (machine identity), Windows user tokens/SIDs (human identity), ACL-secured named pipes (local IPC), server-side session mapping (authorization), device leases (resource arbitration), per-user temporary storage (data isolation), and restricted process permissions (defense in depth).

A generated session ID alone is **not** isolation. `gRPC` does **not** automatically supply user isolation, device locking, or Windows scanner virtualization.

## 6. Startup and scanning workflow

```mermaid
sequenceDiagram
    participant App as Windows VDI App
    participant TW as Virtual TWAIN
    participant GA as Guest Agent
    participant HA as Host Agent
    participant DR as Host WIA/TWAIN Helper
    participant SC as Physical Scanner
    GA->>HA: Establish outbound mTLS gRPC connection
    HA-->>GA: Authenticate VM; register connection
    App->>TW: List scanners / Start scan
    TW->>GA: Request via authorized user helper
    GA->>HA: StartScan with verified session context
    HA->>HA: Check authorization + acquire device lock
    HA->>DR: Start scanning with validated options
    DR->>SC: Scanner driver command
    SC-->>DR: Scanned image
    DR-->>HA: Image data
    HA-->>GA: Stream image chunks to session owner
    GA-->>TW: Return image
    TW-->>App: Scan result
    HA->>HA: Release lock; close scan job
```

**Reconnection:** maintain VM registration independently of individual scan jobs; use heartbeats, deadlines and exponential backoff. Handle in-progress scan interruption explicitly—do not automatically replay a scan if doing so could duplicate or expose a document.

## 7. Implementation phases and acceptance tests

| Phase | Deliverable | Acceptance criteria |
|---|---|---|
| 1 | Host WIA scan proof of concept | scan a physical test device from Windows and write image locally |
| 2 | Host/guest gRPC communication | Windows VM registers via mTLS and retrieves scanner inventory |
| 3 | Remote scan without guest virtualization | initiate scan over gRPC and securely return a file to the VM |
| 4 | Virtual TWAIN data source | a selected TWAIN-compatible Windows application can scan inside the VM |
| 5 | Device/session isolation | two VM/users cannot cross-read images or control each other's active scan |
| 6 | Hardening | reconnect, crash recovery, policy, audit logs, least privilege |
| 7 | Optional broader compatibility | WIA guest integration, multiple models, additional hypervisors |

**Critical test matrix:** one VM/one scanner; two VMs/one scanner; two logged-in users/one guest; scanner unplugged mid-scan; host service restart; guest disconnect during transfer; scan driver UI prompts; TWAIN 32-bit/64-bit application compatibility; large multi-page ADF scan; unsupported device; unauthorized certificate or user; TLS failure.

## 8. Recommended competitor evaluation plan

| Priority | Product | What to inspect |
|---|---|---|
| 1 | **Tricerat ScrewDrivers** | compare virtual-channel mode against TCP client mode; scanner lock policy, user mapping and Gateway behavior |
| 2 | **FabulaTech** | virtual TWAIN/WIA integration, device discovery, session ownership and supported remoting transports |
| 3 | **NAPS2** | eSCL scanner request flow, HTTP/HTTPS sharing, background scanner service behavior |
| 4 | **TSScan** | RDP virtual-channel behavior, TWAIN compatibility and compression claims |
| 5 | **Citrix / Omnissa** | platform-level device policies, multi-user VDI workflows and operational constraints |

**Potential product differentiator, not yet a proven market exclusivity claim:** a dedicated Windows scanner service with independently authenticated gRPC connection, cross-hypervisor guest integration, and explicit per-user access control, without relying on RDP/ICA/Blast channels or USB passthrough.

## 9. Verified references

Vendor/official documentation consulted on 10 December 2026:

1. Tricerat — Scanning Settings (virtual channel and scanner locking): https://docs.tricerat.com/reference/user-guide/scanning-client-scanning-settings-tab
2. Tricerat — Configuration guide index (TCP/IP client supports Endpoint and Scanning without virtual channels): https://docs.tricerat.com/how-to-guides/configuration
3. Tricerat — TCPClient installer description: https://docs.tricerat.com/how-to-guides/installation/silent-install-switches-v731-or-newer
4. Tricerat — Ports and Firewall Rules (Gateway TCP 4600 / TLS): https://docs.tricerat.com/reference/ports-and-firewall
5. Tricerat — v7 Installation Requirements (TCP/IP printer/scanner reference): https://docs.tricerat.com/reference/installation-guide/pro-enterprise/requirements
6. FabulaTech — Remote scanner architecture and TWAIN/WIA: https://www.fabulatech.com/scanner-for-remote-desktop-server-help/overview.html
7. FabulaTech — Virtual scanners: https://www.fabulatech.com/scanner-for-remote-desktop-workstation-help/quick-start.html
8. Terminalworks — TSScan virtual-channel statement: https://www.terminalworks.com/support/tsscan
9. Terminalworks — Remote Desktop Scanning: https://www.terminalworks.com/remote-desktop-scanning
10. NAPS2 — Scanner Sharing: https://www.naps2.com/doc/scanner-sharing/
11. NAPS2 — Windows scanning APIs: https://www.naps2.com/windows-scanning
12. Microsoft — Windows Image Acquisition: https://learn.microsoft.com/en-us/windows/desktop/wia/-wia-startpage
13. Microsoft — WIA Architecture Overview: https://learn.microsoft.com/en-us/windows-hardware/drivers/image/wia-architecture-overview
14. Microsoft — Windows services / Session 0 context: https://learn.microsoft.com/en-us/windows-hardware/drivers/image/namespaces-for-wia-drivers

### Interpretation notes
- Product descriptions are based on published documentation, not packet captures or source audits.
- Not documenting gRPC does not prove a vendor never uses it internally.
- Support may depend on product edition, license, OS build, hypervisor, client version and scanner driver.
- Tricerat's documented TCP client for scanning is a material competitive consideration: **do not label Tricerat as exclusively virtual-channel-based**.
