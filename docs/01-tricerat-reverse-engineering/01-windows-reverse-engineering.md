# Part I — Windows Reverse Engineering & Architecture Analysis: Tricerat ScrewDrivers Essentials v7

> **Document Scope & Evidence Classification**
> This engineering dossier reconstructs the complete runtime architecture, module layout, OS hooks, virtual channel transport, printing pipeline, scanning pipeline, licensing/update machinery, and operational failure modes of **Tricerat ScrewDrivers Essentials v7 on Windows** (`Windows Workstation` + `Windows Remote Desktop Services (RDS) Session Host` over Microsoft RDP).
>
> To maintain strict technical rigor without direct binary disassembly or a live licensed capture, every claim is explicitly classified into one of four epistemic tiers:
> - **[UPLOADED-DOC]** Directly stated in the four supplied artifacts (`Tricerat-Essentials-Engineering-Report.pdf`, `Tricerat-Linux-Engineering-Report.pdf`, Windows `README.md`, Linux `README.md`).
> - **[VENDOR-CORROBORATED]** Verified across Tricerat public technical documentation, release notes, Citrix Virtual Channel Allow List documentation, deployment guides, Atlassian KB fragments, and package catalogs (`winstall.app` / `manageengine.com`).
> - **[OS-RECONSTRUCTION]** Engineering reconstruction dictated by documented Windows OS contracts (Print Spooler `MONITOR2` / Type 3 Driver DDI, RDP `AddIns` / `WTSVirtualChannelOpen*`, TWAIN DSM `.ds` / WIA `stisvc` Session-0 boundaries).
> - **[UNKNOWN]** Closed-source or auth-gated details (`docs.tricerat.com` unindexed pages / gated Confluence TKB `2651914241`) that require clean-room inspection of installed binaries or a live trace.

---

## 1. Executive Architecture Overview (Windows)

**Tricerat ScrewDrivers Essentials v7** solves remote peripheral virtualization across **Microsoft RDS**, **Azure Virtual Desktop (AVD)**, **Citrix Virtual Apps & Desktops**, and **Omnissa/VMware Horizon** without installing native printer or scanner drivers on the remote Session Host (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).

Unlike **ScrewDrivers Pro** (which adds an Admin Console, Print Server management, Direct IP printing, and SQL-backed assignments) and **ScrewDrivers Enterprise** (which adds Cloud Connector and Hold & Release / Pull Printing), **Essentials** is strictly an **ephemeral, point-to-point session redirection tier** (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):
- **Zero SQL Server / Zero Print Server:** Essentials stores no centralized assignment database (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).
- **Two Core Subsystems:**
  1. **Printing (`Endpoint` / `EndpointClient`)**: Client discovers local/network Windows queues -> sends printer metadata/capabilities up the virtual channel -> Session Host creates per-session virtual queues backed by Tricerat's **Type 3 Universal Print Driver** -> remote app prints -> Host **Port Monitor** emits **TMF (TriMeta Format)** compressed with **LZ4** -> Client decompresses and spools to the local manufacturer driver (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).
  2. **Scanning (`Scanning` / `ScanningClient`)**: Client discovers local **TWAIN** and **WIA** sources plus the file-backed **RPOS** BMP repository source -> exposes virtual scan sources inside the remote session -> remote app requests acquisition (`DPI`, `color`, `feeder/duplex`) -> Client acquires image locally and streams compressed pixel data back across the virtual channel (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).

```mermaid
flowchart LR
    subgraph WS["Windows Workstation (Client Endpoint)"]
        direction TB
        EC["ScrewDrivers Endpoint Client.exe"]
        SC["ScrewDrivers Scanning Client.exe"]
        RPOS["RPOS Repository Source (.bmp)"]
        OEM_P["Local OEM Printer Driver + Spooler"]
        OEM_S["Local TWAIN (.ds) / WIA (stisvc) Drivers"]
        RDP_C["mstsc.exe / msrdc.exe<br/>AddIns\SDFXP -> sdrdp64.dll"]
        EC --> OEM_P
        SC --> OEM_S
        SC --> RPOS
        EC <--> RDP_C
        SC <--> RDP_C
    end

    RDP_C <== "RDP Virtual Channel(s)<br/>TMF+LZ4 Print | Control | Scan Data" ==> HOST_VC

    subgraph RDS["Windows RDS Session Host (Session N + Session 0)"]
        direction TB
        HOST_VC["Session Host Virtual Channel Endpoints<br/>(SCREW04 / SCREWD4 / VSCAN01 lineage)"]
        NSVC["ScrewDrivers Notification Service.exe"]
        SPOOL["spoolsv.exe (Session 0)<br/>ScrewDriversDrv.dll + ScrewDriversUI.dll<br/>+ Custom Port Monitor (TMF + LZ4)"]
        VDS["Host Virtual TWAIN DS (.ds 32/64-bit)"]
        APP_P["Remote Windows App (Print)"]
        APP_S["Remote Windows App (Scan)"]

        APP_P -->|"GDI / EMF + DEVMODE"| SPOOL
        SPOOL -->|"Port Monitor WritePort"| HOST_VC
        HOST_VC <--> NSVC
        APP_S <-->|"TWAINDSM.DLL / twain_32.dll"| VDS
        VDS <-->|"In-Proc VC / Broker IPC"| HOST_VC
    end
```

---

## 2. Packaging, Deployment, Runtime & Licensing

### 2.1 Installer Packages, Platform Floor, and Prerequisites
| Artifact / Property | Verified Detail | Classification |
| :--- | :--- | :--- |
| **Master Bundle** | `ScrewDriversEssentials<Version>.zip` (referenced in v7.0 Essentials guide) | `[VENDOR-CORROBORATED]` |
| **Session Host Installer** | `ScrewDriversEssentials_<Version>.msi` (install first on RDS/VDA/VDI master image) | `[VENDOR-CORROBORATED]` |
| **Workstation Client Installer** | `ScrewDriversClient_<Version>_x64.msi` / `ScrewDrivers Endpoint Client.msi` / `.exe` (Winget ID: `Tricerat.ScrewDriversClient`, latest referenced build `7.9.8.21387`) | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| **OS Floor (v7.1.0+)** | Dropped 32-bit OSes, Windows 7/8/8.1, and Server < 2012 R2; Windows ARM64 endpoint added in `v7.8.0` | `[VENDOR-CORROBORATED]` |
| **Runtime Prerequisite** | **.NET Framework 4.8** (required for v7 UIs and node-locked license activation; reboot required if freshly installed) | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| **Citrix Prerequisite** | Citrix Workspace App / Receiver must be installed *before* Endpoint Client so ICA hooks register | `[VENDOR-CORROBORATED]` |

### 2.2 MSI Feature Matrix & Silent Installation Switches
- **Host MSI Features (`ADDLOCAL`)**: `Endpoint` (printing session handler + virtual driver + port monitor) and `Scanning` (host scanning handler + virtual TWAIN source) (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).
- **Workstation MSI Features (`ADDLOCAL`)**: `EndpointClient` (client printer enumeration + TMF rendering/spooling) and `ScanningClient` (client TWAIN/WIA/RPOS enumeration + acquisition) (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).
- **Verified Silent Switches & Wrapper Flags (`[VENDOR-CORROBORATED]`)**:
  - MSI: `msiexec.exe /i "<package>.msi" /qn /norestart [/l*v "<logfile>"] ADDLOCAL=EndpointClient,ScanningClient` (or `ADDLOCAL=ALL`)
  - EXE wrapper (Advanced Installer): `/exenoui /qn /exelang <LCID>` (`1033` EN, `1036` FR, `1031` DE, `1041` JA, `1034` ES)
  - Directory property: `APPDIR="C:\Program Files\Tricerat"`
  - Note: Complete v7.3.1+ feature table IDs on `docs.tricerat.com/how-to-guides/installation/silent-install-switches-v731-or-newer` remain `[UNKNOWN]`.

### 2.3 Licensing Engine (`X-Formation` SDK)
- **Underlying SDK:** X-Formation licensing SDK (v5.6.4+ noted in v7 release notes) (`[VENDOR-CORROBORATED]`).
- **Modes (`LICENSE_MODE`) (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):**
  1. **Node-Locked / Machine-Bound:** `LICENSE_MODE=LicenseActivate` with `ACTIVATION_CODE_PROP="XXXX-XXXX-XXXX-XXXX"` (requires `.NET 4.8` runtime on the host for activation UI/tooling).
  2. **Concurrent / License Server:** `LICENSE_MODE=LicenseServer` with `LICENSE_SERVER_ADDR_PROP="6200@<fqdn>"` or `LICENSE_PATH="<port>@<fqdn>"` (default TCP port `6200`).

### 2.4 Automatic Client Updates & Per-Session Plug-in Matching
- **Documented Handshake (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):**
  1. Administrator upgrades only the Session Host MSI (`ScrewDriversEssentials`).
  2. On session connection, the Host handler exchanges plugin/client version metadata with the workstation client over the virtual channel.
  3. On mismatch (including connecting to a compatible older server), the Host streams the matching client plugin/binary package down to the workstation in the background without local admin rights, UI prompts, or session interruption.
  4. Auditable server-side via `HKLM\SOFTWARE\Tricerat\ScrewDrivers\Endpoint` (`LogClients = 1`, `LogPathClients`).
- **Architectural Consequence (`[UPLOADED-DOC]`):** Because per-session plugin matching can load or stage a version-matched add-in dynamically for a given session, inspecting the base MSI version alone is insufficient; actual runtime verification requires checking the active loaded module inside `mstsc.exe` / `msrdc.exe` and the registry target path.

---

## 3. Complete Windows Module, Binary, Channel & Registry Inventory

### 3.1 Workstation (Endpoint) Components
| Component / File / Registry Key | Role & Behavior | Status |
| :--- | :--- | :--- |
| `ScrewDrivers Endpoint Client.exe` | Workstation printing agent; discovers local/network Windows queues, sends printer capabilities upstream, receives TMF+LZ4 streams, decompresses, and submits jobs to local OEM printer drivers. | `[VENDOR-CORROBORATED]` |
| `ScrewDrivers Scanning Client.exe` | Workstation scanning agent; discovers local TWAIN/WIA drivers + RPOS, enforces source priority and device locking, runs local acquisitions, and returns compressed image payloads upstream. | `[VENDOR-CORROBORATED]` |
| `sdrdp64.dll` (64-bit) / `sdrdp5.dll` (32-bit legacy) | Windows RDP client virtual channel add-in loaded by `mstsc.exe` (`C:\Windows\System32\sdrdp64.dll` or install folder). | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| `install_rdp.exe` | Helper executable registering the RDP add-in under the connecting user's `HKCU` profile (historically also placed in `HKLM\...\Run` as `"ScrewDrivers RDP Plugin"`). | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| `HKCU\Software\Microsoft\Terminal Server Client\Default\AddIns\SDFXP` | Per-user RDP add-in registration (`Name` = path to `sdrdp64.dll`; legacy properties include `REMOTECONTROLPERSISTENT = 0`, `PCoIPEnabled = 1`). `SDFXP` stands for *ScrewDriversFXP* (1999 lineage). | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| Legacy v4 Control Panel (`sdcpl.exe` / `Client Control Panel.exe`) | Legacy endpoint configuration UI (`General`, `Scanners`, `Camera`, `Plugins`, `About` tabs in Simplify Scanning lineage; `Scanners` and `Scanning Settings` tabs in v7). | `[VENDOR-CORROBORATED]` |

### 3.2 RDS Session Host Components
| Component / File / Registry Key | Role & Behavior | Status |
| :--- | :--- | :--- |
| `C:\Program Files\Tricerat\ScrewDrivers\Common\ScrewDrivers Notification Service.exe` | Host Windows service; handles session/user notifications and session-side virtual channel coordination (explicitly bound to `SCREW04` and `VSCAN01` in Citrix Allow List docs). | `[VENDOR-CORROBORATED]` |
| `C:\Windows\System32\spool\drivers\x64\3\ScrewDriversDrv.dll` | **v7 Universal Print Driver Graphics DLL** (`sd6drv.dll` in v6). Path `...\spool\drivers\x64\3\` proves it is a **Windows Type 3 (V3) driver** executing in `spoolsv.exe` (or `PrintIsolationHost.exe`). | `[VENDOR-CORROBORATED]` |
| `C:\Windows\System32\spool\drivers\x64\3\ScrewDriversUI.dll` | **v7 Universal Print Driver Interface/UI DLL** (`sd6ui.dll` in v6). Exposes `DEVMODE` / Print Properties UI inside remote apps and persists per-user `DEVMODE`. | `[VENDOR-CORROBORATED]` |
| Custom Host Port Monitor (`Install_port.exe` / v7 monitor DLL; v4 names `SD4PICA6`, `SD4PRDP5`, `SD4PTCP` / `sd4pRDP5.dll`) | Registered under `HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors\`. Intercepts spool output inside `spoolsv.exe`, generates the **TMF** stream, applies **LZ4** compression, and pushes frames out the virtual channel. | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| Host Virtual TWAIN Data Source (`.ds` in `twain_32` / `twain_64` — exact filename `[UNKNOWN]`) | Loads **in-process** inside remote 32-bit/64-bit scanning apps (`Twack_32.exe`, `Twack_64.exe`, LOB apps) and communicates over `VSCAN01` (or session broker IPC). | `[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]` |
| `HKLM\SOFTWARE\Tricerat\ScrewDrivers\Endpoint` | Host/Endpoint settings including `LogClients` (`REG_DWORD`: `0`/`1`) and `LogPathClients` (`REG_SZ`). | `[VENDOR-CORROBORATED]` |
| `HKLM\SOFTWARE\Tricerat\Simplify Printing\ScrewDrivers Server v6` | Historical server config (`SetPerUserDevMode`, `StoreScrewDevMode`). | `[VENDOR-CORROBORATED]` |

### 3.3 Virtual Channel Identifiers & Protocol Transport
| Channel / Port | Owner / Process | Transport & Notes | Status |
| :--- | :--- | :--- | :--- |
| **`SDFXP`** | `mstsc.exe` (`sdrdp64.dll`) | RDP AddIn registration key name (`ScrewDriversFXP`). Exact split between SVC (`VirtualChannelEntry`) and DVC (`IWTSPlugin` for `msrdc.exe`/AVD) in v7 `sdrdp64.dll` is `[UNKNOWN]`. | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| **`SCREWD4`** | `C:\Windows\System32\spoolsv.exe` | High-volume print stream channel (verified via Citrix Virtual Channel Allow List). | `[VENDOR-CORROBORATED]` |
| **`SCREW04`** | `ScrewDrivers Notification Service.exe` | Control/notification virtual channel (verified via Citrix Allow List). | `[VENDOR-CORROBORATED]` |
| **`VSCAN01`** | `ScrewDrivers Notification Service.exe` + Host scanning app (`.ds` in-proc) | Scanning control & image data channel (verified via Citrix Allow List; requires enumerating each scanning `.exe` or disabling allow list). | `[VENDOR-CORROBORATED]` |
| **TCP `4600` (TLS 1.2)** | Scanning TCP Client / Gateway (v7.1.3+) | Out-of-band TCP/TLS fallback when virtual channels are unavailable (e.g., HTML5 web clients). | `[VENDOR-CORROBORATED]` |
| **TCP `5550–5553` / `6200`** | Print Server / Cloud Connector / License Server | Used by Pro/Enterprise (`5550–5553`) and concurrent License Server (`6200`); Essentials uses `6200` only if concurrent licensing is chosen. | `[VENDOR-CORROBORATED]` |

---

## 4. Deep Dive: Windows RDP Virtual Channel & Session-0 Architecture

Understanding how ScrewDrivers Essentials bridges Windows **Session 0** (services + spooler) and **Session N** (the user's RDS session) explains nearly all of its module boundaries:

1. **Client Side (`mstsc.exe` vs `msrdc.exe`/AVD):**
   - `mstsc.exe` inspects `HKCU\Software\Microsoft\Terminal Server Client\Default\AddIns\SDFXP` (and `HKLM\...`) at connection startup (`[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]`).
   - Microsoft supports three `Name` value formats (`[OS-RECONSTRUCTION]`):
     - Plain DLL path (`C:\...\sdrdp64.dll`) -> loads either a Static Virtual Channel (**SVC**, `VirtualChannelEntry` / `VirtualChannelEntryEx`, 7-char channel names) or DVC (`VirtualChannelGetInstance`).
     - `DLL:{CLSID}` or `{CLSID}` -> instantiates COM `IWTSPlugin` Dynamic Virtual Channel (**DVC**).
   - **Critical `msrdc.exe` / AVD distinction (`[OS-RECONSTRUCTION]`):** `mstsc.exe` supports both SVC and DVC, whereas AVD's `msrdc.exe` / Windows App **drops Static Virtual Channels** and supports only DVC (`IWTSPlugin`). Because Tricerat explicitly markets AVD/`msrdc` compatibility (`[VENDOR-CORROBORATED]`), v7 client components either implement `IWTSPlugin` (`VirtualChannelGetInstance` / DVC) for `msrdc` or fall back to TCP/Cloud Connector when SVC is unavailable (`[UNKNOWN]` which path Essentials v7 uses inside `sdrdp64.dll`).
2. **Host Side (Session 0 `spoolsv.exe` -> Session N RDP Connection):**
   - `spoolsv.exe` runs in **Session 0** (`NT AUTHORITY\SYSTEM`), whereas the user's RDP virtual channel stack lives in **Session N** (`rdpclip` / WinStation session kernel pipe `TermDD`) (`[OS-RECONSTRUCTION]`).
   - When `ScrewDriversDrv.dll` + the Port Monitor execute inside `spoolsv.exe`, the Port Monitor obtains the originating `SessionId` from the print job (`GetJob` / token session ID) and either:
     - Opens the session's virtual channel directly via `WTSVirtualChannelOpen(WTS_CURRENT_SERVER_HANDLE, SessionId, channelName)` / `WTSVirtualChannelOpenEx` (which explains why Citrix Allow List binds **`SCREWD4` directly to `C:\Windows\System32\spoolsv.exe`**) (`[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`), OR
     - Delegates control/discovery to `ScrewDrivers Notification Service.exe` / session helper (`SCREW04`) (`[VENDOR-CORROBORATED]`).
3. **Host Scanning Side (In-Process `.ds` inside User Session N):**
   - Remote applications (`Twack_32.exe`, `Twack_64.exe`, EHR/DMS apps) execute inside **Session N** and load Tricerat's virtual TWAIN Data Source (`.ds`) **in-process** (`[OS-RECONSTRUCTION]`).
   - Because Citrix Allow List explicitly lists `VSCAN01` for `Twack_32.exe`, `Twack_64.exe`, and custom scanning `.exe`s *as well as* `ScrewDrivers Notification Service.exe`, the `.ds` (or its shared scanning transport DLL) opens `VSCAN01` directly inside the application process (likely via DVC or session broker handoff, since SVC permits only a single handle per channel per session while DVC permits multiplexed listener instances) (`[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`).

---

## 5. Deep Dive: Windows Printing Pipeline ("From Print to the Output Tray")

```mermaid
sequenceDiagram
    autonumber
    participant App as Remote App (Session N)
    participant Spool as spoolsv.exe + ScrewDriversDrv.dll / UI.dll
    participant PM as ScrewDrivers Port Monitor
    participant VC as RDP Virtual Channel (SDFXP / SCREWD4)
    participant EC as EndpointClient.exe (Workstation)
    participant Local as Local Spooler + OEM Driver

    Note over EC,Spool: Phase 1 — Session Establishment & Queue Discovery
    EC->>EC: EnumPrinters / GetPrinter / DEVMODE capabilities
    EC->>VC: Send printer inventory + capabilities + plugin version
    VC->>Spool: Session handler builds per-session virtual queues (ScrewDriversDrv.dll)
    App-->>Spool: User opens Print Dialog -> sees virtual queue (no print data sent yet)

    Note over App,PM: Phase 2 — Job Capture & TMF Encoding
    App->>Spool: StartDoc / GDI Drawing / StartPage / EndPage + DEVMODE
    Spool->>Spool: ScrewDriversUI.dll validates/persists DEVMODE (SetPerUserDevMode)
    Spool->>PM: StartDocPort -> WritePort -> EndDocPort
    PM->>PM: Convert spool primitives + embedded fonts + DEVMODE -> TMF stream
    PM->>PM: Compress TMF blocks with LZ4 (skip compression on small packets)

    Note over PM,Local: Phase 3 — Transport, Decompression & Local Rendering
    PM->>VC: Stream LZ4-compressed TMF chunks (page-streaming starts at page 1)
    VC->>EC: Deliver chunks over RDP VC
    EC->>EC: Decompress LZ4 -> parse TMF + map preferences to local OEM DEVMODE
    EC->>Local: Spool / play back pages via local manufacturer printer driver -> Paper
```

### 5.1 Phase 1: Discovery & Virtual Queue Construction
1. Upon RDP connection, `EndpointClient` enumerates eligible local and network Windows print queues (`EnumPrinters`, `GetPrinter`, `DeviceCapabilities`) (`[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]`).
2. Capability metadata (printer name, paper sizes, trays/bins, duplex capability, color support, resolutions) is transmitted over the virtual channel (`[UPLOADED-DOC]`).
3. The RDS Session Host handler creates corresponding virtual queues bound to Tricerat's **Type 3 Universal Print Driver** (`ScrewDriversDrv.dll` + `ScrewDriversUI.dll`) and custom Port Monitor (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).
4. **Milestone Boundary (`[UPLOADED-DOC]`):** A ScrewDrivers queue appearing in the remote application's Print dialog establishes discovery, capability exchange, and session queue mapping—*before any print job data traverses the channel*.

### 5.2 Phase 2: GDI/EMF Capture, `DEVMODE`, Port Monitor, TMF & LZ4
1. **Universal Driver Execution (`[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`):**
   - Remote application writes via Win32 GDI (`StartDocW`, `StartPage`, `TextOut`, `BitBlt`, `StretchDIBits`, `EndPage`, `EndDoc`) against the virtual queue.
   - `ScrewDriversUI.dll` handles `DrvDocumentPropertySheets` / `DrvDocumentEvent` and `DEVMODEW` preference persistence (controlled historically by `SetPerUserDevMode` / `StoreScrewDevMode` registry flags).
   - `ScrewDriversDrv.dll` handles `DrvEnableDriver`, `DrvEnablePDEV`, `DrvStartDoc`, `DrvStartPage`, `DrvSendPage`, `DrvEndDoc` inside `spoolsv.exe`.
2. **Port Monitor & TMF Origin (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):**
   - Tricerat explicitly identifies its **Port Monitor** (`MONITOR2` interface: `InitializePrintMonitor2`, `OpenPort`, `StartDocPort`, `WritePort`, `EndDocPort`) as the origin of the proprietary **TMF (TriMeta Format)** stream.
   - **TMF Contents (`[VENDOR-CORROBORATED]`):** Built on principles similar to Windows EMF; encapsulates **vector graphics**, **bitmap regions**, **embedded font subsets** (so endpoints do not require RDS host fonts), and job preferences (`paper size`, `color`, `duplex`, `tray/bin`, `N-up`, `copies`). Supports **page-by-page streaming** (client printing begins as soon as page 1 arrives).
   - The original application document never leaves the Session Host (`[UPLOADED-DOC]`).
3. **LZ4 Compression (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):**
   - Outgoing TMF payloads are compressed with **LZ4**; Tricerat's 2022 Client Security note specifically documents that **compression is sometimes skipped for small packets** (avoiding compression overhead/expansion below a packet threshold; exact byte threshold `[UNKNOWN]`).

### 5.3 Phase 3: Workstation Decompression, OEM Mapping & Client Spooling
- `EndpointClient` receives the stream, decompresses LZ4 frames, reconstructs the TMF page stream, translates standard job settings onto the target local printer's `DEVMODEW`, and plays the job into the local Windows Print Spooler (`StartDocPrinter` / `CreateDC` + GDI playback) via the manufacturer's local driver (`[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]`).
- **Why Tricerat Places Spooling on the Client (`[UPLOADED-DOC]`):** Offloads OEM driver rasterization (`PCL`/`PS`/proprietary GDI) from the shared multi-user RDS server onto the endpoint CPU/memory, isolating `spoolsv.exe` from buggy OEM drivers.

---

## 6. Deep Dive: Windows Scanning Pipeline ("From Scan to the Calling App")

```mermaid
sequenceDiagram
    autonumber
    participant App as Remote App (Session N)
    participant DSM as TWAINDSM.DLL / twain_32.dll
    participant VDS as Host Virtual DS (.ds)
    participant VC as VSCAN01 / RDP VC
    participant SC as ScanningClient.exe (Workstation)
    participant HW as Local TWAIN / WIA Driver or RPOS

    Note over SC,App: Phase 1 — Enumeration & Priority Selection
    SC->>HW: Discover TWAIN (.ds) + WIA (stisvc) + RPOS (.bmp)
    SC->>SC: Apply Scanners Tab priority order -> select default source
    SC->>VC: Advertise virtual scan sources to Session N
    App->>DSM: Enumerate sources (MSG_GETFIRST / MSG_GETNEXT)
    DSM->>VDS: Query DS_Entry
    VDS-->>App: Present virtual source(s) + RPOS

    Note over App,HW: Phase 2 — Capability Negotiation & Locking
    App->>VDS: MSG_OPENDS -> set DPI, Color, Feeder/ADF, Duplex (State 4)
    VDS->>VC: Relay acquisition command + settings
    VC->>SC: Acquire hardware lock (per-acquisition OR session-wide lock)
    SC->>HW: Open local TWAIN/WIA device (or read RPOS BMP) & configure capabilities

    Note over HW,App: Phase 3 — Image Acquisition, Compression & Return
    HW-->>SC: Acquired page(s) (DIB / Memory / File / RPOS BMP)
    SC->>SC: Apply configured RDP scan compression (exact codec [UNKNOWN])
    SC->>VC: Stream compressed page image(s)
    VC->>VDS: Buffer image for State 6 -> 7 transfer
    VDS-->>App: Deliver via TWSX_NATIVE / TWSX_MEMORY / TWSX_FILE
    App->>VDS: MSG_ENDXFER / MSG_RESET / MSG_DISABLEDS / MSG_CLOSEDS
    VDS->>VC: Release command (unless Lock-Across-Session enabled)
    VC->>SC: Unlock local scanner
```

### 6.1 Discovery, TWAIN vs WIA Support & Priority Ordering
- **Endpoint Sources (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):**
  - `ScanningClient` enumerates both **TWAIN** Data Sources and **WIA** (Windows Image Acquisition) devices, plus **RPOS** (Tricerat's repository source).
  - The **Scanners** tab (`Installed Scanners` list) determines display order and default source priority (top item = default) (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).
- **Host Exposure (`[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`):**
  - Remote Windows applications select a virtual scan source exposed by Tricerat's host TWAIN Data Source (`.ds`) in `C:\Windows\twain_32` (32-bit apps) and `C:\Windows\twain_64` (`TWAINDSM.DLL`, 64-bit apps).
  - Whether v7 also exposes a host-side WIA minidriver (`IWiaMiniDrv` inside Session-0 `stisvc`) for WIA-only remote apps is `[UNKNOWN]` (all public Citrix Allow List bindings reference `Twack_32.exe` / `Twack_64.exe` and TWAIN workflows).

### 6.2 Controlled Isolation via RPOS (Repository Source)
- **What `RPOS` Is (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):**
  - `RPOS` is Tricerat's proprietary repository protocol/virtual source (`"Tricerat's RPOS protocol for browsing images saved to your clients computer"`) that accepts **`.bmp` bitmap images** stored on the workstation.
- **Architectural Diagnostic Power (`[UPLOADED-DOC]`):**
  - Because `RPOS` bypasses physical USB/network scanner drivers (`TWAIN`/`WIA`), ADF mechanics, and hardware locks while traversing the exact same virtual channel, compression/return pipeline, host `.ds`, and remote calling application:
    - **If RPOS `.bmp` succeeds but physical scan fails:** Proves the virtual channel, host `.ds`, and application return path work; isolates fault to endpoint TWAIN/WIA driver, feeder selection, or scanner lock state.
    - **If RPOS `.bmp` fails:** Isolates fault to virtual channel connectivity (`VSCAN01`/`SDFXP`), host `.ds` bitness (`twain_32` vs `twain_64`), or calling application transfer handling.

### 6.3 Device Ownership & Locking Semantics
- **Two Locking Modes (`[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]`):**
  1. **Per-Acquisition Lock (Default):** `ScanningClient` claims the physical TWAIN/WIA source (`MSG_OPENDS` / `IStiDevice::LockDevice`) when an acquisition starts and releases it after transfer completion/close.
  2. **Session-Wide Lock Option:** Client configuration extends exclusive scanner ownership across the entire RDP session.
- **Why Busy-Lock Failures Happen (`[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]`):**
  - If session-wide locking is enabled, or if a user cancels mid-ADF (`MSG_CLOSEDSREQ` / `TWRC_CANCEL`) without the host app issuing `DAT_PENDINGXFERS / MSG_RESET` -> `MSG_DISABLEDS` -> `MSG_CLOSEDS`, or if an RDP link drops mid-transfer, the local WIA service (`stisvc`) or TWAIN `.ds` retains the exclusive lock and throws `WIA_ERROR_BUSY` (`0x80210006`) on the next acquisition attempt.

### 6.4 Scan Compression & Transfer Pipeline
- `ScanningClient` exposes RDP compression options in the **Scanning Settings** tab (`[UPLOADED-DOC]`).
- While Tricerat marketing/overview pages mention LZ4 alongside TLS 1.2 for print/scan transport, the **exact per-image codec choices** inside `scanning-client-scanning-settings-tab` (e.g., lossless vs JPEG/PNG/TIFF/LZ4 and exact chunking over `VSCAN01`) are `[UNKNOWN]` in public sources (`[UPLOADED-DOC]`).

---

## 7. Documented Failure Modes, Security Constraints & Architectural Weaknesses

| Symptom / Risk | Root Cause in Tricerat v7 Architecture | Status |
| :--- | :--- | :--- |
| **Missing Duplex or Silent Simplex Fallback** | (1) Local OEM driver defaults to `Duplex Unit = Not Installed` so capability is never advertised upstream; (2) `DEVMODE` / feature XML mismatch across client/host builds; (3) Chromium/Acrobat custom print UI hiding driver features until `Ctrl+Shift+P`. | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| **Orphaned / Duplicate Session Queues** | Abrupt disconnect without clean logoff leaves server-side cached session registry/spooler queues out of sync, or reconnect triggers race before teardown finishes. | `[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]` |
| **Scanner Busy After Cancel / 1st Scan** | Session-wide lock enabled in client settings, orphaned `stisvc` (`WIA_ERROR_BUSY` `0x80210006`) or TWAIN state machine stuck in State 6/7 without `MSG_RESET`, or mid-scan disconnect leaving lock unreleased. | `[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]` |
| **PrintNightmare ACL Breakage** | Hardening `C:\Windows\System32\spool\drivers\x64\3\` with `SYSTEM` Deny breaks `ScrewDriversDrv.dll` and `ScrewDriversUI.dll` unless explicit `SYSTEM` Full Control exclusions are added. | `[VENDOR-CORROBORATED]` |
| **Windows Protected Print Mode (WPP) & 2026–2027 Driver Sunset** | **Existential architectural gap:** Microsoft stops publishing new V3/V4 drivers to WU (`Jan 15, 2026`), prefers Inbox IPP (`Jul 1, 2026`), stops non-security WU driver updates (`Jul 1, 2027`), and **WPP completely purges/blocks all third-party Type 3/Type 4 drivers and custom Port Monitors**—directly blocking `ScrewDriversDrv.dll` and Tricerat's Port Monitor wherever WPP is enabled. (Tricerat v7.9.0 added V4 support only for Direct IP, not virtual channel redirection.) | `[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]` |
| **Citrix / Policy Virtual Channel Blocks** | In-process host TWAIN `.ds` requires every custom scanning `.exe` path to be allow-listed for `VSCAN01` (or disabling Virtual Channel Allow List entirely), inflating attack surface. | `[VENDOR-CORROBORATED]` |
| **AV / EDR PUA Flags** | Per-user `HKCU\...\AddIns\SDFXP` + `HKLM\...\Run\install_rdp.exe` hooking `mstsc.exe` has triggered PUA detections (`PUA.Win32.Radmin.AN`) by security scanners. | `[VENDOR-CORROBORATED]` |
| **`msrdc.exe` / AVD SVC Limitation** | Classic `AddIns\SDFXP` SVC patterns are unsupported in `msrdc.exe` (which demands COM `IWTSPlugin` DVC or out-of-band Cloud Connector/TCP gateway). | `[OS-RECONSTRUCTION]` |

---

## 8. Explicitly Unknown Windows Internals (Requiring Clean-Room Binary / Runtime Inspection)

1. Exact **TMF** binary header, opcodes, vector-vs-raster fallback thresholds, and the exact packet-size cutoff where **LZ4** compression is bypassed.
2. Exact **v7 Port Monitor DLL name** and registry key under `HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors\` (only v4's `SD4PRDP5` / `sd4pRDP5.dll` is publicly confirmed).
3. Exact **v7 Host virtual TWAIN `.ds` filename(s)** under `C:\Windows\twain_32` / `twain_64`, and whether any host-side WIA minidriver exists.
4. Exact RDP virtual channel binding inside `sdrdp64.dll` (`SDFXP` SVC vs `IWTSPlugin` DVC vs separate channels `SCREW04`/`SCREWD4`/`VSCAN01` on RDP).
5. Exact compression codecs and retry/timeout policies exposed on `scanning-client-scanning-settings-tab`.
6. Exact file paths and IPC mechanism used during unprivileged **Automatic Client Updates**.
