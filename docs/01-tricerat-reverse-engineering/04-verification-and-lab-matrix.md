# Part IV — Clean-Room Verification & Lab Observation Matrix (Windows First, Then Linux)

> **Purpose**
> Both supplied PDF engineering reports (`Tricerat-Essentials-Engineering-Report.pdf` and `Tricerat-Linux-Engineering-Report.pdf`) emphasize a disciplined epistemic boundary: **enumeration does not prove data delivery, host submission does not prove client rendering, and expected architecture is not observed runtime behavior.**
>
> This playbook consolidates the exact clean-room procedures needed by a systems engineer to resolve every remaining `[UNKNOWN]` closed-source detail on a licensed Tricerat ScrewDrivers Essentials v7 installation *and* to benchmark a next-generation product against identical hardware and workload baselines.

---

## 1. Windows Verification & Closed-Source Resolution (First)

### 1.1 Static & Runtime Module Inventory (Resolving `[UNKNOWN]` Windows Internals)
1. **Workstation RDP Add-in Inspection (`HKCU\Software\Microsoft\Terminal Server Client\Default\AddIns\SDFXP`):**
   - Resolve the `Name` registry property, expand environment variables, and verify file version, digital signature, and SHA-256 hash of `sdrdp64.dll` (referencing the PowerShell procedure in the supplied Windows `README.md`).
   - Inspect `sdrdp64.dll` export table (`VirtualChannelEntry` / `VirtualChannelEntryEx` = SVC vs `VirtualChannelGetInstance` / COM `IWTSPlugin` CLSID = DVC) to resolve whether v7 uses SVC, DVC, or dual-mode on `mstsc.exe` vs `msrdc.exe`.
   - Attach Process Explorer / WinDbg / module inventory to the **live running `mstsc.exe` / `msrdc.exe` process** during an active session—remembering that per-session plugin matching can load a different file version than the base MSI installer.
2. **RDS Session Host Inventory:**
   - **MSI Feature Table:** Inspect `ScrewDriversEssentials_<Ver>.msi` and `ScrewDriversClient_<Ver>_x64.msi` `Feature` / `Registry` / `File` tables using `Orca` / `lessmsi` to capture exact feature IDs (`Endpoint`, `Scanning`, `EndpointClient`, `ScanningClient`) and v7 Port Monitor DLL filenames.
   - **Spooler & Monitors:** Inspect `HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors\` and loaded modules in `spoolsv.exe` (`ScrewDriversDrv.dll`, `ScrewDriversUI.dll`, Port Monitor DLL) alongside `HKLM\SOFTWARE\Tricerat\ScrewDrivers\Endpoint` (`LogClients = 1`, `LogPathClients`).
   - **Virtual TWAIN `.ds` Discovery:** Inspect `C:\Windows\twain_32\` and `C:\Windows\twain_64\` for Tricerat `.ds` binaries, their imports (`wtsapi32.dll` vs named pipe / RPC), and whether any host WIA minidriver is registered under `HKLM\SYSTEM\CurrentControlSet\Control\StillImage\`.

### 1.2 Windows Controlled Print & Scan Test Sequence
| Stage | Controlled Action | What It Establishes / Isolates |
| :--- | :--- | :--- |
| **1. Local Baseline** | Print a uniquely labeled 2-page duplex PDF locally; acquire 2 labeled sheets locally via native TWAIN/WIA. | Establishes physical printer duplex unit state, tray mapping, and baseline scanner dimensions/order/DPI. |
| **2. Session Mapping** | Run `Get-Printer \| Select Name,DriverName,PortName` on Host and Endpoint before/after RDP logon; disable competing native RDP printer redirection (`MS-RDPEPC`) so virtual queues are isolated by `DriverName`. | Proves capability discovery and session queue creation without print data transfer. |
| **3. Print Transaction** | Print labeled job (`REMOTE-AB-01`) with duplex selected; poll `Get-PrintJob` on workstation queue and inspect `LogPathClients` / ETW `Microsoft-Windows-PrintService` Events `307`/`801`/`805`. | Correlates host capture -> TMF/LZ4 transport -> local OEM spooler handoff -> physical tray/duplex output. |
| **4. Controlled RPOS Scan** | Select Tricerat's **RPOS** repository source inside remote app and acquire a known `.bmp` image. | Isolates virtual channel return path (`VSCAN01` / `SDFXP`), host `.ds` bitness, and app ingestion independent of physical USB/WIA/TWAIN drivers. |
| **5. Physical Scan & Lock Stress** | Acquire 2 ADF pages at 300 DPI; compare page count, orientation, dimensions vs baseline; cancel a job mid-acquisition and immediately launch a second scan (testing both per-acquisition and session-wide lock settings). | Measures `ScanningClient` lock release latency, `MSG_RESET` / `WIA_ERROR_BUSY` (`0x80210006`) handling, and scan image compression behavior. |
| **6. Reconnect & Sign-Out** | Pause/resume endpoint queue, disconnect RDP mid-session, reconnect, submit new job; finally sign out cleanly and sign back in. | Verifies queue deduplication, absence of orphaned `HKLM`/session queues, and clean registry/lock purge on logoff. |

---

## 2. Linux Verification & Closed-Source Resolution (Second)

### 2.1 Static & Runtime Archive Inspection (Resolving `[UNKNOWN]` Linux Internals)
1. **Archive Verification (`7.9.8.21387`):**
   - Verify `sha256sum` of both Endpoint and Scanning Endpoint x64 archives from `docs.tricerat.com/download`.
   - Extract and inspect `install.sh --help`, `ldd` dependencies of `libsdfreerdp-client.so` and `vt2freerdp` `.so` (`libcups`, `libsane`, `liblz4`, FreeRDP 2 vs FreeRDP 3 SONAME linkage), and exact paths installed under `/usr/lib*/freerdp2/` vs `freerdp3/`.
2. **Configuration & Diagnostics:**
   - Capture full schema of `/etc/opt/tricerat/sdclient.conf` and `/etc/opt/tricerat/vt2client.conf`.
   - Enable diagnostic logging and inspect `/var/log/tricerat` during connection, capability advertisement, print submission, scan start, cancel, and disconnect.
   - Capture intermediate Linux spool artifact (e.g., pausing the CUPS queue via `cupsdisable "$queue"` before printing from Windows and inspecting `/var/spool/cups/d*` MIME magic) to determine whether `sdfreerdp` renders TMF into **PDF**, **PostScript**, or **PWG/CUPS Raster**!

### 2.2 Linux Controlled Print & Scan Test Sequence
1. **Local Baseline (Connecting User Context):**
   - Verify environment & hardware as the exact user running `xfreerdp`: `cat /etc/os-release`, `uname -m`, `lpstat -r`, `lpstat -v`, `lpstat -p`, `lpoptions -p "$queue" -l`, `scanimage -L`.
   - Print `LOCAL-AB-01` (`lp -d "$queue" -t 'LOCAL-AB-01' ./two-pages.pdf`) and monitor `lpstat -W not-completed -o "$queue"`.
   - Acquire both labeled sheets locally with **XSane**; record pixel dimensions, order, color mode, DPI, and feeder/duplex options.
2. **Session Connection (`FreeRDP` DVC):**
   - Launch `xfreerdp /v:YOUR_RDS_HOST /u:YOUR_ACCOUNT /dvc:sdfreerdp /dvc:vt2freerdp` (omitting `/printer` native redirection).
   - Verify host-side `Get-Printer` and remote app scanner list; correlate with `/var/log/tricerat`.
3. **Earliest-Observable Boundary Isolation (`Print` & `Scan`):**
   - **If printer missing in session:** Check `/var/log/tricerat`, FreeRDP `drdynvc` load logs, host mapping policy, and CUPS `lpstat -p` visibility.
   - **If CUPS shows job but duplex is lost:** Compare `lpoptions -p "$queue" -l` (and IPP `Get-Printer-Attributes`) against Windows Print Dialog `DEVMODE` selection and paused `/var/spool/cups/d*` payload/control file (`c*`).
   - **If scanner missing in session:** Test `scanimage -L` as connecting user (`uaccess`/udev ACLs, `ipp-usb` collision check via `fuser`/`lsusb`), then verify `vt2freerdp` DVC load.
   - **If feeder moves but no image returns:** Confirm local XSane completes; correlate timestamps across app, `/var/log/tricerat`, and SANE debug env (`SANE_DEBUG_DLL=255`).
   - **If 1st scan works, 2nd stays busy:** Compare timing of (a) second local `scanimage`, (b) second remote scan, and (c) fresh scan after cancel (`sane_cancel()` / `sane_close()` lock lifetime measurement).
4. **Recovery Matrix:**
   - Test pause/resume CUPS queue, scan cancel, RDP network drop/reconnect, and clean Windows sign-out—changing one variable per run and recording duplicate queues, orphaned locks, and missing sources separately.

---

## 3. Benchmarking Criteria: ScrewDrivers v7 vs. Next-Gen Architecture

To objectively validate that the enhanced next-generation architecture described in [Part III](./03-enhanced-nextgen-architecture.md) outperforms Tricerat ScrewDrivers Essentials v7, record and compare identical test workloads across these 8 telemetry dimensions:

| Benchmark Metric | Baseline Target (ScrewDrivers v7) | Next-Gen Acceptance Target |
| :--- | :--- | :--- |
| **1. WPP Compatibility** | Breaks when Windows Protected Print Mode is enabled (V3 driver + Port Monitor blocked) | Passes `100%` under WPP Enabled on Windows 11 24H2+ / Server 2025+ via PSA v4 & Inbox IPP |
| **2. Logon Latency Delta (500 Concurrent Users)** | Measured baseline queue-creation delay | `< 50 ms` p99 capability sync; zero synchronous Spooler storm failures |
| **3. WAN Bandwidth per 50-Page PDF / 20-Page 300 DPI Color Scan** | TMF + LZ4 / scan VC stream bytes | `>= 50%` byte reduction via `BLAKE3` font/XObject cache + Zstd + MRC/WebP + blank-page drop |
| **4. Interactive RDP Jitter Under Bulk Load** | Measured baseline cursor/audio latency spike | `< 40 ms` p99 interactive delta via `PriorityCharge1`/`PriorityCharge3` + credit pacing |
| **5. Duplex & Finishing Preservation** | Track silent simplex/tray drops on Windows OEM & Linux IPP/PPD queues | `100%` pre-submit PWG constraint parity & output verification |
| **6. Scan Cancel & Crash Lock Recovery** | Track stale `WIA_ERROR_BUSY` / SANE busy occurrences | `< 2 s` automatic hardware release via Lease-TTL FSM + deterministic abort |
| **7. Mid-Job Disconnect / Reconnect** | Track dropped pages or duplicate prints | `0` duplicate prints, `0` lost scanned pages via `UUIDv7` page-checkpoint resume |
| **8. Linux Client Fault Isolation** | SANE/CUPS fault impact on `xfreerdp` session | `0` `xfreerdp` crashes under simulated SANE backend segfault (isolated `systemd --user` worker) |
