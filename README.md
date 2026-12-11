# VDI Scanner & Print Redirection Research Portal

A structured, deduplicated, and navigable knowledge base covering **Tricerat ScrewDrivers Reverse Engineering**, **Windows-to-Windows & Universal VDI Scanner Redirection**, and **Linux VDI / ScanPulse Architecture**.

> **Live Website:** Open `index.html` (or visit the GitHub Pages site) for an interactive documentation portal with sidebar navigation, search, syntax highlighting, and Mermaid diagram rendering.

---

## Repository Structure

### 1. Tricerat Reverse Engineering (`docs/01-tricerat-reverse-engineering/`)
| # | Document | Description |
|---|----------|-------------|
| 01 | [Part I — Windows Reverse Engineering](docs/01-tricerat-reverse-engineering/01-windows-reverse-engineering.md) | Windows client/server print & scan architecture, virtual channels, port monitors, and drivers |
| 02 | [Part II — Linux Reverse Engineering](docs/01-tricerat-reverse-engineering/02-linux-reverse-engineering.md) | Linux FreeRDP/xrdp, CUPS, SANE, and `chansrv` integration |
| 03 | [Part III — Next-Gen Architecture](docs/01-tricerat-reverse-engineering/03-enhanced-nextgen-architecture.md) | Enhanced next-generation cross-platform print/scan redirection architecture |
| 04 | [Part IV — Verification & Lab Matrix](docs/01-tricerat-reverse-engineering/04-verification-and-lab-matrix.md) | Clean-room verification matrix and lab test scenarios |
| 05 | [Part V — Linux Binary RE & Beneficial Guide](docs/01-tricerat-reverse-engineering/05-tricerat-linux-binary-re-and-beneficial-guide.md) | Binary reverse engineering of `ScrewDriversEndpoint_7.9.8.21387_Linux.tar.gz` |
| 06 | [Tricerat Complete RE Report](docs/01-tricerat-reverse-engineering/06-tricerat-complete-reverse-engineering-report.md) | Consolidated executive & technical reverse engineering report |

### 2. Universal & Windows VDI Architecture (`docs/02-universal-and-windows-architecture/`)
| # | Document | Description |
|---|----------|-------------|
| 01 | [Universal Scanner Redirection Master Research](docs/02-universal-and-windows-architecture/01-universal-scanner-redirection-master-research.md) | Cross-platform scanner redirection protocols, codecs, and transport analysis |
| 02 | [Windows-to-Windows VDI Master Research](docs/02-universal-and-windows-architecture/02-windows-to-windows-vdi-master-research.md) | TWAIN/WIA redirection, RDP virtual channels, and Windows VDI internals |
| 03 | [Windows VDI Competitor Research](docs/02-universal-and-windows-architecture/03-windows-vdi-competitor-research.md) | Competitive landscape for Windows VDI scanner redirection |

### 3. Linux VDI & ScanPulse (`docs/03-linux-vdi-and-scanpulse/`)
| # | Document | Description |
|---|----------|-------------|
| 01 | [Linux Host to Linux VDI Overview](docs/03-linux-vdi-and-scanpulse/01-linux-vdi-overview.md) | High-level overview of Linux Host → Linux VDI scanner redirection |
| 02 | [Linux VDI Scanner Redirection Architecture](docs/03-linux-vdi-and-scanpulse/02-linux-vdi-scanner-redirection-architecture.md) | End-to-end Linux VDI scanner virtualization architecture |
| 03 | [Linux VDI Products & Tech Comparison](docs/03-linux-vdi-and-scanpulse/03-linux-vdi-products-comparison.md) | Comparison of Linux VDI scanner products and technologies |
| 04 | [Direct TCP Approach](docs/03-linux-vdi-and-scanpulse/04-direct-tcp-approach.md) | Out-of-band Direct TCP transport design (VDI → Base:7600) |
| 05 | [gRPC Scanner Redirection Approach](docs/03-linux-vdi-and-scanpulse/05-grpc-approach.md) | gRPC-based streaming transport for Linux scanner redirection |
| 06 | [ScanPulse Architecture](docs/03-linux-vdi-and-scanpulse/06-scanpulse-architecture.md) | ScanPulse system architecture and component design |
| 07 | [ScanPulse Complete Implementation Plan](docs/03-linux-vdi-and-scanpulse/07-scanpulse-complete-implementation-plan.md) | Full architecture, workflow, and implementation plan |
| 08 | [ScanPulse Test Plan](docs/03-linux-vdi-and-scanpulse/08-scanpulse-test-plan.md) | Comprehensive test plan and validation checklist |

### 4. Binary & Presentation Assets (`docs/assets/`)
- [01-windows-reverse-engineering.pdf](docs/assets/01-windows-reverse-engineering.pdf)
- [Linux_VDI_Scanner_Virtualization_Presentation.pptx](docs/assets/Linux_VDI_Scanner_Virtualization_Presentation.pptx)
