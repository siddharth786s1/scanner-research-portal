# ScanPulse – Direct TCP Approach (Architecture)

**Status:** Proposal for review. This document explains the approach only;
the detailed implementation plan will follow after the approach is approved.

---

## 1. Goal

Build a customer-ready **Linux-to-Linux scanner redirection** product:

- The **physical scanner** is connected to the user's **Base Machine**.
- The **ScanPulse App** (scanner UI) runs inside the user's **VDI**.
- The Base Machine performs the scan and sends the scanned page back to the
  VDI, where the user previews and exports it (PDF / image).

---

## 2. Approach in one line

> The **VDI ScanPulse App opens a direct TCP connection, secured with mutual
> TLS, to the ScanPulse Agent on the Base Machine**, using the Base Machine IP
> that the VDI already knows from the RDP session.

Key points:

- Scanner traffic travels on its **own TCP connection** (port **7600**),
  separate from the RDP connection (port 3389).
- **No RDP virtual channel** is used, and **no changes to xrdp** are needed.
- The Base Machine IP is **not hard-coded**: it is read from the current RDP
  session.

---

<div style="page-break-before: always;"></div>

## 3. High-level architecture

```
     BASE MACHINE (Linux)                         VDI (Linux, xrdp)
+-----------------------------+              +-----------------------------+
| User                        |              |                             |
| | launches VDI              |              |                             |
| v                           |              |                             |
| [ FreeRDP client ]          |---RDP 3389-->| [ xrdp ]                    |
|   (xfreerdp)                |              |   remote desktop session    |
|                             |              |                             |
| [ ScanPulse Agent ]         |<--TLS 7600---| [ ScanPulse App ]           |
|   systemd service           |  (VDI calls) |   UI, scan request,         |
|   TLS server, port 7600     |              |   preview / export          |
|   handles scanner requests  |              |   TLS client                |
|   |                         |              |   ^                         |
|   v                         |              |   | current base IP         |
| [ Scanner Backend (SANE) ]  |              | [ Session IP Provider ]     |
|   |                         |              |   reads base machine IP     |
|   v                         |              |   from the RDP session      |
| [ Physical Scanner (USB) ]  |              |                             |
+-----------------------------+              +-----------------------------+
```

There are **two independent connections**:

| Connection | Direction | Port | Carries |
|---|---|---|---|
| RDP | Base Machine → VDI | 3389 | Remote desktop (screen, keyboard, mouse) |
| ScanPulse TLS | **VDI → Base Machine** | 7600 | Scanner commands and scanned pages |

---

## 4. How it works

### 4.1 Steps

1. The **ScanPulse Agent** starts on the Base Machine as a background
   (systemd) service and **listens on TCP port 7600**.
2. The user launches the VDI from the Base Machine using **FreeRDP**.
3. Once the RDP session is established, the **VDI knows the Base Machine IP**.
4. The user opens the **ScanPulse App** inside the VDI.
5. The App asks the **Session IP Provider** for the current Base Machine IP.
6. The App connects to `BaseMachineIP:7600`; both sides verify each other's
   certificate (**mutual TLS**).
7. The App requests the scanner list; the Agent discovers and returns it.
8. The user selects a scanner, adjusts settings, and clicks **Scan**.
9. The App sends the scan request; the Agent scans using the scanner backend.
10. The Agent sends the scanned page back over the same secure connection.
11. The App verifies the received data and shows it for preview / export.

### 4.2 Message flow

```
  ScanPulse App (VDI)                        ScanPulse Agent (Base Machine)
        |                                                 |
        |  get Base Machine IP from the RDP session       |
        |                                                 |
        |---- TCP connect to BaseIP:7600 ---------------->|  (agent listening)
        |<=========== mutual TLS handshake =============>|  (both verify certs)
        |---- HELLO (protocol version) ------------------>|
        |<--- HELLO_ACK ----------------------------------|
        |---- LIST_SCANNERS ----------------------------->|
        |<--- SCANNER_LIST -------------------------------|  "Canon LiDE 300"
        |---- GET_SCANNER_OPTS -------------------------->|
        |<--- SCANNER_OPTS -------------------------------|  dpi, color modes...
        |                                                 |
        |   user clicks Scan                              |
        |---- SCAN_START_OPTS (300 dpi, color) ---------->|
        |                                                 |  runs the scan
        |<--- file metadata + data chunks ----------------|
        |<--- completion (SHA-256) / SCAN_ERROR ----------|
        |                                                 |
        |   verify, preview, export as PDF / image        |
```

---

## 5. Main components

| Component | Side | Responsibility |
|---|---|---|
| **ScanPulse App** | VDI | User interface, scanner selection, scan settings, scan request, preview and export (PDF / image) |
| **Session IP Provider** | VDI | Finds the current Base Machine IP from the RDP session and gives it to the App |
| **ScanPulse Agent** | Base Machine | Runs as a systemd service, accepts TLS connections, handles scanner requests |
| **Scanner Backend** | Base Machine | Talks to the physical scanner (SANE / `scanimage` on Linux) and performs the scan |
| **Communication & Transfer Layer** | Both | TLS connection, versioned protocol messages, file transfer with integrity check |

---

## 6. Communication protocol

TCP is a byte stream, so ScanPulse uses its own small, **versioned
application protocol**. Every message is a fixed header (message type +
length) followed by the payload.

| Message | Direction | Purpose |
|---|---|---|
| `HELLO` / `HELLO_ACK` | App ↔ Agent | Exchange protocol version, reject incompatible peers |
| `LIST_SCANNERS` / `SCANNER_LIST` | App → Agent → App | Discover available scanners |
| `GET_SCANNER_OPTS` / `SCANNER_OPTS` | App → Agent → App | Read the scanner's supported settings |
| `SCAN_START_OPTS` | App → Agent | Start a scan with the chosen settings |
| File metadata / chunks / completion | Agent → App | Transfer the scanned page in chunks, with SHA-256 at the end |
| `SCAN_ERROR` | Agent → App | Report a scan failure with a readable reason |

The existing ScanPulse protocol already provides the framing and the scanner
messages; `HELLO` and chunked file transfer are the additions.

---

## 7. Tech stack

| Area | Choice |
|---|---|
| Language | C++17 |
| Networking + TLS | Qt 6 network module (`QSslServer` / `QSslSocket`, OpenSSL backend) — already used and working in ScanPulse |
| App UI | Qt 6 Widgets |
| Scanner backend (Linux) | SANE via `scanimage` |
| Base Machine service | systemd service |
| Integrity | SHA-256 of each transferred file |
| Packaging | `.deb` packages / installer bundles, certificate provisioning, logs |

---

## 8. Security

- **Mutual TLS (mTLS):** both the App and the Agent present certificates
  signed by the ScanPulse CA; unknown peers are rejected. TLS 1.2 or newer.
- **Authorization:** a valid certificate proves "this is a ScanPulse machine";
  in addition, the Agent must check that the connecting session belongs to
  **the same user**, so user A cannot reach user B's scanner.
- **No shell execution:** scan commands are run with a fixed argument list,
  never through a shell (prevents command injection).
- **Size limits:** every message has a maximum size (protects against
  memory-exhaustion attacks).
- **Private CA key** is never shipped or deployed to any machine.

---

## 9. Network requirements

For this approach to work at a customer site, the network must allow:

| Requirement | Detail |
|---|---|
| **VDI → Base Machine reachability** | The VDI must be able to open a TCP connection to the Base Machine IP |
| **Inbound port on the Base Machine** | TCP **7600** must be allowed into every Base Machine (host firewall + network firewall) |
| **Real Base Machine IP visible** | No NAT / gateway / load balancer between Base Machine and VDI that hides the Base Machine's real IP |
| **RDP as today** | Base Machine → VDI on 3389 (already in place) |

---

## 10. Conditions to validate

These must be confirmed before detailed implementation planning:

| # | Condition | Why it matters |
|---|---|---|
| 1 | **How the App retrieves the Base Machine IP** from the RDP session | The approach depends on it; the exact source (xrdp session information, the live RDP connection, etc.) must be confirmed |
| 2 | **The IP seen by the VDI is the real Base Machine IP** | If NAT or a gateway is in between, the VDI sees that device's IP and the connection fails |
| 3 | **The VDI can reach the Base Machine on port 7600** | The customer network / firewall may block the VDI → Base Machine direction |
| 4 | **Customer IT allows an inbound port on every Base Machine** | Some security policies do not allow listening services on endpoints |
| 5 | **Multiple users on one VDI** | Each App must use its own user's Base Machine IP; authorization must prevent cross-user access |
| 6 | **Base Machine IP change during a session** (Wi-Fi ↔ LAN, DHCP renew) | The App must detect the drop, re-read the IP, and reconnect |
| 7 | **Scanner backend / driver support** on the customer's scanners | Confirms which scanners work through SANE |

---

## 11. Summary

The **VDI ScanPulse App connects securely (mutual TLS over TCP) to the
ScanPulse Agent on the Base Machine**, using the Base Machine IP taken from
the current RDP session. The Agent discovers scanners, performs the scan, and
returns the scanned page to the VDI over the same connection.

The approach is **simple, independent of RDP virtual channels, and reuses the
existing ScanPulse code**. Its success depends on the customer network:
**the VDI must be able to reach the Base Machine's real IP on port 7600**.
These conditions (Section 10) should be validated first, before the detailed
implementation plan.
