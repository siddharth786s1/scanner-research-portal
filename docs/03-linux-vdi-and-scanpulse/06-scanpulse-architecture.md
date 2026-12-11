# ScanPulse – Architecture (HLD)

**Status:** Proposal for review. This document explains the approach only.
The detailed implementation plan will follow once the approach is approved.

---

## 1. Goal

Build a customer-ready **Linux-to-Linux scanner redirection** product:

- The **physical scanner** is plugged into the user's **Base Machine**.
- The **ScanPulse App** (scanner window) runs inside the user's **VDI**.
- The user scans from inside the VDI; the Base Machine does the actual scan
  and sends the page back to the VDI for preview and export (PDF / image).

---

## 2. Approach in one line

> When the user launches the VDI, the **Base Machine opens a secure TCP
> connection (mutual TLS) to the VDI**. This "path" stays open for the whole
> session, and the ScanPulse App uses it for the scanner list and for scans.

Key points:

- The **Base Machine always starts the connection** (Base → VDI). The VDI
  never connects to the Base Machine.
- The Base Machine already knows the **exact VDI IP** (it is the same IP used
  to launch the VDI).
- Scanner traffic uses its **own TCP connection on port 7600**, separate from
  RDP (port 3389). **No RDP virtual channel and no xrdp changes.**
- Everything runs in **user context** (no root).

---

## 3. Requirements

| # | Requirement |
|---|---|
| R1 | Linux Base Machine (scanner) → Linux VDI (ScanPulse App) |
| R2 | No virtual channel – scanner data on its own TCP connection, secured with mutual TLS |
| R3 | **The Base Machine initiates** the connection (Base → VDI) |
| R4 | The Base Machine uses the **exact VDI IP** it launched the VDI with |
| R5 | **One VDI per user** |
| R6 | The path is **opened at VDI launch**, before the App is opened |
| R7 | When the App is opened, the scanner list, settings, scan and file transfer use that open path |
| R8 | Reliable file transfer – sent in chunks, checked with SHA-256, confirmed with an ACK |
| R9 | Only **one inbound port on the VDI** (7600); nothing is opened on the Base Machine |
| R10 | All ScanPulse components run in **user context** (systemd user services, no root) |

---

<div style="page-break-before: always;"></div>

## 4. Architecture

```
      BASE MACHINE (Linux)                           VDI (Linux, xrdp)
+-------------------------------+              +-------------------------------+
| User                          |              |                               |
| | launches VDI (VDI IP)       |              |                               |
| v                             |              |                               |
| [ ScanPulse Launcher ]        |              |                               |
|   starts FreeRDP + Agent      |              |                               |
|   with the same VDI IP        |              |                               |
|                               |              |                               |
| [ FreeRDP client ]            |---RDP 3389-->| [ xrdp ]                      |
|                               |              |   remote desktop session      |
| [ ScanPulse Agent ]           |===TLS 7600==>| [ ScanPulse Service ]         |
|   user service, TLS client    | (base calls) |   user service, TLS server    |
|   retry + heartbeat           |              |   keeps path open, relays     |
|   |                           |              |   ^                           |
|   v                           |              |   | local socket (same user)  |
| [ Scanner Backend (SANE) ]    |              |   v                           |
|   |                           |              | [ ScanPulse App ]             |
|   v                           |              |   scanner list, Scan button,  |
| [ Scanner (USB) ]             |              |   preview / export            |
+-------------------------------+              +-------------------------------+
```

**Two independent connections, both started by the Base Machine:**

| Connection | Direction | Port | Carries |
|---|---|---|---|
| RDP | Base Machine → VDI | 3389 | Remote desktop (screen, keyboard, mouse) |
| ScanPulse path | Base Machine → VDI | 7600 | Scanner commands and scanned pages (mutual TLS) |

---

## 5. Components

| Component | Where | Runs as | Job |
|---|---|---|---|
| **ScanPulse Launcher** | Base Machine | User | Starts FreeRDP with the VDI IP and tells the Agent to connect to the same IP |
| **FreeRDP client** | Base Machine | User | Normal remote desktop connection (unchanged) |
| **ScanPulse Agent** | Base Machine | User service | Connects to the VDI, keeps the path alive, runs the scanner |
| **Scanner Backend** | Base Machine | (used by Agent) | Talks to the physical scanner (SANE / `scanimage`) |
| **ScanPulse Service** *(new)* | VDI | User service | Answers the Agent's connection, keeps the path open, relays messages between the App and the Agent |
| **ScanPulse App** | VDI | User | The window: scanner list, settings, Scan button, preview / export |

**Why a Service on the VDI?** The path must open at VDI launch, but at that
moment the App is not open yet. Something must already be running on the VDI
to answer the Agent's call – that is the Service (like a receptionist who
takes the call before the manager arrives). The App talks to the Service over
a **local socket that only the same user can open**.

---

## 6. Overall flow

### Stage 0 – One-time setup (installation)

1. IT installs the **Agent** on the Base Machine, and the **Service + App** on the VDI.
2. Both get a **certificate** (ID card) from the same company CA.
3. IT allows **port 7600 into the VDI** from the Base Machine.

### Stage 1 – User launches the VDI

4. The user starts the VDI from the Base Machine with **FreeRDP** (using the **VDI IP**).
5. The user logs into the VDI → the **Service starts automatically** and waits on port 7600.
6. The **Agent** calls **the same VDI IP on port 7600**. (If the Service isn't up yet, it retries every few seconds.)
7. **ID check (mTLS):** the Agent and the Service show certificates to each other. A stranger is rejected.
8. **HELLO:** the Agent says "I'm the scanner agent, version X" → the Service replies "Welcome".
9. ✅ **The path is open** – even though the App is not opened yet.
10. While idle, a tiny **heartbeat** ("still there?") runs every few seconds. If the path drops, the Agent reconnects.

### Stage 2 – User opens the App

11. The user opens **ScanPulse** on the VDI.
12. The App connects to the **Service** (inside the VDI).
13. The App asks: **"Which scanners?"** → Service → path → Agent.
14. The Agent checks the scanner → replies **"Canon LiDE 300"**.
15. The App shows the scanner in its list.
16. The user picks it → the App asks for its **settings** (dpi, color / gray) → the Agent replies → the App fills the settings window.

### Stage 3 – User clicks Scan

17. The user chooses settings (e.g. 300 dpi, color) and clicks **Scan**.
18. The request goes: App → Service → path → Agent.
19. The Agent tells the scanner to scan → **the page is scanned**.

### Stage 4 – The page comes back

20. The Agent sends **"file coming, 5 MB"**.
21. It sends the page in **small numbered pieces** (chunks).
22. It sends **"done" + a fingerprint (SHA-256)**.
23. The App checks: **size OK? all pieces? fingerprint matches?** → replies **"received OK"**.
24. The page appears in the App → the user can **preview / save as PDF or image**.

### Stage 5 – End

25. The user closes the App → the **path stays open** for the next scan.
26. The user **logs out / closes the VDI** → the path closes and the Agent stops calling.

### In one picture

```
BASE MACHINE                                VDI
Scanner <-> Agent ====== path :7600 ======> Service <-> App <-> User
                  (base calls VDI, mTLS)
```

<div style="page-break-before: always;"></div>

### Message flow

```
  Agent (Base)                      Service (VDI)             App (VDI)
-- Stage 1: User launches the VDI ----------------------------------------------
        |                                 | starts at login       |
        |-- connect VDI-IP:7600 --------->|                       |
        | no answer? wait, retry          |                       |
        |<= mTLS handshake ==============>|                       |
        |-- HELLO (version) ------------->|                       |
        |<- HELLO_ACK --------------------|                       |
        | PATH OPEN                       |                       |
        | idle: heartbeat                 |                       |
        |-- PING ------------------------>|                       |
        |<- PONG -------------------------|                       |
-- Stage 2: User opens the app -------------------------------------------------
        |                                 |<- LIST_SCANNERS ------|
        |<- LIST_SCANNERS ----------------|                       |
        |-- SCANNER_LIST ---------------->|                       |
        |                                 |-- SCANNER_LIST ------>|
        | (scanner settings: same way)    |                       |
-- Stage 3: User clicks Scan ---------------------------------------------------
        |                                 |<- SCAN_START_OPTS ----|
        |<- SCAN_START_OPTS --------------|                       |
        | scanner scans                   |                       |
-- Stage 4: Page comes back ----------------------------------------------------
        |-- FILE_BEGIN (size) ----------->|                       |
        |-- FILE_CHUNK 1..N ------------->|                       |
        |-- FILE_END (SHA-256) ---------->|                       |
        |                                 |-- file (relayed) ---->|
        |                                 |                       | verify file
        |                                 |<- FILE_ACK -----------|
        |<- FILE_ACK ---------------------|                       |
        |                                 |                       | show page
```

---

## 7. Keeping the path alive: retry + heartbeat

**Retry – "keep calling until someone answers".**
If the Agent's call fails (the user is still logging in, or the VDI is
restarting), the Agent waits and calls again: 2 s, 4 s, 8 s … up to about
30 s between attempts. Between attempts it sleeps and uses no CPU.

**Heartbeat – "are you still there?".**
While the path is idle, the two sides exchange a tiny PING / PONG every few
seconds. If several PONGs are missing in a row, the path is treated as dead:
the Agent closes it and goes back to retry. The Service also notices the
missing PINGs and tells the App "Scanner disconnected".

```
       +---------------+   answered    +-----------------+
 +---->|    RETRY      |-------------->|    PATH OPEN    |
 |     | (call again)  |               |  + heartbeat    |
 |     +---------------+               +--------+--------+
 |                                              |
 +----------------------------------------------+
              no PONG -> path is dead
```

The user never has to do anything – the path recovers by itself.

---

## 8. File transfer and completeness check

The scanned page is sent in small numbered pieces, not as one big block:

| Step | Message | Meaning |
|---|---|---|
| 1 | `FILE_BEGIN` | "A file is coming: name, total size" |
| 2 | `FILE_CHUNK` 1 … N | The data, piece by piece, numbered |
| 3 | `FILE_END` | "Done" + SHA-256 fingerprint of the whole file |
| 4 | `FILE_ACK` / `FILE_NACK` | App replies "received OK" or "bad, send again" |

The App accepts the file only if:

1. the **total size** matches `FILE_BEGIN`,
2. **all chunks** arrived in order with none missing,
3. the **SHA-256** it calculates matches `FILE_END`.

If the path breaks in the middle, the partial file is discarded – a half page
is never shown. Chunks also allow a **progress bar** and keep memory use low
for large scans.

---

## 9. Protocol messages

Every message = fixed header (type + length) + payload. The protocol is
**versioned** (checked in `HELLO`).

| Message | Direction | Purpose |
|---|---|---|
| `HELLO` / `HELLO_ACK` | Agent ↔ Service | Confirm protocol version after TLS |
| `PING` / `PONG` | Agent ↔ Service | Heartbeat |
| `LIST_SCANNERS` / `SCANNER_LIST` | App → Agent → App | Discover scanners |
| `GET_SCANNER_OPTS` / `SCANNER_OPTS` | App → Agent → App | Read the scanner's settings |
| `SCAN_START_OPTS` | App → Agent | Start a scan with chosen settings |
| `FILE_BEGIN` / `FILE_CHUNK` / `FILE_END` | Agent → App | Send the scanned page |
| `FILE_ACK` / `FILE_NACK` | App → Agent | Confirm the file arrived correctly |
| `SCAN_ERROR` | Agent → App | Report a scan failure with a readable reason |

The scanner messages and the framing already exist in ScanPulse today; the
new ones are `HELLO`, `PING` / `PONG` and the chunked `FILE_*` messages.

---

## 10. Security

- **Mutual TLS (TLS 1.2+):** the Agent and the Service both present
  certificates from the ScanPulse CA. Unknown machines are rejected.
- **Only one port opened, on the VDI.** Base Machines do not listen on any
  network port.
- **User context only:** every component runs as the logged-in user – no root.
- **Local socket on the VDI** between App and Service can only be opened by
  the same user.
- **No shell execution:** the scan command is run with a fixed argument list
  (prevents command injection).
- **Size limits** on every message (protects against memory-exhaustion attacks).
- The **CA private key** is never shipped to any machine.

---

## 11. Tech stack

| Area | Choice |
|---|---|
| Language | C++17 |
| Networking + TLS | Qt 6 network module (`QSslSocket` / `QSslServer`, OpenSSL underneath) – already used in ScanPulse |
| App UI | Qt 6 Widgets |
| Scanner backend | SANE via `scanimage` |
| Services | systemd **user** services (Agent on Base, Service on VDI) |
| Integrity | SHA-256 per transferred file |
| Packaging | `.deb` packages / installer bundles, certificate provisioning, logs |

---

## 12. Network requirements

| Requirement | Detail |
|---|---|
| Base Machine → VDI on **7600** | Must be reachable, the same way 3389 already is |
| Base Machine → VDI on **3389** | RDP, already in place |
| Nothing towards the Base Machine | No inbound port on the Base Machine |

---

## 13. Points to confirm

| # | Point | Why it matters |
|---|---|---|
| 1 | Port **7600 can be opened on the VDI** and reached from Base Machines | The path cannot open without it |
| 2 | **How the Agent receives the VDI IP** (via the ScanPulse Launcher, or another way) | The Agent must use the same IP as the RDP launch |
| 3 | Timing between **VDI login and Service start** | Covered by retry; confirm the delay is acceptable |
| 4 | **Heartbeat / retry timings** (e.g. PING every 10 s, retry up to 30 s) | Balance between fast detection and low traffic |
| 5 | **Scanner support** via SANE on customer scanners | Confirms which scanners work |

---

## 14. Summary

When the user launches the VDI, the **ScanPulse Agent on the Base Machine
connects to the ScanPulse Service on the VDI** over mutual TLS on port 7600
and keeps this path open, using **retry** and **heartbeat** to recover by
itself. When the user opens the **ScanPulse App**, it uses the path to get the
scanner list and to scan; the page comes back in **checked chunks (SHA-256 +
ACK)**.

The approach needs **no virtual channel, no xrdp changes, no root, and only
one inbound port on the VDI**, and it reuses the existing ScanPulse protocol
and scanning code.

<div style="page-break-before: always;"></div>

## 15. Architecture flow diagram

![ScanPulse – Direct TCP Approach, High-Level Design](images/scanpulse_hld_flow.png)
