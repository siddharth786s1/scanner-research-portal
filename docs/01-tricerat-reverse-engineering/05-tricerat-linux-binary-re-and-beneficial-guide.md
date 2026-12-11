# Part V — Binary Reverse Engineering (`ScrewDriversEndpoint_7.9.8.21387_Linux`) & Beneficial `ScanPulse 0.3.0.0` Engineering Guide

> **Document Scope, REA Provenance & Epistemic Firewall**
> This engineering report presents **direct static binary reverse engineering** performed using **REA (`rea-agents 7.0.0`)** on the uploaded Linux Tricerat endpoint package **`ScrewDriversEndpoint_7.9.8.21387_Linux.tar.gz`**, followed by a full architectural reconciliation and audit of **Beneficial's** Linux-to-Linux scanner redirection designs — specifically comparing Beneficial's three design specifications (`Linux_VDI_Scanner_Redirection_Architecture.md`, `DIRECT_TCP_APPROACH.md`, and the current target **`Seamless Scanner Plan: ScanPulse over RDP` v0.3.0.0**).
>
> Every technical claim in this dossier carries an explicit provenance tag:
> - **`[SHIPPED-BINARY]`** — Container metadata, SHA-256 hashes, ELF headers, `DT_NEEDED`/`DT_RUNPATH`, `.comment`/DWARF CUs, symbols, and strings directly extracted by REA (`ev_*`).
> - **`[DISASSEMBLY-OBSERVED]`** — x86-64 instructions, constants, vtable offsets, and control flow directly read from REA `inspect_with_objdump` disassembly of the four shipped `.so` libraries.
> - **`[ARCHIVE-DOC]`** — Text directly observed in `install.sh` and `HowToInstallLinuxClient.md` inside the uploaded archive.
> - **`[BENEFICIAL-ARCH]`** — Directly observed in Beneficial's earlier uploaded proposals (`DIRECT_TCP_APPROACH.md` and `Linux_VDI_Scanner_Redirection_Architecture.md`).
> - **`[BENEFICIAL-V0.3-PLAN]`** — Directly observed in Beneficial's *Seamless Scanner Plan: ScanPulse over RDP (Linux → Linux)* (`v0.3.0.0`, status: planned).
> - **`[UNEXAMINED-SCOPE]`** — Artifacts not supplied in this session: Tricerat's Linux scanning package (`ScrewDriversScanning` / `vt2*`), Windows server/client MSI/DLLs (`ScrewDriversDrv.dll`, `.ds` TWAIN drivers, `sdrdp64.dll`), and live runtime execution/packet captures.

---

## 1. Executive Revelations (Static Binary Findings vs. Prior Assumptions)

Reverse engineering the shipped ELF64 binaries resolves four open questions from [Part II](./02-linux-reverse-engineering.md) and overturns an important hypothesis about Tricerat's Linux print pipeline:

1. **No PostScript / No PPD Compilation on Linux (`[DISASSEMBLY-OBSERVED]`):** Contrary to speculation that Tricerat generates PostScript or parses PPDs on Linux, **`libSDClientPlugin.so`** statically embeds **`cairo 1.18.4`** (`cairo-pdf-surface.c`), **`pixman`**, **`fontconfig`**, **`freetype`**, **`brotli`**, and **`libpng`** to synthesize a **streaming PDF document** in memory (`cairo_pdf_surface_create_for_stream`) and feed it chunked over HTTP/IPP directly into **`cupsCreateDestJob` / `cupsStartDestDocument` / `_cairo_write_to_cups` -> `cupsWriteRequestData` / `cupsFinishDestDocument`**.
2. **Two-Tier Modular Split Across 3 Protocol Adapters (`[SHIPPED-BINARY]`, `[DISASSEMBLY-OBSERVED]`):** Every transport adapter (`libsdfreerdp-client.so` for FreeRDP 2.x, `libsdigelrdp-client.so` for IGEL/FreeRDP 1.x, and `libsdica64.so` for Citrix ICA) statically embeds an identical `~7.2–8.2 MB` C++ transport/loader stack (`tlib` + `sdlib::VCClient` + `ClientDownloadMgr` + `ClientDllLoader`) and dynamically `dlopen()`s `/opt/tricerat/lib/plugins/libSDClientPlugin.so` (`22.36 MB`) via `CreateClient(IClient*, IClient**)` / `FreeClient`.
3. **Dual Virtual Channel Multiplexing Across Both RDP and Citrix (`[DISASSEMBLY-OBSERVED]`):** Tricerat does **not** run control and bulk print data over a single pipe. Both RDP DVC adapters open **`"SD4"`** (control/RPC) + **`"SD4D"`** (bulk spool stream), and the Citrix ICA adapter opens two 7-char static virtual channels: **`"SCREW04"`** (control) + **`"SCREWD4"`** (bulk data).
4. **Hard Linux Stubs, Silent Fallbacks & Absence of App-Layer TLS (`[SHIPPED-BINARY]`, `[DISASSEMBLY-OBSERVED]`):**
   - `VCClient::ProcessClientIPv4()` (`0x42214242`) is an **unimplemented stub returning `false`**.
   - `SDClient::QueryFonts()` (`0x94409441`) ignores local `fontconfig`/FreeType fonts and returns **one hardcoded UTF-16LE font string: `"Liberation Mono"`**.
   - `CTMFResourceManager::AddFont/RemoveFont` and `CTMFRender::Arc/ArcShort/ArcN/Circle` log `"not implemented"`.
   - **Zero OpenSSL linkage (`libssl`/`libcrypto` absent from all 4 `DT_NEEDED` tables)** despite placeholder opcodes (`SDV6_BLOCK_TYPE_ENCRYPT_PRINT_JOBS` `0x1f1221a1`). Confidentiality depends entirely on the enclosing RDP/ICA tunnel.

---

## 2. Shipped Archive Inventory, Build Toolchain & Dependency Matrix

- **Outer Container (`[SHIPPED-BINARY]`):** `ScrewDriversEndpoint_7.9.8.21387_Linux.tar.gz` — `13,362,463` bytes compressed, `46,100,480` bytes uncompressed tar stream (`7` archive entries / `6` extracted regular files), SHA-256 `600a99cba936eda38cab267cd249aa34d49e061e13f5d854a8b91b8510bc1fe8` (REA Evidence `ev_34bc8259cb34585c94863f94f99531c3f6f5ff2530a2dbb8ec5e1385e0257d28`, extraction `ev_b3631b31ddd66ca5faa381a0e94cf9e43fc3a917ccabd647cc09472d759224cd`).

| File | Size (B) | SHA-256 / GNU Build-ID | Symbols / Exports | DWARF CUs | Target Install Path (`install.sh`) | Primary Role |
| :--- | ---: | :--- | :--- | ---: | :--- | :--- |
| **`libSDClientPlugin.so`** | `22,363,208` | SHA-256: `0c894a98a936b6b573e09bd583ff2f3fb784b64c3b56e3014b00f58f08b7807d`<br/>Build-ID: `0f5bdc180103b21fc78ab98b02f63f20c4cc518d` | `20,833` sym / `8,989` exp | `220` | `/opt/tricerat/lib/plugins/` | Core `SDClient` engine, TMF parser, Cairo PDF renderer, CUPS IPP submitter |
| **`libsdfreerdp-client.so`** | `8,235,912` | SHA-256: `bb0bf243e2a76bbcdc99db99898d8dbf0900ee8c077f42f83004fb0605afaafd`<br/>Build-ID: `ef4dc2b83bb52260887620cb2720b781bae06a06` | `13,496` sym / `8,420` exp | `72` | `/usr/lib/x86_64-linux-gnu/freerdp2/` | Native FreeRDP 2.x DVC plugin (`_wStream*` callback ABI) |
| **`libsdigelrdp-client.so`** | `8,235,776` | SHA-256: `0729bbf47108901e32642bcb5111f915173ec3fdf7a0c3898e9cc2060f2e6288`<br/>Build-ID: `f0ed1eedf79ad45b16327c843c6727becdda8159` | `13,494` sym / `8,420` exp | `72` | `/usr/lib/x86_64-linux-gnu/freerdp/` | IGEL / FreeRDP 1.x DVC plugin (`uint32_t, BYTE*` callback ABI) |
| **`libsdica64.so`** | `7,249,688` | SHA-256: `3d078533800acba64e08a2d7b500bf80a47ade45e0067054e3c42dd281ee760e`<br/>Build-ID: `e4ebd5a3b8e8664814da1d8707206b420f2ae0c6` | `11,645` sym / `8,601` exp | `11` | `/opt/Citrix/ICAClient/` | Citrix Workspace Linux ICA virtual driver (`module.ini`) |
| **`install.sh`** | — | Text script (`275` lines) | — | — | Not installed | Installer script |
| **`HowToInstallLinuxClient.md`** | — | Text doc (`51` lines) | — | — | Not installed | Install & logging quick-start |

### 2.1 Build Environment & Static vcpkg Dependency Graph (`[SHIPPED-BINARY]`)
- **Compiler & CI Lineage:** `.comment` sections (`libSDClientPlugin.so` @ `0xb63661`, `libsdfreerdp-client.so` @ `0x3e8ee0`) identify Ubuntu 22.04 build agents using **`GCC: (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0`** and **`Ubuntu clang version 17.0.6`** targeting **C++17**. Source prefixes point to an Azure DevOps / TFS build agent: `/home/tfsservice/myagent/_work/1/s/projects/...`.
- **Stranded Build-Machine `DT_RUNPATH`:** Every `.so` embeds `DT_RUNPATH = /home/tfsservice/myagent/_work/1/s/third-party/cups/cups`.
- **Statically Linked Libraries (from DWARF CUs & symbol tables):**
  - **Adapters (`freerdp`, `igel`, `ica64`):** `freerdp 2.9.0` / `winpr` (`61` CUs in FreeRDP adapters), `lz4 1.10.0` (`lz4.c`, `lz4hc.c`), `bzip2`, `zlib`, `toml++ v3` (`toml::v3::noex`), `g3log` (`8` CUs), `fmt 12.2.0`, `nanoid`, `utfcpp`, `HowardHinnant date`.
  - **`libSDClientPlugin.so` Adds:** **`cairo 1.18.4`** (`108` CUs including `cairo-pdf-surface.c`), **`pixman`** (`33` CUs), **`fontconfig`** (`27` CUs), **`freetype`** (`30` CUs), **`brotli`** (`12` CUs), and `libpng` (`hIST` / palette diagnostics in `.rodata`).
- **Dynamic Library Audit Quirks:** `libsdfreerdp-client.so` (`ev_d89c9a87b25d4f354d7bb1546b11e55147bd3c3d66bcc49906ca5c0e81d4691f`) lists `libcups.so.2` in `DT_NEEDED` with **0 imported CUPS symbols** (unused linker flag). All `25` actual `cups*` / `ipp*` imports reside inside `libSDClientPlugin.so` (`ev_56f48b10e30bb359c4684c2e451eff4206be5840a4ef5d246ae5aa69719f1cfc`). None of the four `.so` binaries import `libssl` or `libcrypto`.

*(Supporting REA Evidence IDs: `ev_f31a4a1228deb80c7a132b95c7e5c2d9e4636177b3ecef5b2d4e7cee3d0cbc1e`, `ev_1dc7c9b57cf68150c0a577d6d9c08c59d29a0bb262cd4830fce7a8de466f0397`, `ev_38ca6aa2e1aeed735901e6fec014f3498e8cf5bdf31b9ef93682ee931ea33d4e`, `ev_7a699fa7aad9b007687655a55d846f7bd80af73297e78fc44e9004cab643226a`, `ev_d9d01ec2ef351e39738fb800ac61aacd5174ce08dbb49f31b19a8ddcf2537c80`, `ev_2d4d00d5be9cc93ceea3fb313a16677f77e670742b491fa24c548b77d2f7939c`, `ev_65db742143e2a8cbaf4980c1c07af77052fd23087e9813acce3e839a7bfce9a8`, `ev_dae86f24cd19e1a3316abac4c65f0282d5470ac307b7e9e74c1cdc33765bcacd`, `ev_e304f318b0eb5996587b93b94f549c4011e58f07016b18c88985ad21b63ff418`, `ev_ef642a9e7ef6964a78e71c0a8715fade94182ab0785ea0be72181a32a5ab4d85`, `ev_55a97bea1098d5cb271674deab48a03861395ec4bf226a4ed819c136026bfe6f`.)*

---

## 3. Two-Tier Modular Architecture & Dynamic Plugin Loader

Tricerat decouples **channel transport + handshake + dynamic plugin versioning** (Layer 1 adapters) from **print execution** (Layer 2 `libSDClientPlugin.so`). Because the adapters statically link `tlib` and `sdlib::VCClient`, switching from FreeRDP to Citrix only swaps the outer channel callbacks while reusing the same `SCREW_BLOCK_1` packet parser and `dlopen()` loader.

```mermaid
flowchart LR
    subgraph ADAPTERS["Layer 1: Protocol Transport Adapters (Static tlib + sdlib::VCClient + ClientDownloadMgr)"]
        direction TB
        FRDP["libsdfreerdp-client.so (8.23 MB)<br/>FreeRDP 2.x DVC ABI (wStream*)<br/>Channels: 'SD4' (Ctrl) + 'SD4D' (Data)"]
        IGEL["libsdigelrdp-client.so (8.23 MB)<br/>IGEL / FreeRDP 1.x ABI (UINT32, BYTE*)<br/>Channels: 'SD4' (Ctrl) + 'SD4D' (Data)"]
        ICA["libsdica64.so (7.25 MB)<br/>Citrix ICA Virtual Driver<br/>Channels: 'SCREW04' (Ctrl) + 'SCREWD4' (Data)"]
    end

    subgraph CORE["Layer 2: Dynamically Loaded Print Core (/opt/tricerat/lib/plugins/)"]
        direction TB
        LOADER["ClientDllLoader::Load() -> dlopen()<br/>dlsym('CreateClient') / FreeClient"]
        SDC["SDClient (0x260 B)<br/>ProcessBlock -> StartDoc / Spool / EndDoc"]
        MGR["SDPrinterMgr / SDPrinter<br/>cupsGetDests2 + cupsCopyDestInfo + IPP"]
        TMF["CPrintJobTMF (64 KiB CBufferFile)<br/>CTMFDocParser ('triCeratTMF' / 'RUNE' Zlib|Bz2)"]
        PDF["CTMFRender + Cairo 1.18.4 PDF Surface<br/>cairo_pdf_surface_create_for_stream"]
        CUPS["libcups HTTP/IPP Stream<br/>cupsCreateDestJob -> cupsStartDestDocument -> _cairo_write_to_cups"]
        SDC --> MGR
        SDC --> TMF --> PDF --> CUPS
    end

    ADAPTERS -- "dlopen + CreateClient(IClient*, IClient**)" --> LOADER --> SDC
```

### 3.1 Adapter Startup & ABI Differences (`[DISASSEMBLY-OBSERVED]`)

| Adapter | Entrypoint | Exact Startup & Channel Registration Mechanics |
| :--- | :--- | :--- |
| **`libsdfreerdp-client.so`** | `DVCPluginEntry` (`0x16c990`) | Parses `/etc/opt/tricerat/sdclient.conf`, allocates `VCClient` (`0x1f8` B) and two `SDVirtualChannelFreeRDP` (`0x90` B each) named **`"SD4"`** and **`"SD4D"`**, attaches `_IWTSPlugin::{Initialize=0x16d7d0, Terminated=0x16deb0}`. `sd_plugin_initialize` (`ev_07c2d18f...`) logs `"Running as native FreeRDP client"`, tags both `_IWTSListenerCallback` structs (`sd_on_new_channel_connection`, magic `0xbeef` at `+0x20`), and registers listeners for **both** channels via `CreateListener` (returning `0x0a` if either fails). Uses FreeRDP 2.x `UINT OnDataReceived(..., _wStream*)` via `Stream_Pointer` / `Stream_GetRemainingLength`. |
| **`libsdigelrdp-client.so`** | `DVCPluginEntry` (`0x16c990`, `ev_21b4ba6e...`) | `compare_artifacts` (`ev_5a350c57bf6215c8ce82c1b31aa6e8cd8fd15caf8b1474cc3d31ea772ba81048`) and string-diff confirm nearly identical structure (`-136` B vs `libsdfreerdp-client.so`), logging **`"Running as IGEL client"`** and registering under `"sdclient"` with **legacy FreeRDP 1.x / IGEL ABI**: `int OnDataReceived(IWTSVirtualChannelCallback*, UINT32 cbSize, BYTE* pBuffer)` and `int` returns on `OnOpen`/`OnClose`. |
| **`libsdica64.so`** | `DriverOpen` (`0x1a03b0`, `ev_d0ddc55e...`) & `OpenClient` (`0x16ebd0`, `ev_9d947aef...`) | Citrix ICA C-SDK driver (`DriverOpen/Close/Info/Poll/QueryInformation/SetInformation/GetLastError`). `OpenClient` enforces `VCClient::IsCompatibleICA()` (`ev_aa39797c...`) and `VCClient::IsCompatibleICA_V4()` (`!(this->0x1e4 & 0x2)`, `ev_f6371cec...`). `DriverOpen` creates two `SDVirtualChannelICA6` instances (`0x108` B) and calls `OpenChannel` (`ev_ee6cef01...`) -> `VdCallWd(..., 6, ...)` for **`"SCREW04"`** (`g_pVC`) and **`"SCREWD4"`** (`g_pVCData`), attaches `ICADataArrival` hooks, and fires `VCClient::EventConnected()`. |

### 3.2 Dynamic Plugin Resolution & Version Negotiation (`[DISASSEMBLY-OBSERVED]`)
1. **Handshake (`VCClient::ProcessVersionInfo`, `0x211530`, `ev_fc6289b3...`):**
   - Expects incoming `SCREW_BLOCK_1` type `0x96800969` with total length **`0x24` (`36` bytes)**: `16B` header + `20B` version body (`+0x10` 2B signature -> set to `0x6969` on reply, `+0x12..+0x21` 4×`uint32_t` `tlib_ProductVersion`, `+0x22` 2B `CompatibilityFlags`).
   - If server version `< 7.2` (`major < 7 || (major == 7 && minor <= 1)`), Linux client **spoofs** reply version **`7.0.0.11111`** (`0x2b67`, `compatible = 1`) for legacy compatibility; otherwise sends local version with **`CompatibilityFlags = 3`** (dropping to `0` if `LoadPlugin` fails).
2. **Version Matching & Auto-Download (`ClientDownloadMgr::MatchVersion`, `0x1d71d0`, `ev_e20b0abb...`):**
   - Accepts exact version match OR server `major == 6`. Otherwise searches cached/downloaded versions (`FindPlugin`).
   - If no compatible local `.so` can load, intentionally overwrites client version fields (`+0x10..+0x1c`) with **`0xffff.0xffff.0xffff.0xffff` (`65535.65535.65535.65535`)** to coerce the server into initiating dynamic plugin delivery (`SDV4_BLOCK_TYPE_PLUGIN_FILE_DOWNLOAD` `0x1337f00d` -> `SDV4_BLOCK_TYPE_PLUGIN_LOAD` `0x13371dea`).
3. **`dlopen()` Instantiation (`ClientDllLoader`, `ev_f2ee6b2a...`, `ev_38b44525...`, `ev_501df38f...`):**
   - Loads `/opt/tricerat/lib/plugins/libSDClientPlugin.so` (or `.tricerat/plugins/`), looks up `dlsym("CreateClient")`, allocates `0x260` (`608`) bytes for `SDClient` (`0` = success, `1` = fail, `2` = badparam). Every subsequent incoming `SCREW_BLOCK_1` frame in `VCClient::ProcessBlock` (`0x210a90`) is forwarded to `m_pClient->ProcessBlock(pBlock)` first while holding `std::mutex` at `this+0x80`.

---

## 4. Dual-Channel Transport & `SCREW_BLOCK_1` Wire Specification

### 4.1 Outer `SCREW_BLOCK_1` Packet Framing (`[DISASSEMBLY-OBSERVED]`)
In `VCClient::DataQueued` (`0x210710`, `ev_d33b00e9...`), incoming virtual-channel bytes are accumulated in `tlib::CSimpleMemoryStream`. Parsing triggers once `stream.length >= 16` (`0x10`):

```
Offset   Size  Field        Value / Description
──────────────────────────────────────────────────────────────────────
+0x00     4B   Signature    0x43495245 ("ERIC" little-endian; SDV4_BLOCK_SIGNATURE)
+0x04     4B   BlockType    uint32_t opcode (see 94-opcode map in Section 4.3)
+0x08     4B   Flags/Resv   uint32_t (0 on Pong / Version packets)
+0x0C     4B   TotalSize    uint32_t total packet bytes (header 16B + payload [+ trailer])
──────────────────────────────────────────────────────────────────────
+0x10    var   Payload      Block-specific data (optional inner spool header)
[tail]   12B   ChunkFooter  Added by DataChunk::Finalize() (+0x00, +0x1c, +0x20 of DataChunk)
```

### 4.2 Two-Layer Compression Pipeline (`[DISASSEMBLY-OBSERVED]`)
Tricerat implements **two separate compression mechanisms** depending on packet scope:

| Layer | Function & Evidence | Header / Footer Format | Codec Enum | Adaptive Invariant |
| :--- | :--- | :--- | :--- | :--- |
| **Outer Chunk Layer** (`tlib::DataChunk<SCREW_BLOCK_1>`) | `Compress` (`0x291d80`, `ev_89877186...`), `DeCompress` (`0x292210`, `ev_cf31beae...`), `Finalize` (`0x2908c0`, `ev_2a50b388...`) | Appends `12` (`0x0c`) bytes after payload; updates `SCREW_BLOCK_1+0x0c` = `0x10 + payload_len + AddedChunkSize()` | `0` = None (`MemCopy`)<br/>`1` = **Bzip2** (`blockSize100k=9`, `workFactor=30`)<br/>`2` = **LZ4** (`LZ4_compress_default`)<br/>`3` = **LZ4 HC** (`LZ4_compress_HC`, level `0` default) | Checks `0 < compressed_size < uncompressed_size`; if compression expands data, reverts codec to `0` and falls back to `tlib::MemCopy`. |
| **Inner Spool Data** (`SDV4_BLOCK_TYPE_PORTDATA_COMPRESSED`) | `SDClient::Spool` (`0x1a09c0`, `ev_186d96a0...`), opcode `0xdaddee06` | `16`-byte header at `payload+0`:<br/>`+0x00`: data offset<br/>`+0x04`: compressed bytes<br/>`+0x08`: uncompressed bytes<br/>`+0x0C`: compression codec | `0` = No Decompression<br/>`1` = **LZ4** (`LZ4_decompress_safe`)<br/>Other = warn & spool raw | Uncompressed print chunks skip the `16`-byte header via opcode `0xdaddee05` (`PORTDATA`). |

### 4.3 Complete 94-Constant Wire Opcode Map (`GetScrewBlockTypeAsString`, `ev_6fd893d8...`, `[DISASSEMBLY-OBSERVED]`)

Extracting the switch table in `libsdfreerdp-client.so!_Z25GetScrewBlockTypeAsStringB5cxx11j` (`0x265090`) recovers every protocol identifier recognized by v7.9.8.21387. Functions verified with **active handlers** inside `VCClient::ProcessBlock` or `SDClient::ProcessBlock` are marked `[HANDLER]`:

| Opcode / Magic | Constant Name | Dispatched Handler / Status |
| :--- | :--- | :--- |
| `0x43495245` | `SDV4_BLOCK_SIGNATURE` (`"ERIC"`) | Packet framing signature checked on all blocks |
| `0x09119110` / `0x09119111` | `SDV4_BLOCK_TYPE_PING` / `_PONG` | `[HANDLER]` `VCClient::Pong` (`0x2113f0`) / `SDClient::Ping` |
| `0x09559550` | `SDV4_BLOCK_TYPE_ECHO` | `[HANDLER]` Emitted by `SDClient::SendEcho()` immediately after `EndDoc` |
| `0x96800968` / `0x96800969` | `SDV4_BLOCK_TYPE_VERSION_REQUEST` / `_VERSION` | `[HANDLER]` `VCClient::ProcessVersionInfo` (`0x24` B) & `SDClient::ProcessVersion` |
| `0x13370968` / `0x13371dea` / `0x1337f00d` | `SDV4_BLOCK_TYPE_PLUGIN_VERSION_INFO` / `_LOAD` / `_FILE_DOWNLOAD` | `[HANDLER]` `VCClient::ProcessPluginVersionInfo` / `ProcessLoadPlugin` / `ProcessFileDownload` |
| `0x42214242` / `0x42214243` | `SDV4_BLOCK_TYPE_CLIENT_IPV4_REQUEST` / `_CLIENT_IPV4` | `[STUB]` `VCClient::ProcessClientIPv4()` always returns `false` on Linux |
| `0x94409440`..`0x94409442` | `SDV4_BLOCK_TYPE_PRINTER_REQUEST` (`0x38`B) / `_FONT_REQUEST` / `_LANGID_REQUEST` | `[HANDLER]` `SDClient::QueryPrinters`, `QueryFonts` (hardcoded `"Liberation Mono"`), `QueryLangID` |
| `0x94409443`..`0x94409454` | `SDV4_BLOCK_TYPE_BANDWIDTH`, `QUERY_PRINTER`, `QUERY_STATUS`, `PRINTER_STATUS`, `QUERY_LIST`, `LISTSIZE`, `LISTPRINTER`, `QUERY_PRINTER_VERSION`, `QUERY_PRINTER_CACHE`, `QUERY_PRINTER_UI`, `GET_FILE`, `QUERY_DRIVER_INFO` | Defined in wire enum (`QueryThread` / UI / cache / bandwidth paths) |
| `0x09860986`..`0x09861002` | `SDV4_BLOCK_TYPE_PRINTER_INFOSIZE`, `PRINTER_INFO`, `FONT_INFOSIZE` (`0x09860988`), `FONT_INFO` (`0x09860989`), `LANGID_INFO`, `PRINTER_DEFAULT`, `PRINTER_REMOVE`, `PRINTER_UPDATE`, `PRINTER_UI_END`, `PRINTER_UI_FILE`, `START_UI`, `END_UI`, `UI_CALLAPI`, `UI_VERSIONCHECK`, `DRIVER_VERSION`, `DRIVER_INFO`, `PRINTER_UI_FILE_COMPRESSED` | Client->Server response & dynamic printer/UI updates (`0x09860988`/`0x09860989` sent by `SDClient::QueryFonts`) |
| `0x311e1978`..`0x311e1983` | `SDV4_BLOCK_TYPE_STARTDOCPORT_OLD`, `_405`, `_407`, `_40709`, `_408`, `_5` (`0x311e1983`) | `[HANDLER]` `0x311e1983` = UTF-16LE `STARTDOCPORT_5` -> `_SCREWDOC_START_5A` (`0xc0c` B) -> `SDClient::StartDoc` |
| `0x19780311` | `SDV4_BLOCK_TYPE_ENDDOCPORT` | `[HANDLER]` Converts job name UTF-16->8 (`0x108` B) -> `SDClient::EndDoc` + `SDClient::SendEcho` |
| `0xdaddee05` / `0xdaddee06` | `SDV4_BLOCK_TYPE_PORTDATA` / `_COMPRESSED` | `[HANDLER]` `SDClient::Spool(..., compressed=false|true)` -> `CPrintSpooler::SpoolJobData` |
| `0x35595500`..`0x35595505` | `SDV4_BLOCK_TYPE_LISTENID_PRINTER`, `_DEFAULT`, `_REMOVE`, `_UPDATE`, `_BANDWIDTH`, `_END` | Client query-thread state framing |
| `0x96896800`..`0x96896801` | `SDV4_BLOCK_TYPE_ENVIRONMENT_REQUEST` / `_ENVIRONMENT` | Session environment exchange |
| `0x1f1221a1` / `0x1f1221f1` | `SDV6_BLOCK_TYPE_ENCRYPT_PRINT_JOBS` / `SDV6_INSTANCE_TYPE_ENCRYPTED` | v6 encrypted print-job markers (`libssl` absent in shipped `.so`s) |
| `0x1f140001`, `0005`, `0007`, `00a0` | `PROXY_BLOCK_TYPE_REMOTE_PROXY_PHONE_HOME`, `_DESTINATION_SERVER_INFO`, `_REPLY`, `_DATA` | Multi-hop ScrewDrivers Proxy tunneling blocks |
| `0x00004334`..`0x0000face` | Legacy v2/v3 `SCREW_SIGNATURE_*` (`28` constants incl. `0x6969` `VERSION`, `0x4334` `DATA30_BMP`, `0x5050..0x5065` `DOC_*`) | Legacy protocol signatures (`0x6969` reused inside `VERSION` payload `+0x10`) |

---

## 5. Core Engine (`libSDClientPlugin.so`): Config, CUPS IPP & TMF->Cairo PDF Pipeline

### 5.1 Configuration & Logging Schema (`[DISASSEMBLY-OBSERVED]`, `[ARCHIVE-DOC]`)
Both `libsdfreerdp-client.so` (`_ZL10ReadConfigv`, `ev_3ca40ef0...`) and `libSDClientPlugin.so` (`SDClient::ReadConfig`, `ev_dc3a935e...`) parse **`/etc/opt/tricerat/sdclient.conf`** as TOML using **`toml::v3::noex::parse_file`**:
```toml
[log]
enable = false          # bool, default false
level  = "CRUCIAL"      # string, validated with is_in(): "CRUCIAL" | "OPTIONAL" | "USELESS" | "ALL"
```
*(Undocumented in `HowToInstallLinuxClient.md`, which omits `level` and prints `var/log/tricerat` without a leading `/`.)*

### 5.2 CUPS Queue Discovery & Attribute Query (`[DISASSEMBLY-OBSERVED]`)
- `SDPrinterMgr::SDPrinterMgr` (`0x1a4aa0`, `ev_c32de632...`) calls **`cupsGetDests2(NULL, &dests)`**.
- Queries `cupsGetOption("printer-type", ...)` and **filters out CUPS printer classes** (`atoi(val) & 2`).
- Instantiates `SDPrinter` (`0x1a8a90`), connects via `cupsConnectDest`, fetches IPP attributes via `cupsCopyDestInfo`, queries `cupsGetDestMediaDefault`, `cupsFindDestSupported("orientation-requested")`, `"sides"` (checks `"two-sided-long-edge"` / `"two-sided-short-edge"`), and `"printer-resolution"` via `ippGetResolution`. If `ippGetCount == 0`, silently defaults to **1 resolution @ `300x300 dpi` (`0x12c`)**.
- Skips any queue whose `+0x110` ready flag is `0` (`"Printer is not ready, not sending to server"`).

### 5.3 Print Job Spooling, TMF Parsing & Cairo PDF Rendering (`[DISASSEMBLY-OBSERVED]`)
1. **Job Start (`SDV4_BLOCK_TYPE_STARTDOCPORT_5` `0x311e1983` -> `SDClient_ProcessBlock.asm`, `ev_4185e56a...`):** Converts 4 UTF-16LE names via `utf8::utf16to8` + `tlibPRINT_ConvertDM408_Utf16to8` into `0xc0c`-byte `_SCREWDOC_START_5A` and opens `CPrintJobTMF` (`ev_e352bd5a...`), which creates a streaming **`CBufferFile`** (`0x10000` = `64 KiB` chunk buffer) to avoid holding entire spool files in heap RAM.
2. **TMF Stream Parsing (`CTMFDocParser::InputHeader` `ev_c38927c9...` & `OpenCommon` `ev_98f14818...`):**
   - Reads RUNE header: requires `type == 1`, UTF-16LE name `== "triCeratTMF"` (`0x8e0e6e`), signature `== 0x454e5552` (`"RUNE"`).
   - Inspects `uint16_t` compression flag at header offset `+0x28` (stored at `+0x21c`): `1` attaches `CStreamFilterZLIB` (level `9`), `2` attaches `CStreamFilterBZIP2`, else passes uncompressed bytes through `CStreamFilterChain`.
3. **CUPS IPP Options & Cairo PDF Surface (`CTMFRender::DocStart/PageStart/DocEnd`, `ev_f182317d...`, `ev_0e109384...`):**
   - Maps job metadata with **`cupsAddOption`** into IPP job options: `media-source` & `InputSlot`, `number-up`, `orientation-requested` (`"3"` Portrait / `"4"` Landscape), `print-color-mode` (`"color"`), `sides` (`"one-sided"` / `"two-sided-long-edge"` / `"two-sided-short-edge"`).
   - Opens job & document via **`cupsCreateDestJob`** -> **`cupsStartDestDocument`** (`last_document = 1`), then creates **`cairo_pdf_surface_create_for_stream(_cairo_write_to_cups, this, 0.0, 0.0)`** + **`cairo_create`**.
   - Per page (`PageStart`), resets CTM via `cairo_identity_matrix`, applies scale (`cairo_scale`), and sets dynamic physical PDF page points (`cairo_pdf_surface_set_size`).
   - On `DocEnd` (`0x1f3d70`), tears down `cairo_destroy` -> `cairo_surface_destroy` -> `cupsFinishDestDocument` -> `cupsCloseDestJob` -> `cupsFreeDestInfo` -> `httpClose`, followed by `SDClient::SendEcho()` (`0x09559550`).

---

## 6. Verified Linux Stubs & `install.sh` Bugs

| Category | Exact Binary / Script Location | Verified Behavior & Root Cause |
| :--- | :--- | :--- |
| **Hardcoded Font List** | `libSDClientPlugin.so!SDClient::QueryFonts()` (`0x1a0c30`, `ev_347b3720...`) | Ignores `fontconfig`/`freetype`; sends `0x09860988` then `0x09860989` with `count = 1`, **`"Liberation Mono"`** UTF-16LE (`0x8d5830`). |
| **Client IP Lookup Stub** | `libsdfreerdp-client.so!VCClient::ProcessClientIPv4()` (`0x212040`) | Returns `false` unconditionally; `0x42214242` (`CLIENT_IPV4_REQUEST`) cannot report endpoint IP on Linux. |
| **Missing Drawing / Font / Raw Paths** | `libSDClientPlugin.so` (`render_draw.cpp`, `TMF`, `spooler`) | `CTMFResourceManager::AddFont`/`RemoveFont`, `CTMFRender::Arc`/`ArcShort`/`ArcN`/`Circle`, `SendEscape`, `SendJobMessage`, `SPOOL_TYPE_PDF`, `SPOOL_TYPE_RAW` log `"not implemented"` or unsupported. |
| **Broken `-u` Flag in `install.sh`** | `install.sh` lines `188` vs `217` (`[ARCHIVE-DOC]`) | `Help()` prints `./install.sh -u` (`Uninstall`), but `getopts :hi:` rejects `-u` with `Error: Invalid option`. |
| **Config Wipe & Broken `chown`** | `install.sh` lines `27–29`, `71–73`, `243` | `remove_previous_version` runs `rm -rf /etc/opt/tricerat /var/log/tricerat`; `chown $USER:$USER` sets `root:root` when run under `sudo`; `printf "[log]\nenable=false" >> ...` lacks a trailing `\n`. |
| **Distro-Locked FreeRDP Path & Loop Bug** | `install.sh` lines `7`, `265–267` | Hardcodes `/usr/lib/x86_64-linux-gnu/freerdp2` (fails on FreeRDP 3 `/freerdp3/` and Fedora/RHEL `/usr/lib64/`); `"Installation complete..."` echoes inside the target loop. |

---

## 7. Reconciliation & Engineering Audit for Beneficial (`ScanPulse` v0.2 -> v0.3.0.0)

### 7.1 Evolution Across Beneficial's Three Uploaded Specifications (`[BENEFICIAL-ARCH]`, `[BENEFICIAL-V0.3-PLAN]`)
Comparing all three Beneficial documents alongside Tricerat `7.9.8.21387` clarifies both the target production path and why `v0.3.0.0` supersedes the earlier drafts:

| Dimension | Older KVM Draft (`Linux_VDI_Scanner_Redirection_Architecture.md`) | Direct TCP Proposal (`DIRECT_TCP_APPROACH.md`) | Current Planned Spec (`ScanPulse 0.3.0.0` over RDP) |
| :--- | :--- | :--- | :--- |
| **Topology** | Single physical Linux host + local KVM guest (`192.168.122.1:50051`) | Separate physical Base -> remote VDI (`xfreerdp :3389` -> `xrdp`), direct `VDI -> Base:7600` mTLS | **Separate physical Base -> remote VDI (`xfreerdp :3389` -> `xrdp`), in-band over RDP SVC `scanpls`** |
| **Transport** | gRPC over HTTP/2 + mTLS | `QSslSocket` / `QSslServer` mTLS on TCP `7600` | **`libxrdpapi.so` (`xrdp-chansrv`) <-> FreeRDP SVC `/vc:scanpls` (`libscanpls-client.so`) <-> UDS `agent.sock`** |
| **IP Lookup & Firewall** | Virtual NAT bridge IP | Requires `xrdp` Session IP Provider + inbound firewall `:7600` + non-NAT routing | **None (`0` open network ports, `0` certs/CA in prod, works across NAT/firewalls)** |
| **VDI Consumer** | Custom `libsane` backend for arbitrary Linux scan apps | `scanpulse-app` (Qt 6 UI) | `scanpulse-app` via abstract `Transport` (`RdpChannelTransport` default; `TlsTransport` dev-only) |
| **Base-Side Agent** | Out-of-process C++ gRPC service using `libsane` | `systemd` `ScanPulse Agent` running `scanimage` | `systemd` user socket (`scanpulse-agent.socket`) -> `scanpulse-client` (`SaneBackend` via `scanimage` / `FakeBackend`) |

### 7.2 Why `ScanPulse 0.3.0.0` Beats Tricerat's Binary Architecture (`[SHIPPED-BINARY]`, `[BENEFICIAL-V0.3-PLAN]`)
Our static binary RE of `ScrewDriversEndpoint_7.9.8.21387` directly validates five core architectural decisions in `ScanPulse 0.3.0.0`:

1. **Out-of-Process Daemon + Thin Plain-C Plugin (`D8`, `§5.4`–`§5.5`):** Tricerat statically links `8.23 MB` of `tlib` + `winpr` inside each FreeRDP `.so` and `dlopen`s `22.36 MB` `libSDClientPlugin.so` **in-process**. `ScanPulse 0.3.0.0` isolates scanning into `scanpulse-client` (`systemd --user` socket-activated via `$XDG_RUNTIME_DIR/scanpulse/agent.sock`, `0700`, `SO_PEERCRED`), keeping **`libscanpls-client.so`** as a pure-C framing/IPC bridge with zero Qt and zero SANE calls. A scanner hang/crash produces `AGENT_STATUS {"agent":"restarted"}` rather than crashing `xfreerdp`.
2. **Eliminates Tricerat's IP-Lookup & Firewall Trap:** On Linux, `VCClient::ProcessClientIPv4()` (`0x42214242`) is an unimplemented `return false` stub. By moving from port `7600` (`DIRECT_TCP_APPROACH.md`) to **`scanpls` over `xrdp-chansrv`**, `0.3.0.0` removes Base IP discovery, inbound firewall rules, NAT breakage, and shared-VDI cross-user authorization risks in one stroke (`chansrv` is session-scoped per logged-in user).
3. **Decoupled `libxrdpapi.so` Runtime Loading (`§5.1`, `D3`):** Loading `libxrdpapi.so` via `dlopen()` (with `WTSVirtualFileHandle` + `QSocketNotifier`) leaves `xrdp` source code completely untouched and avoids build-time dependency breakage.
4. **Explicit Channel-Missing Detection (`§8`):** Rather than failing silently like Tricerat stubs, `0.3.0.0`'s `HELLO`/`HELLO_ACK` handshake with a `10 s` timeout cleanly detects missing `/vc:scanpls` vs unreachable `scanpulse-client`.
5. **Clean Transport Abstraction (`§5.6`, `§10`):** Putting `RdpChannelTransport` and `TlsTransport` behind a single `Transport` interface preserves fast local TLS testing without polluting production UI or agent logic.

### 7.3 Binary-Grounded Audit: 5 Concrete Risks & Hardening Upgrades for `ScanPulse 0.3.0.0`
While `0.3.0.0` is architecturally sound, dissecting Tricerat `7.9.8.21387` exposes five low-level pitfalls that **Phase 0–7** of `ScanPulse 0.3.0.0` should address before freezing the wire/plugin implementation:

1. **Whole-Message `SCAN_RESULT` Buffering (`<= 256 MiB`) + Single `1600`-Byte SVC Head-of-Line (HoL) Blocking (`§5.4`, `§6 Step 8`, `§14`):**
   - **Tricerat Comparison:** Tricerat explicitly opens **two channels** (`SD4`+`SD4D` on RDP, `SCREW04`+`SCREWD4` on Citrix) and streams print jobs through **`64 KiB` (`0x10000`) `CBufferFile` chunks** so bulk payloads never starve `PING`/`CANCEL` or bloat process heap.
   - **Risk in `0.3.0.0`:** Currently `§5.4` & `§6` note that `libscanpls-client.so` **"collects complete messages"** up to `256 MiB` before writing over **one** SVC (`scanpls`) in `1600`-byte RDP chunks. A single 25 MB 600 DPI scan forces full payload buffering inside `xfreerdp`, gives no incremental progress until 100%, and blocks control replies behind 16,000+ queued `1600`-byte PDUs.
   - **Recommendation:** Split `SCAN_RESULT` (or `SCAN_CHUNK`) payloads into **bounded `16–64 KiB` framed chunks** (`seq`, `eof`, optional `sha256` at `eof`) with a **priority control send queue** inside `scanpls_core` / `RdpChannelTransport` so `HELLO`, `AGENT_STATUS`, and `SCAN_CANCEL` preempt image chunks immediately and memory inside `libscanpls-client.so` stays bounded. (In Phase 0/1, also benchmark whether target `xrdp` supports `[MS-RDPEDYC]` dynamic channel `WTS_CHANNEL_OPTION_DYNAMIC` alongside SVC.)
2. **Static Virtual Channel (`VirtualChannelEntryEx`) Fragment Reassembly & FreeRDP 2 vs 3 ABI (`§5.4`, `§11`, `§14`):**
   - **Tricerat Comparison:** `compare_artifacts` (`ev_5a350c57...`) proved Tricerat ships separate ~`8.23 MB` binaries (`libsdfreerdp-client.so` vs `libsdigelrdp-client.so`) just for callback signature drift, and `install.sh` hardcodes `/usr/lib/x86_64-linux-gnu/freerdp2`.
   - **Recommendation for `scanpls_freerdp.c`:** Explicitly verify `CHANNEL_FLAG_FIRST` / `MIDDLE` / `LAST` (`CHANNEL_FLAG_ONLY`) fragment reassembly and `totalLength` validation inside `CHANNEL_EVENT_DATA_RECEIVED`, discard partial SVC buffers on `CHANNEL_EVENT_DISCONNECTED` / `TERMINATED`, synchronize `pVirtualChannelWriteEx` buffers cleanly with the `scanpls_ipc_unix` poll thread across `CHANNEL_EVENT_WRITE_CANCELLED`, and detect `freerdp2` vs `freerdp3` plugin directories via **`pkg-config --variable=PLUGIN_PATH`** at build/package time instead of hardcoded paths.
3. **Slow `1600`-Byte SVC Throughput on 600 DPI Color Scans (`§14` Risk #3 -> Borrow Tricerat's `DataChunk` Rule):**
   - **Tricerat Comparison:** `tlib::DataChunk<SCREW_BLOCK_1>::Compress` supports fast **`LZ4`** / **`LZ4_HC`** with an automatic `if compressed < raw` fallback (`0x0` None) so pre-compressed payloads are never inflated.
   - **Recommendation for `SaneBackend`:** Because PNG `zlib` encoding is slow for high-resolution 600 DPI pages and noisy photo scans compress poorly, support **JPEG (`q=85–90`)** for color/photo presets AND benchmark **`LZ4`-compressed raw PNM/bitmap strips** vs PNG over `1600`-byte SVC chunks in Phase 1, keeping an adaptive `if compressed < raw` bypass flag per chunk.
4. **`xrdp-chansrv` + `libxrdpapi.so` Runtime Traps (`§5.1`, `§5.2`, `§14` Phase 0 Checks):**
   - Test how the exact VDI `xrdp` version enforces `[Channels]` allowlisting (`all=true` vs explicit `scanpls=true` — in hardened `xrdp` configs unlisted channels are denied).
   - Guard `XrdpChannelApi`'s **`QSocketNotifier`** carefully: drain `WTSVirtualChannelRead` cleanly until `EAGAIN`/would-block, disable `QSocketNotifier` immediately on EOF/`0`-byte return prior to `WTSVirtualChannelClose` (preventing 100% CPU busy-spin), and bound each `WTSVirtualChannelWrite` call (`<= 16–64 KiB`) to stay well under `xrdp-chansrv` IPC message size caps.
5. **Multi-Session Locking, Orphan `scanimage` Cleanup & Packaging Discipline (`§5.5`, `§14` Risk #5):**
   - Spawning `scanimage` per scan avoids `libsane`'s sticky post-EOF lock (`Part II §5.2`), **provided** `scanpulse-client` explicitly tracks the active `scanimage` PID per `Connection`/device and **terminates (`SIGTERM` -> `SIGKILL`) orphaned `scanimage` subprocesses immediately** if a session disconnects (`AGENT_STATUS` / `DISCONNECTED`) mid-scan. Otherwise a disconnected session leaves the USB device blocked for the user's second session (`§14`).
   - Cache `scanimage -L` cleanly (`ipp-usb`/`sane-airscan` coexistence), use Debian `.deb` `conffiles` for `/etc/scanpulse/` (never Tricerat `install.sh`'s `rm -rf`), and treat `getopts` & `$SUDO_USER` ownership rigorously in helper scripts.

---

## 8. Remaining Unexamined Scope (Required Before Claiming Scanner Parity)
To extend this static binary proof to Tricerat's **scanning** component and **Windows server** side, supply and inspect via REA:
- **`ScrewDriversScanning_*_Linux.tar.gz`** (`libvt2freerdp-client.so`, scanning plugin `.so`, `/etc/opt/tricerat/vt2client.conf` parser) -> verifies exact `vt2` DVC channel name, SANE option/lock lifetime, `sane_cancel()` behavior, and Linux image codec.
- **Windows Host/Client Binaries** (`ScrewDriversDrv.dll`, `sdrdp64.dll`, port monitor DLLs, TWAIN `.ds`) -> completes Windows wire framing and server-side TMF generation.
