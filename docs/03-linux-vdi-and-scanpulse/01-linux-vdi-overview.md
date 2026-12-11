# Linux Host → Linux VDI Scanner Redirection (gRPC Prototype)

**A runnable educational prototype for ONE physical Linux computer running a Linux virtual machine (VDI).** The USB scanner stays attached to the **Linux host**. The application in the **Linux guest** requests scanning over a VM-to-host TCP/IP connection using **gRPC + Protocol Buffers + HTTP/2**.

## What this code actually implements

- ✅ Real gRPC service (`ListScanners`, server-streaming `Scan`) and Protocol Buffers messages.
- ✅ Host-side **mock scanner** that produces a test PNG; test without physical hardware.
- ✅ Host-side **real SANE scanner** access via the installed `scanimage` command.
- ✅ Guest command-line agent that discovers devices and saves returned PNG files.
- ✅ A device lock, scanner ID validation, basic RPC errors, timeouts, and image-size limits.
- ✅ mTLS with example short-lived certificates for host↔VM connections.
- ✅ Four automated tests; no hypervisor or scanner needed for these.
- ❌ **Not yet implemented:** custom guest SANE backend, integration into Simple Scan, automatic host discovery, production PKI, ADF/duplex/multipage, per-VM authorization, production observability/reconnect, multiple scanner concurrency, and hypervisor installers.

The current prototype demonstrates **host agent → gRPC → guest CLI**, not full plug-and-play virtual scanner support in the guest. Do not claim a SANE-capable guest desktop application recognizes the scanner at this stage.

## Architecture

```text
ONE PHYSICAL COMPUTER
┌────────────────────────────────────────────────────────────┐
│ Linux HOST                                                 │
│ USB Scanner → SANE scanner backend → scanimage             │
│                         ↓                                  │
│                 Host Agent (Python)                        │
│                 gRPC Server / HTTP2                        │
│                         ⇅  TLS  ⇅                          │
│                 Virtual TCP/IP Network                     │
│                         ⇅                                  │
│    ┌─────────────────────────────────────────────────┐     │
│    │ Linux VDI GUEST                                 │     │
│    │ Guest Agent (Python CLI)                        │     │
│    │  - list scanners                                │     │
│    │  - request scan → receive PNG → save file       │     │
│    │ Future: custom SANE backend → normal Scan apps  │     │
│    └─────────────────────────────────────────────────┘     │
└────────────────────────────────────────────────────────────┘
```

Both agents must be installed in their respective OS. A VM **does not use 127.0.0.1 to reach the host**. In the commands below replace `192.168.122.1` with the virtual-network address of your Linux host, reachable from the guest. A VM-to-host IP connection does **not require internet connectivity**.

## Requirements

- Linux host, Linux VM/VDI with configured VM-to-host IP connectivity (KVM/QEMU, VirtualBox, VMware, etc.).
- Python 3.10+ and pip available on both systems.
- On the Linux host only, install SANE tools if using hardware: Ubuntu/Debian `sudo apt install sane-utils`.
- `openssl` on the host for demo certificate generation.

## Setup: on BOTH the host and VM

Copy this project folder to both systems; in each copy run:

```bash
cd linux-vdi-scanner-prototype
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For a prototype on a host where Python dependencies already exist, a venv is optional.

## A. Same-machine simulation (no VM/scanner needed)

Use **two terminal windows on one Linux system**, just to prove RPC works.

Terminal 1:

```bash
python -m scanner_rpc.host_agent --backend mock --bind 127.0.0.1:50051
```

Terminal 2:

```bash
python -m scanner_rpc.guest_agent list
python -m scanner_rpc.guest_agent scan --scanner-id mock:scanner0 --dpi 300 --output demo.png
```

Open `demo.png`; it is clearly marked **SIMULATED SCAN**. This local-only mode uses plaintext on loopback for testing and **must not** be exposed as a network service.

## B. Real Linux HOST ↔ Linux VM/VDI test (mTLS)

Assume the host's VM-facing IP is `192.168.122.1`. Verify the actual host address, the guest can reach it, and firewall allows TCP `50051` on that virtual interface.

**1. Generate short-lived demo certificates ON THE LINUX HOST:**

```bash
bash scripts/create_certs.sh 192.168.122.1
```

This creates `certs/ca.crt`, `certs/host.crt`, `certs/host.key`, `certs/guest.crt`, `certs/guest.key`, and private `certs/ca.key`. These are **demo certificates valid for 30 days**, not production credentials.

**2. On the Linux HOST, run the agent with mTLS:**

```bash
python -m scanner_rpc.host_agent --backend mock \
  --bind 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/host.crt --key certs/host.key
```

**3. Transfer only these files to the Linux GUEST** using an approved secure file transfer mechanism: `certs/ca.crt`, `certs/guest.crt`, `certs/guest.key`. **Never transfer `ca.key` or `host.key` into the guest.** Keep the guest private key restricted to the agent user.

**4. Inside the Linux GUEST:**

```bash
python -m scanner_rpc.guest_agent --target 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/guest.crt --key certs/guest.key list

python -m scanner_rpc.guest_agent --target 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/guest.crt --key certs/guest.key \
  scan --scanner-id mock:scanner0 --dpi 300 --mode Color --output guest-demo.png
```

Expect a scanner listed and `guest-demo.png` saved **inside the VM**.

**Note:** If your VM cannot reach the host at the specified IP, fix VM networking first. Typical failure causes are NAT/host-only adapter configuration and host firewall policy. Ensure the host certificate contains the **same IP in its SAN** as the one the guest dials.

## C. Use a REAL USB scanner (on the Linux HOST)

First check hardware support on the physical Linux host:

```bash
scanimage -L
scanimage --format=png --output-file local-test.png
```

The second command assumes the SANE default scanner is configured, and that the scanner supports the selected output format.

Restart host agent in SANE mode, using the same mTLS flags as above:

```bash
python -m scanner_rpc.host_agent --backend sane \
  --bind 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/host.crt --key certs/host.key
```

Inside the VM, run `list` (with mTLS flags) to get the **exact SANE device ID** and pass that ID to `scan --scanner-id 'DEVICE_ID'`. For example:

```bash
python -m scanner_rpc.guest_agent --target 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/guest.crt --key certs/guest.key list

python -m scanner_rpc.guest_agent --target 192.168.122.1:50051 \
  --ca certs/ca.crt --cert certs/guest.crt --key certs/guest.key \
  scan --scanner-id 'REPLACE_WITH_EXACT_ID' --dpi 300 --mode Color \
  --output real-scan.png
```

**Device-specific warning:** The prototype passes the `--resolution` and `--mode` options to `scanimage`. Some scanners use different option values or cannot output PNG through their installed SANE backend. In those cases, inspect `scanimage -d DEVICE_ID -A` on the host and adapt the agent. Present implementation is one-page, no ADF/duplex control.

## Tests

```bash
python -m unittest discover -s tests -v
```

No physical scanner needed. Tests cover discovery, stream-to-PNG, invalid DPI, and disallowing insecure remote IP connections.

## Source tree

```text
proto/scanner.proto             RPC message / service definitions
scanner_rpc/scanner_pb2.py      Protobuf bindings (self-contained descriptor form)
scanner_rpc/scanner_pb2_grpc.py Minimal generated-style gRPC stubs
scanner_rpc/host_agent.py       Host scanner service: SANE or mock
scanner_rpc/guest_agent.py      VM-side CLI: list and scan
scripts/create_certs.sh        OpenSSL demo PKI
scripts/run_demo.sh            Automated local mock demonstration
tests/test_demo.py             Unit/integration tests
docs/NEXT_STEPS.md              Next development milestones
```

The committed Protobuf bindings match `proto/scanner.proto` and run without the separate `grpcio-tools` code generation package. For a production project, install `grpcio-tools` and regenerate conventional bindings as part of the build pipeline (see [official gRPC Python quickstart](https://grpc.io/docs/languages/python/quickstart/)).

## Security scope and limitations

- Plaintext RPC is intentionally restricted to host **loopback** for local testing. Host-to-VM traffic must use mTLS.
- This demo CA trusts any client certificate it signs; there is **no per-VM/device authorization policy** yet. Do not use on a shared or hostile VM host.
- CA private key must stay private. Demo certificates are generated locally and expire in 30 days. Do not deploy these credentials to production.
- The host temporarily buffers one scanned page to a temporary file to enforce subprocess timeouts; it transfers data in streaming 64 KiB gRPC chunks afterward.
- `scanimage` operates the SANE scanner; this avoids pretending that the current prototype implements a scanner-specific low-level driver.
- No data collection or outbound internet calls are built into the prototype.

## Official references

- https://grpc.io/docs/languages/python/quickstart/
- https://grpc.io/docs/languages/python/basics/
- https://sane-project.gitlab.io/website/man/scanimage.1.html
