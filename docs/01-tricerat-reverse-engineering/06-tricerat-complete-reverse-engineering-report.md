# Tricerat ScrewDrivers Essentials v7 — Complete Reverse Engineering Report

> **Report Provenance & Verification Scope**
> This unified report consolidates our complete reverse-engineering findings for **Tricerat ScrewDrivers Essentials v7** across **Windows** and **Linux**, combining:
> 1. **Direct Static Binary Reverse Engineering (`[SHIPPED-BINARY]`, `[DISASSEMBLY-OBSERVED]`, `[ARCHIVE-DOC]`)** using **REA (`rea-agents 7.0.0`)** and `x86-64` disassembly (`objdump`) of the uploaded Linux endpoint archive **`ScrewDriversEndpoint_7.9.8.21387_Linux.tar.gz`**.
> 2. **Architecture, Module, Registry & Protocol Reconstruction (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`)** from the four supplied engineering dossiers (`Tricerat-Essentials-Engineering-Report.pdf`, `Tricerat-Linux-Engineering-Report.pdf`, Windows `README.md`, Linux `README.md`), OS subsystem contracts (Win32 Spooler `MONITOR2`/V3 DDI, `mstsc`/`msrdc`, TWAIN/WIA, FreeRDP, CUPS IPP, SANE), and vendor deployment documentation.
> 3. **Unexamined Binary Scope (`[UNEXAMINED-SCOPE]`):** Tricerat's Windows binaries (`ScrewDriversDrv.dll`, `sdrdp64.dll`, port monitor DLLs, `.ds` TWAIN drivers) and Tricerat's Linux scanning archive (`ScrewDriversScanning` / `libvt2freerdp-client.so`) were **not uploaded**, so their internal binary layout remains uninspected by REA.

---

## 1. Executive Architecture Overview

**Tricerat ScrewDrivers Essentials v7** provides ephemeral, session-scoped **printer** and **scanner** redirection across Microsoft **RDS/AVD**, **Citrix Virtual Apps & Desktops**, and **VMware/Omnissa Horizon** without installing OEM printer or scanner drivers on the remote Session Host (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`).

Unlike **ScrewDrivers Pro/Enterprise** (which add centralized print servers, SQL databases, Admin Console, TCP ports `5550–5553`, Cloud Connector, and Hold & Release pull printing), **Essentials** runs strictly point-to-point between the endpoint workstation and the remote session:

```text
  WORKSTATION / ENDPOINT                          REMOTE SESSION HOST / VDI
┌───────────────────────────────────┐           ┌───────────────────────────────────┐
│ Windows:                          │           │ Windows RDS Session Host:         │
│  EndpointClient.exe + sdrdp64.dll │◄═RDP VCs═►│  spoolsv.exe (Type 3 Drv +        │
│  ScanningClient.exe + TWAIN/WIA   │ SCREW04 / │   Port Monitor -> TMF + LZ4)      │
│  + RPOS (.bmp)                    │ SCREWD4 / │  Notification Service.exe         │
│                                   │ VSCAN01   │  Host Virtual TWAIN DS (.ds)      │
│ Linux (7.9.8.21387 Verified):     │           │                                   │
│  Adapter .so (FreeRDP / IGEL /    │           └───────────────────────────────────┘
│   ICA) dlopen()->libSDClientPlugin│
│  Cairo 1.18.4 PDF -> libcups IPP  │
│  (vt2* SANE scanning unuploaded)  │
└───────────────────────────────────┘
```

### Core Architectural Principles Discovered Across Platforms
1. **Two-Tier Transport vs. Execution Separation (`[SHIPPED-BINARY]`, `[DISASSEMBLY-OBSERVED]`):** On Linux, every transport adapter (`libsdfreerdp-client.so`, `libsdigelrdp-client.so`, `libsdica64.so`) statically embeds a common `~7.2–8.2 MB` transport/loader layer (`tlib` + `sdlib::VCClient` + `ClientDownloadMgr` + `ClientDllLoader`) and dynamically `dlopen()`s **`/opt/tricerat/lib/plugins/libSDClientPlugin.so` (`22.36 MB`)** via `CreateClient`/`FreeClient`.
2. **Dual Virtual Channel Multiplexing (`[DISASSEMBLY-OBSERVED]`, `[VENDOR-CORROBORATED]`):** Control traffic and bulk spool streams use **two separate channels** so ping/query/cancel commands never block behind print data: **`SD4` + `SD4D`** on FreeRDP/IGEL DVCs and **`SCREW04` + `SCREWD4`** on Citrix ICA and Windows RDS (`VSCAN01` adds scanning on Windows).
3. **TMF (TriMeta Format) + Adaptive LZ4 Compression (`[UPLOADED-DOC]`, `[DISASSEMBLY-OBSERVED]`):** Host print jobs are captured into Tricerat's TMF representation, compressed selectively with **LZ4 / LZ4_HC / Bzip2** (skipping compression when output grows), streamed down the channel, and rendered locally—using the OEM GDI driver on Windows or **Cairo 1.18.4 PDF synthesis -> `libcups` IPP streaming** on Linux.

---

## 2. Part I — Windows Architecture & Modules (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`)

*(Note: Windows installers/DLLs were not provided for binary disassembly; findings below summarize verified architecture from [Part I](./01-windows-reverse-engineering.md).)*

### 2.1 Workstation & Session Host Modules
| Side | Module / Registry Key | Function & OS Integration |
| :--- | :--- | :--- |
| **Workstation (Client)** | `ScrewDrivers Endpoint Client.exe` | Enumerates local/network queues (`EnumPrinters`, `GetPrinter`, `DeviceCapabilities`), sends printer capabilities upstream, decompresses TMF+LZ4, maps preferences to local `DEVMODEW`, and spools via local OEM driver. |
| **Workstation (Client)** | `ScrewDrivers Scanning Client.exe` | Discovers **TWAIN (`.ds`)**, **WIA (`stisvc`)**, and **RPOS (`.bmp`)**; enforces Scanners tab priority order and per-acquisition vs. session-wide locking; compresses and returns acquired pages. |
| **Workstation (RDP Hook)** | `sdrdp64.dll`, `install_rdp.exe`, `HKCU\Software\Microsoft\Terminal Server Client\Default\AddIns\SDFXP` | Loaded per-user by `mstsc.exe` (`SDFXP` = *ScrewDriversFXP*). Note: `msrdc.exe` / AVD drops static virtual channels (`SVC`) in favor of `IWTSPlugin` DVC (`[OS-RECONSTRUCTION]`). |
| **RDS Session Host (`Session 0`)** | `C:\Windows\System32\spool\drivers\x64\3\ScrewDriversDrv.dll` & `ScrewDriversUI.dll` | **Type 3 (V3) Universal Print Driver** running in `spoolsv.exe` (or `PrintIsolationHost.exe`). Captures GDI drawing and persists `DEVMODE` (`SetPerUserDevMode`). |
| **RDS Session Host (`Session 0`)** | Custom Port Monitor (`HKLM\SYSTEM\CurrentControlSet\Control\Print\Monitors\`, v4 names `SD4PRDP5`/`SD4PICA6`) | Implements Win32 `MONITOR2` (`StartDocPort`, `WritePort`, `EndDocPort`); serializes GDI/EMF + embedded font subsets into **TMF**, compresses with **LZ4**, and opens **`SCREWD4`** directly from `spoolsv.exe` (`WTSVirtualChannelOpen`). |
| **RDS Session Host (Broker)** | `ScrewDrivers Notification Service.exe` | Handles Session 0 <-> Session N notifications and binds control channel **`SCREW04`** and scan channel **`VSCAN01`**. |
| **RDS Session Host (Scan App)** | Virtual TWAIN Data Source (`.ds` in `twain_32` / `twain_64`) | Loaded in-process by 32/64-bit scanning apps (`Twack_32.exe`, `Twack_64.exe`); opens **`VSCAN01`** directly or via broker. |

### 2.2 Packaging, Licensing & Per-Session Client Auto-Update
- **Installers & Prerequisites (`[VENDOR-CORROBORATED]`):** Host MSI (`ScrewDriversEssentials_<Ver>.msi`, features `ADDLOCAL=Endpoint,Scanning`) + Workstation MSI (`ScrewDriversClient_<Ver>_x64.msi`, features `EndpointClient,ScanningClient`). Requires **.NET Framework 4.8**; dropped 32-bit OSes / Windows 7/8 / Server < 2012 R2 in v7.1.0+ (ARM64 added in v7.8.0).
- **Licensing (`X-Formation` v5.6.4+):** Node-locked (`LICENSE_MODE=LicenseActivate`) or Concurrent Server (`LICENSE_MODE=LicenseServer`, default TCP port **`6200`**).
- **Out-of-Band TCP Fallback:** Scanning TCP Client/Gateway uses TLS 1.2 on TCP port **`4600`** (`v7.1.3+`) when virtual channels are unavailable.
- **Per-Session Client Auto-Update (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`):** On version mismatch (even connecting to older compatible servers), the host pushes the matching client plugin over the virtual channel without admin rights (logged under `HKLM\SOFTWARE\Tricerat\ScrewDrivers\Endpoint`).

### 2.3 Windows Printing & Scanning Pipelines & Critical Failure Modes
- **Printing Flow:** Remote GDI -> `ScrewDriversDrv.dll` -> `MONITOR2` Port Monitor -> **TMF** + **LZ4** (page-streaming from page 1) -> `SCREWD4` -> `EndpointClient` -> Local Spooler + OEM driver (`[UPLOADED-DOC]`).
- **Scanning Flow:** `ScanningClient` exposes TWAIN/WIA/**RPOS** -> host `.ds` (`MSG_OPENDS`, `TWSX_NATIVE`/`MEMORY`/`FILE`). **RPOS** injects local `.bmp` files through the full virtual channel stack to isolate VC/`.ds` issues from physical USB/WIA driver faults (`[UPLOADED-DOC]`).
- **Key Windows Limitations (`[UPLOADED-DOC]`, `[VENDOR-CORROBORATED]`, `[OS-RECONSTRUCTION]`):**
  1. **Windows Protected Print Mode (WPP) & V3/V4 Sunset:** WPP disables third-party Type 3 drivers and custom Port Monitors; Microsoft ends non-security WU V3/V4 driver updates by **July 1, 2027**.
  2. **Duplex Loss & Orphaned Queues:** Caused by client driver `Duplex Unit = Not Installed`, `DEVMODE` mismatches, or abrupt session teardown races.
  3. **Scanner Busy (`WIA_ERROR_BUSY` `0x80210006`):** Triggered by session-wide locking or TWAIN cancel/disconnect leaving State 6/7 unreleased without `MSG_RESET`.
  4. **Citrix Allow List & EDR Friction:** In-process `.ds` requires allowlisting every scanning `.exe` path for `VSCAN01`; hooking `mstsc.exe` via `HKCU\...\AddIns\SDFXP` + `install_rdp.exe` has triggered AV/PUA heuristics.

---

## 3. Part II — Linux Endpoint Binary Reverse Engineering (`ScrewDriversEndpoint_7.9.8.21387_Linux.tar.gz`)

*(Every SHA-256, Build-ID, instruction offset, wire constant, and API call in Sections 3.1–3.6 was directly verified via REA `rea-agents 7.0.0` and `objdump` disassembly on the uploaded Linux package.)*

### 3.1 Verified Archive Inventory, Toolchain & Dependency Profile (`[SHIPPED-BINARY]`)
- **Archive:** `ScrewDriversEndpoint_7.9.8.21387_Linux.tar.gz` (`13,362,463` B compressed; `46,100,480` B tar stream; `7` members / `6` extracted files; SHA-256 `600a99cba936eda38cab267cd249aa34d49e061e13f5d854a8b91b8510bc1fe8`; REA `ev_34bc8259cb34585c94863f94f99531c3f6f5ff2530a2dbb8ec5e1385e0257d28`, `ev_b3631b31ddd66ca5faa381a0e94cf9e43fc3a917ccabd647cc09472d759224cd`).

| Shipped File | Size (B) | SHA-256 / GNU Build-ID | Symbols / Exports / CUs | Install Destination (`install.sh`) |
| :--- | ---: | :--- | :--- | :--- |
| **`libSDClientPlugin.so`** | `22,363,208` | SHA-256: `0c894a98a936b6b573e09bd583ff2f3fb784b64c3b56e3014b00f58f08b7807d`<br/>Build-ID: `0f5bdc180103b21fc78ab98b02f63f20c4cc518d` | `20,833` sym / `8,989` exp / `220` CUs | `/opt/tricerat/lib/plugins/` |
| **`libsdfreerdp-client.so`** | `8,235,912` | SHA-256: `bb0bf243e2a76bbcdc99db99898d8dbf0900ee8c077f42f83004fb0605afaafd`<br/>Build-ID: `ef4dc2b83bb52260887620cb2720b781bae06a06` | `13,496` sym / `8,420` exp / `72` CUs | `/usr/lib/x86_64-linux-gnu/freerdp2/` |
| **`libsdigelrdp-client.so`** | `8,235,776` | SHA-256: `0729bbf47108901e32642bcb5111f915173ec3fdf7a0c3898e9cc2060f2e6288`<br/>Build-ID: `f0ed1eedf79ad45b16327c843c6727becdda8159` | `13,494` sym / `8,420` exp / `72` CUs | `/usr/lib/x86_64-linux-gnu/freerdp/` |
| **`libsdica64.so`** | `7,249,688` | SHA-256: `3d078533800acba64e08a2d7b500bf80a47ade45e0067054e3c42dd281ee760e`<br/>Build-ID: `e4ebd5a3b8e8664814da1d8707206b420f2ae0c6` | `11,645` sym / `8,601` exp / `11` CUs | `/opt/Citrix/ICAClient/` |
| **`install.sh` / `HowToInstallLinuxClient.md`** | `275` / `51` lines | Text installer (`bash`) and quick-start guide | — | Archive root |

- **Compiler & Bundled vcpkg Dependencies:** Built with **`GCC 11.4.0` (Ubuntu 22.04)** and **`Ubuntu clang 17.0.6`** (`-std=C++17`, TFS CI path `/home/tfsservice/myagent/_work/1/s/projects/...`, hardcoded `DT_RUNPATH = /home/tfsservice/myagent/_work/1/s/third-party/cups/cups`).
- **Statically Embedded Libraries:**
  - All 3 adapters embed **`freerdp 2.9.0`/`winpr`** (`61` CUs in FreeRDP adapters), **`lz4 1.10.0`** (`lz4.c`, `lz4hc.c`), **`bzip2`**, **`zlib`**, **`toml++ v3`**, **`g3log`**, **`fmt 12.2.0`**, **`nanoid`**, **`utfcpp`**, and `HowardHinnant date`.
  - `libSDClientPlugin.so` additionally bundles **`cairo 1.18.4`** (`108` CUs, including `cairo-pdf-surface.c`), **`pixman`** (`33` CUs), **`fontconfig`** (`27` CUs), **`freetype`** (`30` CUs), **`brotli`** (`12` CUs), and **`libpng`**.
- **Security/Linker Observations:** Zero OpenSSL (`libssl` / `libcrypto`) imports exist in any of the 4 `.so` binaries (`ev_56f48b10...`, `ev_d89c9a87...`). `libsdfreerdp-client.so` carries an unused `libcups.so.2` `DT_NEEDED` entry with `0` CUPS imports; all `25` actual `cups*`/`ipp*` imports reside inside `libSDClientPlugin.so`.

### 3.2 Two-Tier Adapter Split & Dynamic Plugin Loading (`[DISASSEMBLY-OBSERVED]`)
1. **`libsdfreerdp-client.so` vs `libsdigelrdp-client.so` (`ev_5a350c57bf6215c8ce82c1b31aa6e8cd8fd15caf8b1474cc3d31ea772ba81048`):**
   - `libsdfreerdp-client.so` logs `"Running as native FreeRDP client"` and compiles against **FreeRDP 2.x DVC ABI** (`UINT OnDataReceived(..., _wStream*)` using `Stream_Pointer`/`Stream_GetRemainingLength`).
   - `libsdigelrdp-client.so` (`-136` bytes total size delta) logs `"Running as IGEL client"` and compiles against **FreeRDP 1.x / IGEL legacy DVC ABI** (`int OnDataReceived(..., UINT32 cbSize, BYTE* pBuffer)` with `int` returns).
   - Both `DVCPluginEntry` (`0x16c990`) + `sd_plugin_initialize` (`0x16d7d0`) allocate `VCClient` (`0x1f8` B) and register **two DVC listeners** via `CreateListener`: **`"SD4"`** (control/RPC) and **`"SD4D"`** (bulk spool data), failing with exit code `0x0a` if either listener fails.
2. **`libsdica64.so` (Citrix Workspace ICA):**
   - Exports Citrix ICA driver callbacks (`DriverOpen/Close/Info/Poll/QueryInformation/SetInformation/GetLastError`). `OpenClient` (`0x16ebd0`) checks `VCClient::IsCompatibleICA()` (`ev_aa39797c...`) and `IsCompatibleICA_V4()` (`!(this->0x1e4 & 0x2)`, `ev_f6371cec...`). `DriverOpen` (`0x1a03b0`) opens two `SDVirtualChannelICA6` channels (`VdCallWd(..., 6, ...)`): **`"SCREW04"`** and **`"SCREWD4"`**, registers `ICADataArrival`, and calls `VCClient::EventConnected()`.
3. **Handshake, Plugin Match & `dlopen()` Loading (`VCClient::ProcessVersionInfo`, `ClientDownloadMgr`, `ClientDllLoader`):**
   - Server sends `SCREW_BLOCK_1` `0x96800969` (`0x24` / `36` B). If server version `< 7.2`, client spoofs **`7.0.0.11111`** (`0x2b67`, `compatible=1`); otherwise sets signature `0x6969` + **`CompatibilityFlags = 3`**.
   - `ClientDownloadMgr::MatchVersion` (`0x1d71d0`, `ev_e20b0abb...`) accepts exact version match or server `major == 6`; if no matching plugin is loadable, sets client version fields to **`0xffff.0xffff.0xffff.0xffff`** to force server-initiated dynamic plugin download (`0x1337f00d` / `0x13371dea`).
   - `ClientDllLoader::Load` (`0x215290`) `dlopen()`s `/opt/tricerat/lib/plugins/libSDClientPlugin.so` (or `.tricerat/plugins/`), calls `dlsym("CreateClient")` -> allocates `0x260` (`608`) B `SDClient`, and forwards every `SCREW_BLOCK_1` block under mutex (`this+0x80`) to `m_pClient->ProcessBlock`.

### 3.3 Wire Protocol, Two-Layer Compression & 94-Opcode Table (`[DISASSEMBLY-OBSERVED]`)
- **16-Byte `SCREW_BLOCK_1` Frame (`VCClient::DataQueued`, `0x210710`):** `+0x00 = 0x43495245` (`"ERIC"` LE signature), `+0x04 = BlockType` (`uint32_t`), `+0x08 = Flags/Resv`, `+0x0C = TotalSize`.
- **Two Compression Layers:**
  1. **Outer `tlib::DataChunk<SCREW_BLOCK_1>` (`Compress` `0x291d80` / `DeCompress` `0x292210` / `Finalize` `0x2908c0`):** Appends `12`-byte trailer; codec `0`=None, `1`=Bzip2 (`level=9`, `workFactor=30`), `2`=LZ4 (`LZ4_compress_default`), `3`=LZ4 HC. Automatically reverts to `0` (`MemCopy`) if `compressed_size >= uncompressed_size`.
  2. **Inner Spool Payload (`SDV4_BLOCK_TYPE_PORTDATA_COMPRESSED`, `0xdaddee06`, in `SDClient::Spool` `0x1a09c0`):** `16`-byte inner header (`+0x00` offset, `+0x04` compressed bytes, `+0x08` uncompressed bytes, `+0x0C` codec: `0`=None, `1`=`LZ4_decompress_safe`). Opcode `0xdaddee05` carries uncompressed data directly.
- **Selected Key Opcodes (`GetScrewBlockTypeAsString` `0x265090` -> 94 total constants, `ev_6fd893d8...`):**
  - `0x09119110` / `0x09119111`: `PING` / `PONG`; `0x09559550`: `ECHO` (emitted immediately after `EndDoc`).
  - `0x96800968` / `0x96800969`: `VERSION_REQUEST` / `VERSION`.
  - `0x13370968` / `0x13371dea` / `0x1337f00d`: `PLUGIN_VERSION_INFO` / `PLUGIN_LOAD` / `PLUGIN_FILE_DOWNLOAD`.
  - `0x42214242` / `0x42214243`: `CLIENT_IPV4_REQUEST` / `CLIENT_IPV4` (`ProcessClientIPv4()` returns `false` on Linux).
  - `0x94409440`..`0x94409442` & `0x09860986`..`0x09860990`: `PRINTER_REQUEST` (`0x38`B), `FONT_REQUEST`, `LANGID_REQUEST` & `PRINTER_INFO`, `FONT_INFO` (`0x09860988`/`0x09860989`), `LANGID_INFO`.
  - `0x311e1978`..`0x311e1983`: `STARTDOCPORT_OLD`..`STARTDOCPORT_5` (`0x311e1983` = UTF-16LE v5 doc start); `0x19780311`: `ENDDOCPORT`.
  - `0xdaddee05` / `0xdaddee06`: `PORTDATA` / `PORTDATA_COMPRESSED`.
  - `0x1f1221a1` / `0x1f1221f1`: `SDV6_BLOCK_TYPE_ENCRYPT_PRINT_JOBS` / `_ENCRYPTED`; `0x1f140001..00a0`: `PROXY_BLOCK_TYPE_*`; `0x00004334..0x0000face`: 28 legacy `SCREW_SIGNATURE_*` codes.

### 3.4 Config Schema, CUPS IPP Discovery & TMF -> Cairo PDF Print Pipeline (`[DISASSEMBLY-OBSERVED]`)
1. **`/etc/opt/tricerat/sdclient.conf`:** Parsed via `toml::v3::noex::parse_file` (`SDClient::ReadConfig`): `[log]` `enable` (`bool`, default `false`) and `level` (`"CRUCIAL"` | `"OPTIONAL"` | `"USELESS"` | `"ALL"`, default `"CRUCIAL"`).
2. **CUPS Enumeration (`SDPrinterMgr` `0x1a4aa0` & `SDPrinter` `0x1a8a90`):** Calls `cupsGetDests2(NULL, &dests)`, excludes CUPS printer classes (`atoi(cupsGetOption("printer-type")) & 2`), filters unready queues (`+0x110 == 0`), queries IPP capabilities via `cupsConnectDest` + `cupsCopyDestInfo` (`cupsGetDestMediaDefault`, `"orientation-requested"`, `"sides"`, `"printer-resolution"`), silently defaulting resolution to `300x300 dpi` (`0x12c`) if `ippGetCount == 0`.
3. **Job Buffering & TMF Decompression (`SDClient::StartDoc` -> `CPrintJobTMF` `0x1dae00` -> `CTMFDocParser`):**
   - `STARTDOCPORT_5` (`0x311e1983`) converts UTF-16LE job strings and `DEVMODE408W` via `utf8::utf16to8` + `tlibPRINT_ConvertDM408_Utf16to8` into `0xc0c`-byte `_SCREWDOC_START_5A`.
   - `CPrintJobTMF` streams data into `64 KiB` (`0x10000`) `CBufferFile` chunks.
   - `CTMFDocParser::InputHeader` validates `type == 1`, UTF-16LE `"triCeratTMF"` (`0x8e0e6e`), and magic `0x454e5552` (`"RUNE"`); `OpenCommon` reads compression at `+0x28` (`1` = `CStreamFilterZLIB` level 9, `2` = `CStreamFilterBZIP2`).
4. **Cairo PDF Synthesis & CUPS Streaming (`CTMFRender::DocStart/PageStart/DocEnd`):**
   - Converts job options via `cupsAddOption`: `media-source` & `InputSlot`, `number-up`, `orientation-requested` (`"3"`/`"4"`), `print-color-mode` (`"color"`), `sides` (`"one-sided"` / `"two-sided-long-edge"` / `"two-sided-short-edge"`).
   - Starts CUPS job/doc via `cupsCreateDestJob` -> `cupsStartDestDocument`, binds `cairo_pdf_surface_create_for_stream(_cairo_write_to_cups, this, 0, 0)` + `cairo_create`, updates scale/size per page (`cairo_identity_matrix`, `cairo_scale`, `cairo_pdf_surface_set_size`), tears down cleanly in `DocEnd`, and sends `SDV4_BLOCK_TYPE_ECHO` (`0x09559550`).

### 3.5 Verified Linux Binary Stubs & `install.sh` Bugs (`[DISASSEMBLY-OBSERVED]`, `[ARCHIVE-DOC]`)
- **Hardcoded Single Font:** `SDClient::QueryFonts` (`0x1a0c30`) ignores `fontconfig` and returns `count = 1`, UTF-16LE `"Liberation Mono"` (`0x8d5830`).
- **Unimplemented Stubs:** `VCClient::ProcessClientIPv4` returns `false`; `AddFont`/`RemoveFont`, `Arc`/`ArcShort`/`ArcN`/`Circle`, `SendEscape`, `SendJobMessage`, `SPOOL_TYPE_PDF`, and `SPOOL_TYPE_RAW` log `"not implemented"` or unsupported.
- **`install.sh` Bugs:** Advertises `-u` (Uninstall) in `Help()` (`line 188`) but omits `u` from `getopts :hi:` (`line 217`); deletes `/etc/opt/tricerat` & `/var/log/tricerat` on reinstall; runs `chown $USER:$USER` (assigning `root:root` under `sudo`); appends `printf "[log]\nenable=false" >> ...` with no trailing `\n`; hardcodes `/usr/lib/x86_64-linux-gnu/freerdp2`; prints completion banner inside the `for` loop (`lines 265–267`); and `HowToInstallLinuxClient.md` cites old version `7.2.0.20456` and `var/log/tricerat` (missing leading `/`) while omitting `level`.

### 3.6 Linux Scanning (`vt2freerdp` -> SANE) Architecture (`[UPLOADED-DOC]`, `[OS-RECONSTRUCTION]`, `[UNEXAMINED-SCOPE]`)
Because the Linux Scanning Endpoint package (`vt2freerdp` / `vt2client.conf`, build `7.9.8.21387`) was not supplied, binary verification of `vt2*` remains `[UNEXAMINED-SCOPE]`. Documented behavior (`[UPLOADED-DOC]`) relies on `/dvc:vt2freerdp` interfacing `xfreerdp` to local `libsane` (diagnosed via `scanimage -L` / XSane), exposing three characteristic Linux failure patterns (`[OS-RECONSTRUCTION]`):
1. Missing scanners caused by `systemd-logind` `uaccess` USB permissions or **`ipp-usb`** claiming the USB interface (`LIBUSB_ERROR_BUSY` unless routed through `sane-airscan`).
2. Option name divergence across SANE backends (`"ADF"` vs `"ADF Front"` vs `"Automatic Document Feeder"`).
3. Sticky busy state after scan #1 or cancel when a persistent `libsane` caller omits **`sane_cancel()` after `SANE_STATUS_EOF`** or leaks `sane_open()` handles on DVC disconnect.

---

## 4. Consolidated Open Unknowns Requiring Missing Binaries or Live Capture

| Scope | Artifact / Trace Needed | What It Resolves |
| :--- | :--- | :--- |
| **Linux Scanning Binary** | `ScrewDriversScanning_7.9.8.21387_Linux.tar.gz` (`libvt2freerdp-client.so`, scanning plugin `.so`) | Exact `vt2` DVC channel strings, `vt2client.conf` TOML schema, SANE lock/`sane_cancel()` handling, image codec, and RPOS/lock parity on Linux. |
| **Windows Binaries** | `ScrewDriversEssentials_*.msi` + `ScrewDriversClient_*.msi` (`sdrdp64.dll`, `ScrewDriversDrv.dll`, port monitor `.dll`, `.ds`) | Exact v7 `sdrdp64.dll` SVC vs `IWTSPlugin` DVC split, exact TMF opcode generation inside Windows Port Monitor, packet-size cutoff for skipping LZ4, and Windows `.ds` channel IPC. |
| **Runtime Wire Capture** | Live RDP/chansrv/xrdp packet trace (`Part IV` verification matrix) | Exact runtime payload of `STARTDOCPORT_5`, `PORTDATA_COMPRESSED`, and live per-session dynamic plugin update download bytes. |
