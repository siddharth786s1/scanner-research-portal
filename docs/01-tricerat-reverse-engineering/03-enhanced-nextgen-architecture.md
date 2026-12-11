# Part III — Next-Generation Enhanced Print & Scan Virtualization Architecture

> **Design Objective (30-Year Systems Engineering Blueprint)**
> This document specifies the complete module architecture, OS contracts, wire protocols, codecs, state machines, security boundaries, and operational SLOs required to build a **next-generation Windows + Linux Print & Scan Virtualization platform** that decisively surpasses **Tricerat ScrewDrivers Essentials v7**.
>
> Ordering follows the required engineering sequence:
> 1. **Strategic Gap Analysis vs. ScrewDrivers Essentials v7**
> 2. **Windows Next-Gen Architecture (First)**
> 3. **Linux Next-Gen Architecture (Second)**
> 4. **Cross-Platform Transport, Reliability, Observability & Security Planes**
> 5. **Module Dependency Map & Target Engineering SLOs**

---

## 1. Strategic Gap Analysis: Why ScrewDrivers Essentials v7 Breaks or Falls Behind (2026+)

| Architectural Axis | Tricerat ScrewDrivers Essentials v7 Limitation | Next-Gen Architectural Solution |
| :--- | :--- | :--- |
| **Windows Driver & WPP Survival** | Built around a **Type 3 Universal Driver** (`ScrewDriversDrv.dll` in `spool\drivers\x64\3\`) + custom Port Monitor in `spoolsv.exe`. Blocked when **Windows Protected Print Mode (WPP)** is enabled; third-party V3/V4 drivers hit Windows Update end-of-servicing (`Jan 2026`–`Jul 2027`). | **Zero third-party drivers or port monitors by default:** Primary **PSA v4 (`PrintSupportVirtualPrinter`)** MSIX + session-scoped **Loopback IPPS + Inbox Microsoft IPP Class Driver**, with V4/XPS fallback only where WPP is off. |
| **Spool Stream Efficiency** | Proprietary **TMF** + plain **LZ4** (no cross-job/page object deduplication, no MRC layered raster compression, limited dictionary reuse). | **Canonical Streaming PDF 1.7/2.0** + **Font Subsetting** + **Session Content-Addressed Cache (`BLAKE3-256`)** + **Dictionary Zstd (`RFC 8878`)** + **MRC (`ISO 16485`) / Lossless JBIG2 (`T.88`) / JPEG2000** + raw ZPL/PWG-Raster passthrough. |
| **Capability & Finishing Fidelity** | `DEVMODE` <-> TMF <-> PPD/CUPS translation drops duplex, trays, and finishing silently when private `dmDriverExtra` or vendor PPD keys mismatch. | **Unified PWG IPP Semantic Capability & Constraint Graph (`PWG 5100.13` / `5100.14`)** validated pre-submission (`job-constraints-supported`, `job-resolvers-supported`, `media-col-database`). |
| **Logon Storm & Session Isolation** | Eager queue creation and capability handshakes at session logon create `spoolsv.exe` contention during mass logons. | **Zero-Logon-Storm Metadata Sync** (`5–20 KB`) + single warm **Smart PSA Virtual Printer** or **Lazy IPPS Materialization**, protected by explicit **`PRINTER_INFO_3` SDDL** user/session ACLs. |
| **Scanning Protocol Coverage** | Classic TWAIN/WIA/SANE only; requires disabling Citrix Virtual Channel Allow List (`VSCAN01` per app `.exe`); no native driverless eSCL/TWAIN Direct; no WIA host exposure verified. | **Host:** TWAIN 2.5+ (32/64) + WIA 2.0 (Session-0 broker) + **TWAIN Direct (`PDF/Raster` `PWG 5102.4`)**. **Client:** **eSCL / Mopria Scan** + TWAIN Direct first, then WIA 2.0 / TWAIN 2.5+ / `sane-airscan` + `libsane`. |
| **Scan Bandwidth & Edge Processing** | Buffered image return over VC without dual-stream preview or client-side blank/deskew stripping. | **64–256 KB Strip/Tile Streaming**, adaptive CCITT G4 / JBIG2 / Lossless WebP / AVIF / eSCL-JPEG passthrough, **75–100 DPI progressive preview**, and **client-side blank-page drop / auto-deskew / border crop**. |
| **Scanner Locking & Fault Recovery** | Per-acquisition or session-wide lock wedges hardware (`WIA_ERROR_BUSY` / SANE busy after missed `sane_cancel`) across app crashes, cancels, and RDP disconnects. | **Cryptographic Lease-TTL + Heartbeat FSM** with deterministic hardware abort (`sane_cancel`, eSCL `DELETE`, TWAIN `MSG_RESET`, WIA cancel) and software FIFO multi-session arbitration. |
| **Transport QoS & Reconnect Resume** | Bulk print/scan channels compete on shared links; abrupt disconnects orphan queues or risk lost/duplicate jobs. | **VCAL Dual-Priority DVC** (`[MS-RDPEDYC]` v2 `PriorityCharge1` vs `PriorityCharge3` over `[MS-RDPEMT]` UDP/TLS), WebRTC (`bufferedAmountLowThreshold`), optional **QUIC/mTLS**, **credit-based backpressure**, and **UUIDv7 page-checkpoint resume**. |
| **Linux Isolation & Modern Desktop** | In-process FreeRDP plugin couples `libsane`/CUPS faults to `xfreerdp` stability; legacy PPD/root expectations fail on **CUPS 3.0**, **Wayland**, and **Flatpak/Snap**. | **`<50 KB` Pure-C FreeRDP 2/3 Shim** -> `SO_PEERCRED` UDS + `memfd_create` -> **`systemd --user` Isolated Daemon** + seccomp codec workers + **CUPS 3.x IPP/PAPPL** + **`xdg-desktop-portal`** + **`ipp-usb`**. |

---

## 2. Windows Next-Generation Architecture (First)

```mermaid
flowchart TB
    subgraph WIN_HOST["Windows RDS / AVD Session Host (Win11 24H2+ / Server 2025+ WPP Ready)"]
        direction TB
        subgraph PRINT_IN["Triple-Mode Print Ingestion"]
            PSA["Primary A: PSA v4 Virtual Printer (MSIX)<br/>PrintSupportVirtualPrinter<br/>Session-isolated, zero spoolsv code"]
            IPPS["Primary B: Inbox MS IPP Class Driver<br/>Add-Printer -IppURL ipps://127.0.0.1:port/...<br/>PRINTER_INFO_3 SDDL Session ACL"]
            LEG["Fallback C: V4 XPSDrv / Universal Print<br/>(Disabled automatically if WPP active)"]
        end

        subgraph SCAN_HOST["Unified Host Virtual Scanner Bus"]
            V_TW["32/64-bit Virtual TWAIN 2.5+ DS"]
            V_WIA["WIA 2.0 Minidriver + Session-0 Broker"]
            V_TD["TWAIN Direct REST Loopback (PDF/Raster)"]
        end

        CORE_H["Host Session Agent (User Session N)<br/>• PDF/OXPS Normalizer & BLAKE3 Cache<br/>• PWG Constraint Validator & DLP Watermark<br/>• Scan Lease Manager & OTel Trace Collector"]
        VC_H["VCAL Host Transport<br/>DVC Control (Pri 1) + Bulk Data (Pri 3)<br/>AEAD Inner E2EE (X25519)"]

        PSA --> CORE_H
        IPPS --> CORE_H
        LEG --> CORE_H
        V_TW --> CORE_H
        V_WIA --> CORE_H
        V_TD --> CORE_H
        CORE_H <--> VC_H
    end

    VC_H <== "DVC / Reliable UDP ([MS-RDPEMT]) / WebRTC / QUIC" ==> VC_C

    subgraph WIN_CLIENT["Windows Workstation Endpoint"]
        direction TB
        VC_C["VCAL Client Plugin<br/>msrdc.exe / mstsc.exe IWTSPlugin COM DVC"]
        CORE_C["Endpoint Daemon<br/>• BLAKE3 Cache & Zstd/MRC Reconstructor<br/>• Scan Strip Codec & Edge DSP (Blank Drop)<br/>• Lease FSM + Enhanced Virtual Test Harness"]
        OUT_P["Local Print Output<br/>IPP / Mopria / Win32 PrintCapabilities + Raw ZPL"]
        IN_S["Local Scan Harvesters<br/>eSCL/Mopria -> TWAIN Direct -> WIA 2.0 -> TWAIN 2.5"]

        VC_C <--> CORE_C
        CORE_C --> OUT_P
        IN_S --> CORE_C
    end
```

### 2.1 Navigating Windows Protected Print Mode (WPP) & the 2026–2027 Driver Sunset
Microsoft's roadmap creates an existential boundary for legacy print redirection:
- **January 15, 2026:** Windows Update ceased accepting new third-party V3/V4 printer drivers for Windows 11 / Server 2025+.
- **July 1, 2026:** Windows printer driver ranking prioritizes the inbox **Microsoft IPP Class Driver** over third-party drivers.
- **July 1, 2027:** Non-security third-party WU driver updates terminate.
- **Windows Protected Print Mode (WPP):** Controlled via GPO (`Configure Windows protected print`) or Intune OMA-URI `./Device/Vendor/MSFT/Policy/Config/Printers/ConfigureWindowsProtectedPrint`. When enabled, Windows **purges and strictly blocks all third-party V3/V4 drivers, custom Port Monitors (`MONITOR2`), Language Monitors, and legacy Print Processors** (disabling WPP later does *not* restore purged queues).

#### Triple-Mode Print Ingestion Engine
1. **Primary Mode A — Print Support App (PSA) v4 Virtual Printer (`printSupport2:PrintSupportVirtualPrinter`):**
   - **Deployment:** Enterprise-signed **MSIX** provisioned machine-wide for multi-session RDS (`Add-AppxProvisionedPackage`) paired with a minimal extension INF (`psa.inf`, `SoftwareType = 2`, `SoftwareID = pfn://<PFN>`, staged via `pnputil.exe /add-driver`), eliminating Microsoft Store dependency.
   - **Multi-Session Concurrency:** Manifest sets `desktop4:SupportsMultipleInstances="true"` and `uap11:SupportsMultipleInstances="true"`, declaring `<uap11:Extension Category="windows.printSupportVirtualPrinterWorkflow">` with `PreferredInputFormat = application/oxps` (default, or `application/postscript`) and unique `PrinterUri` attributes. Legacy Win32 GDI apps pass through Windows' **MXDC (Microsoft XPS Document Converter)** into OpenXPS before triggering `PrintWorkflowVirtualPrinterDataAvailableEventArgs` (note: CAD/plotter apps sensitive to MXDC stroke-to-fill flattening should route via Mode B IPPS `application/pdf` or Mode C raw passthrough).
   - **Execution Isolation:** Runs inside the Windows PSA background broker (`PrintWorkflowVirtualPrinterSession`, `PrintSupportSettingsUI`, `IPrintSupportPrintTicketValidation`) in the user's session—executing **zero third-party code inside `spoolsv.exe`** and surviving WPP natively.
   - **Single-Queue Smart Routing:** A single warm PSA Virtual Printer displays dynamic per-session client printers and live PWG capabilities/constraints directly inside its native Print Support UI, eliminating logon queue creation entirely.
2. **Primary Mode B — Session-Scoped Loopback IPPS + Inbox Microsoft IPP Class Driver:**
   - When enterprise workflows (e.g., silent batch ERP printing to named OS queues) require distinct Windows printer queues per physical device under WPP, the host session agent spins up an ephemeral per-session **IPP Everywhere (`PWG 5100.14`) IPPS server** on loopback (`ipps://127.0.0.1:<session_port>/ipp/<printer_id>` or `[::1]`) using an agent-provisioned trusted loopback TLS certificate.
   - Provisioned via `Add-Printer -IppURL "ipps://..."`, binding strictly to Microsoft's inbox **Microsoft IPP Class Driver** and Microsoft IPP port provider (100% WPP-compliant, zero custom Port Monitor).
   - **Mandatory `Get-Printer-Attributes` Contract:** Exposes `ipp-versions-supported` (`1.1`, `2.0`), `uri-security-supported` (`tls`), `operations-supported` (`2,4,5,8,9,10,11`), `document-format-supported` (`application/pdf`, `image/pwg-raster`, `image/urf`, `application/octet-stream`), `media-col-database` (`PWG 5100.7`), `sides-supported`, `print-color-mode-supported`, `finishings-col`, `job-constraints-supported`, and `job-resolvers-supported`.
3. **Fallback Mode C — Universal Print / Legacy Non-WPP Hosts:**
   - Supports **Microsoft Universal Print Anywhere** bridge for pure Entra-joined AVD/Cloud hosts, and an optional V4 XPSDrv (`[MS-RDPEXPS]` `DR_PRN_USING_XPS`) fallback strictly gated off whenever WPP is active.

### 2.2 Zero-Logon-Storm Queue Materialization & Session Isolation
- **Logon Budget (`< 50 ms`):** At RDP logon, the Control DVC exchanges only a compressed `5–20 KB` **Capability Delta Manifest** (identifying cached endpoint printer hashes). **Zero OS printer queues are created synchronously during Windows logon**, eliminating `Event ID 1111` storms across 500+ concurrent morning logons.
- **Lazy / Policy-Driven Creation:** Mode A PSA queue is always ready; Mode B IPPS queues materialize lazily on demand or asynchronously post-logon with throttled concurrency.
- **Strict SDDL Session ACLs (`PRINTER_INFO_3`):** Every session-scoped queue enforces an explicit Win32 security descriptor via `OpenPrinter2` (`PRINTER_ACCESS_ADMINISTER`) + `SetPrinter(Level 3)` granting `Print` / `ManageDocuments` / `ReadPermissions` solely to the user's SID or logon session SID (`S-1-5-5-X-Y`) plus `SYSTEM`/`Administrators`—preventing cross-session printer/document-title leaks.

### 2.3 Next-Generation Print Spool Pipeline (Surpassing TMF + LZ4)
1. **Canonical Intermediate Format:** Incoming OXPS/PDF streams from PSA/IPPS are normalized via an isolated sandboxed **PDFium / MuPDF** pipeline into streaming, page-independent **PDF 1.7/2.0** pages paired with a structured **PWG IPP Job Ticket**.
2. **Font Subsetting & `BLAKE3` Session Cache:** TrueType/OpenType/CFF fonts are subsetted strictly to active glyphs; immutable glyph tables, ICC color profiles, and repeated form/logo XObjects are hashed (`BLAKE3-256`) against a bounded **host/client LRU dictionary**. Repeated assets transmit 32-byte IDs instead of megabytes of font/vector payload.
3. **Adaptive Hybrid Compression:**
   - **Vector/Text Pages:** **Zstd (`RFC 8878`)** levels 3–6 with pre-trained PDF/IPP dictionaries (beating LZ4 compression ratio by 2–4x at wire parity).
   - **Raster/Mixed Pages:** **MRC (`ISO/IEC 16485` / `ITU-T T.44`)** 3-layer separation: 1-bit foreground text mask encoded in **strictly lossless/symbol-verified JBIG2 (`ITU-T T.88`)** (preventing lossy OCR character-substitution bugs!) + **JPEG 2000 / WebP** continuous-tone background.
   - **Thermal/Label Passthrough:** ZPL/EPL/ESC-POS/PWG-Raster streams bypass PDF normalization cleanly via `application/octet-stream` / `image/pwg-raster` wrapped in Zstd frames.
4. **Bidirectional PWG Semantic Capability Graph:** Maps local Windows `PrintCapabilities` XML / IPP attributes directly into `PWG 5100.13` constraints and `PWG 5100.14` `media-col-database`, allowing the host PSA/IPP dialog to resolve conflicts (e.g., duplex + transparency incompatibility) *before* submission instead of silently dropping duplex on the endpoint.

### 2.4 Windows Next-Generation Scanning Engine
- **Host-Side Virtual Sources (All 3 Major Interfaces):**
  1. **TWAIN 2.5+ DSM (32-bit & 64-bit `.ds`):** Supports `TW_IMAGEMEMXFER` strip streaming, `DAT_EXTIMAGEINFO` (barcode/patch metadata), headless `ShowUI = FALSE`, and **out-of-process brokered DVC transport** (eliminating Tricerat's flaw where every third-party scanning `.exe` had to be whitelisted on `VSCAN01`).
  2. **WIA 2.0 (`IWiaDevMgr2` / `IWiaTransfer`) with Multi-Session Isolation:** Virtual WIA 2.0 minidriver running inside Session-0 `stisvc` (`NT AUTHORITY\LOCAL SERVICE`), paired with an authenticated **Session-0-to-Session-N ALPC/Named-Pipe Broker** routing `IWiaTransferCallback::GetNextStream` (`IStream`) requests directly to the owning user's session DVC. Because `stisvc` is machine-global across RDS sessions, every virtual WIA device object, named pipe, and COM registration MUST enforce explicit **per-user SID SDDL ACLs** (preventing both `E_ACCESSDENIED` `0x80070005` failures across non-console RDS sessions and cross-user scanner leakage between concurrent sessions).
  3. **TWAIN Direct (`_twaindirect._tcp`):** Localhost REST/JSON endpoint streaming native **PDF/Raster (`PWG 5102.4`)** to modern zero-driver apps.
- **Endpoint Harvesting Priority (Client Side):**
  1. **Driverless First:** **eSCL / Mopria Scan** (`_uscan._tcp` / `_uscans._tcp` + Windows 11 inbox Mopria WIA) and **TWAIN Direct** (`_twaindirect._tcp`).
  2. **Legacy Hardware Fallback:** Direct WIA 2.0 (`IWiaTransfer` `IStream`) and TWAIN 2.5+ (`TW_IMAGEMEMXFER`).
- **Adaptive Streaming Scan Codec & Edge DSP:**
  - **64–256 KB Strip/Tile Pipeline:** Never buffers entire multi-hundred-MB uncompressed DIBs before starting transfer.
  - **Content-Aware Encoding:** CCITT G4 / Lossless JBIG2 (1-bit OCR), Lossless WebP/PNG+Zstd (line art), JPEG/WebP/AVIF (color photos, with **zero-recompression passthrough** for hardware-encoded eSCL JPEGs).
  - **Dual-Stream Progressive Preview:** High-priority 75–100 DPI preview tiles stream immediately during scan sweep while full 300–1200 DPI archival tiles follow under credit flow control.
  - **Endpoint Edge DSP:** Optional on-device auto-deskew, black-border crop, hole-punch removal, orientation detection, and **adaptive blank-page drop** (discarding blank duplex backs before they cross the WAN while emitting clean metadata events).
- **Lease-TTL Hardware-Abort FSM & Enhanced Test Harness:**
  - **Finite State Machine:** `AVAILABLE -> LEASED_IDLE -> ACQUIRING_PAGE -> DRAINING_ADF -> RELEASING -> FAULT_RECOVERY -> AVAILABLE`.
  - **Lease TTL + Keepalive:** Grants a cryptographic `lease_id` with short idle/active TTLs (e.g., 15s / 30s). On TTL expiration, host process exit, or DVC `OnClose`, the endpoint immediately fires native hardware aborts (**eSCL `DELETE <job-uri>`**, **TWAIN Direct `stopCapturing`**, **WIA stream cancel**, or **TWAIN `MSG_RESET` -> `MSG_DISABLEDS` -> `MSG_CLOSEDS`**) preventing permanent `WIA_ERROR_BUSY` (`0x80210006`) wedges.
  - **Software Virtual Scanner Queue:** Multiplexes competing session requests with FIFO/priority queuing and clear owner attribution UI.
  - **Enhanced Deterministic Virtual Test Harness (RPOS++):** Replaces BMP-only RPOS with a full virtual peripheral simulator accepting **PDF, PNG, and multi-page TIFF**, simulating simplex/duplex ADF, paper-jam (`TWCC_PAPERJAM`), cover-open, out-of-paper, and WAN jitter inside CI/CD without hardware.

### 2.5 Windows RDP Client Plugin Modernization (`msrdc.exe` / Windows App + `mstsc.exe`)
- Registers exclusively as a **COM `IWTSPlugin` Dynamic Virtual Channel** (`VirtualChannelGetInstance` / `{CLSID}` under `HKLM`/`HKCU\Software\Microsoft\Terminal Server Client\Default\AddIns\...`) rather than legacy SVC (`AddIns\SDFXP` plain DLL), guaranteeing native compatibility across **`mstsc.exe`**, **AVD `msrdc.exe`**, and **Windows App**.

---

## 3. Linux Next-Generation Architecture (Second)

```mermaid
flowchart TB
    subgraph LX_USER["Linux Workstation (Unprivileged User Session — Wayland / X11 / Flatpak / Snap)"]
        direction TB
        SHIM["Thin FreeRDP 2/3 C Shim (< 50 KB)<br/>libvcal-freerdp2.so / libvcal-freerdp3.so<br/>Zero CUPS / SANE / Codec deps in-process"]
        UDS["$XDG_RUNTIME_DIR/vprintscan.sock<br/>SO_PEERCRED Auth + memfd_create Zero-Copy Rings"]
        AGENT["systemd --user Daemon (vprintscan-agent.service)<br/>• Seccomp-BPF Sandboxed PDF/JBIG2/Codec Workers<br/>• PWG Capability Graph & Lease-TTL FSM<br/>• Automated udev / polkit / logind Self-Diagnostics"]
        CUPS_OUT["CUPS 2.x / 3.x Engine<br/>libcups v3.0.0 / cups-local / PAPPL<br/>PPD-Free IPP Everywhere (Create-Job / Send-Document)"]
        SCAN_IN["Unified Scan Engine<br/>1. eSCL / sane-airscan / ipp-usb<br/>2. libsane (mandatory sane_cancel after EOF)<br/>3. sane-test(5) + Virtual eSCL Harness"]
        PORTAL["xdg-desktop-portal (libportal)<br/>org.freedesktop.portal.Print & .Usb"]

        SHIM <--> UDS <--> AGENT
        AGENT --> CUPS_OUT
        AGENT <--> SCAN_IN
        AGENT <--> PORTAL
    end

    SHIM <== "FreeRDP DRDYNVC ([MS-RDPEDYC])" ==> RDS_H["Windows RDS / AVD Session Host"]
```

### 3.1 Decoupled Out-of-Process Daemon (`systemd --user` + Thin FreeRDP 2/3 Shim)
Tricerat's coupled `sdfreerdp` / `vt2freerdp` plugin model pulls CUPS, SANE, and proprietary decoders directly into `xfreerdp`'s address space. In our enhanced design:
- **Thin Pure-C FreeRDP Shim (`< 50 KB`):**
  - Ships matched ABI shims (`libvcal-freerdp2.so` for `/freerdp2/` and `libvcal-freerdp3.so` for `/freerdp3/`).
  - Implements FreeRDP 3.10–3.21+ compliant `LoadChannels` lifecycle, `VirtualChannelEntryEx`, `const`-correct `IWTSPlugin` / `IWTSListenerCallback` / `IWTSVirtualChannelCallback`, and hardened `wStream` / `CHANNEL_FLAG_FIRST` / `CHANNEL_FLAG_LAST` bounds checks.
  - Contains **zero** print/scan/codec logic: solely frames DVC bytes over an authenticated Unix Domain Socket (`$XDG_RUNTIME_DIR/vprintscan.sock` verified via `SO_PEERCRED` PID/UID/GID) using `memfd_create` shared-memory ring buffers for zero-copy raster chunks.
  - **Benefit:** If a buggy third-party SANE backend segfaults or hangs on USB I/O, only an isolated worker dies and auto-restarts—never the user's `xfreerdp` session.
- **Unprivileged `systemd --user` Agent & Sandboxed Workers:**
  - `vprintscan-agent.service` runs socket-activated under cgroup memory/CPU limits; untrusted PDF/JBIG2/image parsers execute in seccomp-bpf worker sandboxes.
  - **Wayland / Flatpak / Snap Native:** Integrates `libportal` (`xdg-desktop-portal` `org.freedesktop.portal.Print` and `org.freedesktop.portal.Usb`) and **`ipp-usb`** so sandboxed RDP clients access USB/network printers and scanners cleanly without `--device=all` or root privileges.

### 3.2 PPD-Free CUPS 2.x / 3.x & PAPPL Integration
- **CUPS 3.0 Ready (`libcups v3.0.0`, Jan 2026):** Eliminates all deprecated `ppdOpenFile` / `ppdFindOption` calls (`libppd` removal), natively targeting `cups-local` (user-session IPP daemon), `cups-sharing`, and **PAPPL** Printer Applications for legacy hardware.
- **1:1 PWG IPP Capability & Submission Parity:**
  - Discovers queues via mDNS (`_ipp._tcp` / `_ipps._tcp`) and `cupsEnumDests` + `cupsCopyDestInfo()` / `cupsFindDestSupported()`.
  - Translates `media-col-database`, `sides-supported` (`two-sided-long-edge`, `two-sided-short-edge`), `media-source`, and `finishings-col` directly into the shared **Canonical Capability Graph**—achieving zero lost duplex/tray options across Windows <-> Linux.
  - Submits canonical PDF / PWG-Raster / URF streams directly using `cupsCreateDestJob()` -> `cupsStartDestDocument()` -> `cupsWriteRequestData()` -> `cupsFinishDestDocument()`.

### 3.3 Unified SANE + `sane-airscan` + Lease-Safe Scanning Engine
- **Deduplicated Discovery Priority:**
  1. **Driverless eSCL / TWAIN Direct:** mDNS `_uscan._tcp`, `_uscans._tcp`, `_twaindirect._tcp`, plus `ipp-usb` local USB-over-IP bridges.
  2. **`sane-airscan`:** Unified eSCL + WSD backend with clean line-by-line streaming.
  3. **Direct `libsane` Backends:** Deduplicated by device serial/UUID against `sane-airscan`/`ipp-usb` entries so the user never sees duplicate phantom scanners.
- **Spec-Strict `sane_cancel()` & Non-Blocking Lease FSM:**
  - Executes `sane_set_io_mode` (non-blocking where supported), streams `sane_read` frames into strip/tile encoders, and **unconditionally invokes `sane_cancel()` even after `SANE_STATUS_EOF`** before `sane_close()`—eliminating the notorious *"first scan works, second stays busy"* SANE state-machine bug.
  - Never holds `sane_open()` (`libusb_claim_interface`) idle across session gaps; releases hardware immediately on lease TTL expiry or DVC `OnClose`.
- **Automated `udev` / `polkit` / `logind` / `ipp-usb` Self-Diagnostics:**
  - On missing device or `SANE_STATUS_DEVICE_BUSY`, the agent automatically inspects `/dev/bus/usb/*` ACLs (`uaccess` vs `scanner`/`lp` group), `systemd-logind` active seat state, `ipp-usb` interface ownership, and `saned` socket reachability, surfacing exact remediation diagnostics in structured telemetry.
- **Built-In Linux Virtual Harness:** Uses **`sane-test(5)`** (`test-picture`, ADF simulation, `enable-test-options`) plus loopback `_uscan._tcp` eSCL responder and Enhanced RPOS++ PDF/TIFF simulator for complete Linux parity with Windows.

---

## 4. Cross-Platform Transport, Reliability, Observability & Security Planes

### 4.1 Virtual Channel Abstraction Layer (VCAL)
| Transport Target | Exact Protocol Binding & QoS Mechanism |
| :--- | :--- |
| **Microsoft RDP / AVD** | `[MS-RDPEDYC]` v2 `DYNVC_CREATE_REQ`: **Control DVC** at **`PriorityCharge1`** (capabilities, leases, ACKs, progressive previews) + **Bulk Data DVC** at **`PriorityCharge3`** routed over **`[MS-RDPEMT]` reliable UDP** (`[MS-RDPEUDP]` + TLS) with TCP fallback. |
| **FreeRDP 2 / 3 (Linux)** | `drdynvc` (`VirtualChannelEntryEx` -> `IWTSPlugin`) bridged cleanly via UDS + `memfd_create` to `vprintscan-agent`. |
| **Citrix HDX / Omnissa Blast** | Dual ICA/Blast virtual channels separating high-priority control/preview frames from bulk transfer frames with explicit channel priority throttling; single broker process owns channel handles (no per-app `.exe` allow-list explosion). |
| **Browser / HTML5 (`WebRTC`)** | Dual `RTCDataChannel`s (SCTP) enforcing explicit backpressure via **`bufferedAmount`** and **`bufferedAmountLowThreshold`** (`onbufferedamountlow`)—eliminating insecure/unauthenticated raw TCP side-ports. |
| **Optional Direct `QUIC/mTLS` Sideband** | When LAN/Zero-Trust Mesh permits direct reachability, DVC bootstraps authenticated **QUIC (RFC 9000)** multi-stream bulk transport (`0-RTT`/`1-RTT`, zero TCP head-of-line blocking) with seamless fallback to DVC. |

### 4.2 Credit-Based Flow Control & Idempotent Page-Checkpoint Reconnect Resume
- **Credit Windowing & Jitter Throttling:** Sender maintains an explicit per-stream byte credit window (`256 KB–1 MB` BDP-tuned), slicing bulk frames to `16–32 KB` and dynamically shrinking bursts whenever RTT/interactive-channel jitter exceeds `40 ms` so `600 DPI` scans never lag mouse/keyboard/audio.
- **Idempotent Resume (`UUIDv7` + `BLAKE3`):**
  - Every job carries `job_uuid` (`UUIDv7`), `page_seq`, `chunk_offset`, and `BLAKE3` chunk digest.
  - Client persists streamed print/scan pages in a bounded encrypted staging ring and emits `PAGE_CHECKPOINT_ACK(job_uuid, page_seq)` only after downstream commit (CUPS/IPP acceptance or host TWAIN/WIA/TD consumption).
  - On RDP `AutoReconnect` / VPN roam, the sender resumes cleanly from `last_acked_page_seq + 1` with idempotent deduplication—guaranteeing **zero duplicate prints and zero lost ADF pages**.

### 4.3 OpenTelemetry Distributed Tracing & Cross-OS Correlation
- Injects W3C **`traceparent` / `tracestate`** headers into every VCAL envelope.
- **Windows Host:** Correlates OTel spans with ETW **`Microsoft-Windows-PrintService`** (`{747EF6FD-E535-4D16-B510-42C90F6873A1}`, Operational **Event IDs 307, 801, 805**) while honoring enterprise *"Allow job name in event logs"* privacy policy.
- **Linux Endpoint:** Correlates `systemd --user` `journald` structured logs, IPP `Get-Job-Attributes` states, and SANE/eSCL frame latencies under the unified `TraceId`.
- **Core SLO Metrics:** `vprint.logon_sync_ms`, `vprint.spool_compression_ratio`, `vprint.dvc_backpressure_wait_ms`, `vprint.reconnect_resumed_pages`, `vscan.lease_aborts_total`, `vscan.blank_pages_dropped_total`, `vscan.interactive_jitter_ms`.

### 4.4 Zero-Trust Security, Dynamic DLP Watermarking & Audit Chain
- **End-to-End Inner AEAD Encryption:** Even over untrusted VDI brokers/HTML5 gateways, payloads optionally enforce inner **`X25519` + `ChaCha20-Poly1305` / `AES-256-GCM`** bound directly to endpoint device identity (mTLS/Entra/OIDC) and host session agent.
- **Host-Side Dynamic DLP Watermarking:** Injected inside the sandboxed PDF normalizer *prior* to encryption/transmission (user UPN, timestamp, source IP, session ID, `trace_id`) so endpoints cannot strip watermarks.
- **Hash-Chained Audit Ledger:** Append-only SHA-256 hash-chained records emitted to SIEM/OTLP containing `user_sid`, `device_id`, `job_uuid`, `document_sha256`, `page_count`, `dlp_classification`, `watermark_applied`, and terminal IPP/eSCL completion confirmation.

---

## 5. Module Architecture & Non-Functional Engineering SLOs

| Module Name | Platform | Key Responsibility & Boundary |
| :--- | :--- | :--- |
| `vcal-transport` | Shared (Win/Linux) | DVC (`IWTSPlugin`, FreeRDP 2/3, HDX, Blast), WebRTC, QUIC sideband, credit windowing, `UUIDv7` page-checkpoint resume, inner `X25519` AEAD |
| `pwg-cap-graph` | Shared (Win/Linux) | Canonical `PWG 5100.13/5100.14` capability/constraint/resolver graph + `PrintCapabilities`/IPP/SANE/eSCL schema mappers |
| `doc-codec-pipeline` | Shared (Sandboxed) | PDFium/MuPDF streaming PDF normalizer, font subsetter, `BLAKE3` LRU cache, dictionary Zstd, MRC/Lossless JBIG2/JPEG2000, strip/tile scan codecs, Edge DSP (deskew/blank-drop) |
| `win-print-ingest` | Windows Host | MSIX PSA v4 (`PrintSupportVirtualPrinter`), Ephemeral Loopback IPPS (`Add-Printer -IppURL`), `PRINTER_INFO_3` SDDL ACLs, ETW correlator |
| `win-scan-virtualizer` | Windows Host & Client | Host 32/64-bit TWAIN 2.5+ DS + WIA 2.0 Session-0 Broker + TWAIN Direct REST; Client eSCL/Mopria/TWAIN Direct/WIA/TWAIN harvester + Lease FSM + RPOS++ simulator |
| `linux-freerdp-shim` | Linux Endpoint | `<50 KB` pure-C `libvcal-freerdp2.so` / `libvcal-freerdp3.so` DVC adapter (`SO_PEERCRED` UDS + `memfd_create` ring) |
| `linux-user-daemon` | Linux Endpoint | `systemd --user` service, CUPS 2.x/3.x IPP/PAPPL submitter, `sane-airscan`/`libsane` (`sane_cancel`-safe) + Lease FSM, `xdg-desktop-portal` + `ipp-usb`, `udev`/`logind` diagnostics |
| `telemetry-audit` | Shared | W3C OTel exporter, Windows ETW / Linux `journald` correlator, DLP watermarker, hash-chained audit ledger |

### Target Engineering SLOs (Surpassing Legacy Baselines)
1. **Session Logon Impact:** `< 50 ms` p99 capability sync overhead (zero synchronous Spooler queue storms).
2. **First-Page Print Latency (LAN/WAN):** `< 400 ms` p95 from job submit to first page arriving at client IPP/CUPS queue via streaming PDF + Zstd.
3. **Duplex / Finishing Fidelity:** `100%` pre-submit constraint parity for all PWG IPP-exposed attributes (`sides`, `media-source`, `media-type`, `finishings-col`).
4. **Interactive RDP Jitter Under Bulk Load:** `< 40 ms` p99 mouse/keyboard/audio delta during concurrent 600 DPI color duplex scan or 500 MB print spooling.
5. **Hardware Fault / Cancel Recovery:** `< 2 s` deterministic scanner release after app crash, cancel, or RDP disconnect (`0%` stale `WIA_ERROR_BUSY` / SANE lock leaks).
6. **Reconnect Resilience:** `0` duplicate printed pages and `0` dropped ADF pages across transport disconnects via `UUIDv7` page-checkpoint resume.
