# Linux-to-Linux VDI Scanner Sharing: Product Technology Comparison

**Project context:** One physical Linux computer hosts a Linux VDI/VM. The physical scanner is connected to the Linux base operating system, while a scanning application runs inside the VM. The objective is scanner access without USB device forwarding or RDP/Citrix virtual channels.

**Document scope:** Technologies used by SANE/SANED, NAPS2 Scanner Sharing, AirSane, scanservjs, and sane-airscan; compared with our proposed SANE + gRPC architecture.

> **Terminology:** USB may still be the connection between the physical scanner and Linux host. “Without USB redirection” means the USB device itself is *not* forwarded into the guest. Scanner operations and/or scanned image data are shared over a network protocol instead.

## 1. Technology comparison

| Product / component | Scanner integration | Communication protocol | Transport | Port / configuration |
|---|---|---|---|---|
| **SANE / SANED** | SANE scanner backends | SANE network RPC protocol | TCP/IP | **6566/TCP** is the standard SANE network service port |
| **NAPS2 Scanner Sharing** | NAPS2 scanner integrations (including SANE on Linux) | **eSCL / AirScan** | HTTP/HTTPS over TCP | NAPS2 documentation describes configurable sharing ports; **9801–9850 HTTP**, **9901–9950 HTTPS** are documented ranges, not universal ports for every deployment |
| **AirSane** | SANE | **eSCL / AirScan** | HTTP over TCP/IP | Often configured on **8090**; verify the active configuration |
| **scanservjs** | SANE, usually via `scanimage` | Browser-oriented **HTTP interface/API** | HTTP over TCP/IP | Often deployed on **8080**, but configurable |
| **sane-airscan** | Client-side SANE backend | **eSCL** and **WSD** | HTTP/HTTPS over TCP/IP | Depends on the scanner or eSCL/WSD service discovered; no single fixed port |

**Important distinctions:**
- **SANED does not use gRPC.** It speaks SANE's own network protocol.
- **eSCL is a scanner protocol carried over HTTP(S).** It is not USB passthrough.
- **AirSane** provides a scanner service; **sane-airscan** is a client-side SANE backend that connects to compatible services.
- **scanservjs** primarily offers a web scanning interface. It is not itself a transparent virtual scanner for all Linux applications.
- Listed nonstandard ports are configuration examples or documented ranges. Verify actual listening ports and firewall rules in the target installation.

## 2. Product-by-product architecture

### A. SANE / SANED

```text
LINUX HOST
  Physical Scanner
         |
         v
  Local SANE Backend
         |
         v
     SANED Service
         |
      TCP 6566
         |
         v
LINUX VDI / VM
   SANE net Backend
         |
         v
  Scanning Application
```

**How it works:** The Linux host runs `saned` to expose its SANE-compatible scanner. Inside the VM, the SANE `net` backend connects to the host over TCP and presents the remote scanner to SANE-compatible applications.

**Advantages:** Native Linux integration, existing scanner command handling, no custom scanner network protocol required for an initial proof of concept.

**Limitations:** Built-in multi-VDI user authorization, modern per-VM certificate authentication, persistent agent-session policy, and production-grade isolation may require additional controls. Do not expose an unprotected SANED service to untrusted networks.

### B. NAPS2 Scanner Sharing

```text
LINUX HOST
  Physical Scanner
         |
         v
       NAPS2
         |
   eSCL Sharing Server
         |
      HTTP/HTTPS
         |
         v
LINUX VDI / VM
 eSCL-compatible client
         |
         v
  Scanning Application
```

**How it works:** NAPS2 can share a scanner as an eSCL network scanning service. A compatible scanner client in the VM connects to that service.

**Advantages:** Scanner-level network sharing, no remote desktop virtual-channel dependency, usable reference for a background scanner-sharing service.

**Limitations:** It is not a full multi-tenant VDI isolation framework. Client integration and authentication/security options need to be validated for the intended deployment.

### C. AirSane

```text
LINUX HOST
  Physical Scanner
         |
         v
       SANE
         |
         v
  AirSane eSCL Server
         |
       HTTP/TCP
         |
         v
LINUX VDI / VM
     sane-airscan
         |
         v
  Scanning Application
```

**How it works:** AirSane exposes a scanner supported by the host's SANE installation as an eSCL/AirScan network device. The VDI uses a compatible client, for example `sane-airscan`.

**Advantages:** Strong example of separating scanner hardware access from a standard network scanner protocol.

**Limitations:** Advanced security, identity-based sharing, per-user scan routing, and session isolation are separate design concerns.

### D. scanservjs

```text
LINUX HOST
  Physical Scanner
         |
         v
 SANE / scanimage
         |
         v
     scanservjs
         |
   HTTP Web Interface
         |
         v
LINUX VDI / VM
      Web Browser
```

**How it works:** scanservjs runs a scanner service with a web-based interface and uses SANE tooling to perform scans. A user opens the interface from a browser.

**Advantages:** Useful for understanding a service-based scanner workflow and exposing scanner controls remotely.

**Limitations:** A browser interface is not the same as providing a transparent SANE virtual scanner to arbitrary Linux applications.

### E. sane-airscan

```text
 Network Scanner or eSCL/WSD Server
                |
          HTTP / HTTPS
                |
                v
        sane-airscan backend
                |
                v
       SANE Scanning Application
```

**How it works:** `sane-airscan` is a Linux SANE backend that communicates with eSCL and WSD scanner services. It can be the client-side counterpart to a host eSCL server.

**Note:** It is a **client component**, not a scanner-sharing server by itself.

## 3. Comparison with our Rank 1 approach

Our target product adds persistent and authenticated VM-to-host application communication, multi-user controls, and custom Linux VDI integration.

```text
            ONE PHYSICAL COMPUTER

LINUX BASE HOST
  Physical USB Scanner
           |
           v
          SANE
           |
           v
   Host Scanner Service
   - Scanner discovery
   - VM/user authorization
   - Session manager
   - Exclusive scanner locking
           ^
           |
      gRPC / HTTP/2
      TCP/IP + mTLS
           |
           v
LINUX VDI / VM
   Guest Scanner Service
   - Startup connection
   - Reconnection
   - Scan request forwarding
           |
           v
   Custom SANE Backend
           |
           v
   Scanning Application
```

### Responsibilities by layer

| Technology | Role in our product |
|---|---|
| **SANE** | Operates the scanner on the Linux host; the custom SANE backend presents a remote scanner to the Linux guest application |
| **Protocol Buffers** | Defines structured scanner commands and image message metadata |
| **gRPC** | Provides scanner commands, control events, and image streaming |
| **HTTP/2** | Carries multiplexed RPC streams |
| **TCP/IP** | Provides connectivity through the virtual network between host and VM |
| **mTLS** | Encrypts traffic and authenticates each VM agent and host service |
| **Session manager** | Associates each scan with a verified VM/user and scan ID |
| **Scanner lock manager** | Prevents conflicting operations on the same physical scanner |

### Feature comparison

| Feature | SANED | NAPS2 / eSCL | AirSane / eSCL | Our proposed gRPC design |
|---|---|---|---|---|
| Scanner-level sharing without USB passthrough | Yes | Yes | Yes | Yes |
| Linux host to Linux guest over virtual IP networking | Yes | Possible with compatible guest client | Yes | Planned |
| Transparent SANE integration in guest | Yes, through `net` | With compatible SANE eSCL backend | With `sane-airscan` | Planned custom SANE backend |
| gRPC for device communication | No | No | No | Yes |
| Persistent authenticated VM agent at startup | Not part of the basic SANED design | Not defining architecture | Not defining architecture | Planned |
| Per-VM mTLS identity | Not built into standard SANED | Deployment-dependent | Deployment-dependent | Planned |
| Multi-user scanner locking and scan-data isolation | Requires design/deployment controls | Requires design/deployment controls | Requires design/deployment controls | Planned in host service |

## 4. Startup and scan flow for our proposed architecture

**At startup:**

1. The base Linux host boots and starts its scanner service through `systemd`.
2. SANE detects the physical scanner and reads device capabilities.
3. The Linux VDI boots and starts its guest service through `systemd`.
4. The guest service initiates an **outbound TCP connection** to the host's configurable gRPC endpoint (example: port `50051`).
5. The two agents authenticate using mTLS and establish a long-lived logical gRPC communication session.
6. The host shares the list of scanners authorized for that VM. Health checks and reconnection logic keep availability synchronized.

**When a user requests a scan:**

1. The guest scanning application calls the custom SANE backend.
2. The backend forwards the request to the local guest agent.
3. The guest agent sends `StartScan` over the established authenticated communication path.
4. The host verifies the user/session authorization and obtains an exclusive device lock.
5. The host operates the scanner using SANE and streams image data back through gRPC.
6. The guest routes the image only to the authorized scan session, and the host releases the device lock when finished.

> **Network direction:** The connection is outbound **from the VM** and inbound **to the Linux host**. Images return over that existing connection; the guest does not need a separate incoming listener. A long-lived connection must still be monitored and re-established after failures.

## 5. Recommended investigation order

1. **SANE/SANED:** Learn the native Linux scanner control and network backend behavior.
2. **AirSane + sane-airscan:** Study a standards-based scanner-specific HTTP/eSCL approach.
3. **NAPS2 sharing:** Examine user-facing scanner sharing and service operation.
4. **scanservjs:** Examine service-based scanning and a browser-oriented control interface.
5. **Our gRPC prototype:** Compare startup connectivity, multi-VDI access, authorization, scanner locking, errors, performance, and image fidelity.

## 6. Conclusion

All five technologies demonstrate ways to access scanners across a network **without forwarding an entire USB device** into a VM. They do **not** all use the same application protocol:

- **SANED:** SANE network protocol over TCP.
- **NAPS2 Scanner Sharing:** eSCL over HTTP(S).
- **AirSane:** eSCL over HTTP.
- **scanservjs:** HTTP web interface/API backed by SANE.
- **sane-airscan:** eSCL/WSD client backend using HTTP(S).
- **Our planned product:** gRPC over HTTP/2/TCP/IP, with SANE integration and mTLS.

The reason to consider a custom gRPC product is not that existing network scanner sharing is impossible; it is to add **persistent VM agent connections, fine-grained VM/user authorization, session isolation, controlled scanner locking, and product-specific operations**.

## 7. Official references

- [SANE Project](https://www.sane-project.org/)
- [SANE networking / net backend](https://manpages.debian.org/stable/libsane-common/sane-net.5.en.html)
- [NAPS2 Scanner Sharing](https://www.naps2.com/doc/scanner-sharing/)
- [AirSane source code](https://github.com/SimulPiscator/AirSane)
- [scanservjs source code](https://github.com/sbs20/scanservjs)
- [sane-airscan source code](https://github.com/alexpevzner/sane-airscan)
- [gRPC documentation](https://grpc.io/docs/)

*Status: Research comparison and proposed engineering architecture. Product configuration details and actual port values must be validated against the installed version and environment. Our proposed production features are not claims of completed implementation.*
