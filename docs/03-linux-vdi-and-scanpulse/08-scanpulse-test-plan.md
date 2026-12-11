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
