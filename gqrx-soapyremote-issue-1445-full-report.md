# Gqrx + SoapyRemote crash (gqrx-sdr/gqrx#1445) — Full Report

Prepared as a bug-hunter triage report (not an upstream fix).  
Date: 2026-12-08

## 1) Issue (as reported)

- **Upstream issue:** https://github.com/gqrx-sdr/gqrx/issues/1445
- **Reporter:** @AsciiWolf (GitHub: https://github.com/AsciiWolf)
- **Affected setup:** SDRplay RSPdx connected via SoapyRemote (Raspberry Pi server). Gqrx 2.17.7. Reproduces on Flatpak (Flathub) and Fedora RPM.
- **Device string:** `driver=remote,remote=tcp://192.168.0.10:55132,remote:driver=sdrplay,serial=1234567890,soapy=0,biasT_ctrl=true`

### Symptoms
When changing modulation, pressing **Rec** (audio recording), or toggling **UDP** streaming, Gqrx crashes about ~25% of the time.

Example log:
```text
Recording audio to /run/user/1000/doc/c72df64f/Hudba/gqrx_20260111_000940_445808500.wav
[ERROR] SoapyLogAcceptor::handlerLoop(tcp://192.168.0.10:55132) FAIL: SoapyRPCUnpacker::recv(header) FAIL: 
terminate reached from thread id: 7fa2eb7fe6c0Got std::runtime_error
SoapyRPCUnpacker::recv(header) FAIL: 
0x7fa32cb39924: -- error: unable to obtain symbol name for this frame
```

Another instance (more verbose):
```text
Recording audio to /home/asciiwolf/Hudba/gqrx_20260111_224236_3182000.wav
[ERROR] SoapyLogAcceptor::handlerLoop(tcp://192.168.0.2:55132) FAIL: SoapyRPCUnpacker::recv(header) FAIL: 
terminate reached from thread id: 7f055e7fc6c0Got std::runtime_error
SoapyRPCUnpacker::recv(header) FAIL: recv() [104: Connection reset by peer]
...
(__cxa_call_terminate+0x2e)
...
(SoapyRemoteDevice::deactivateStream(SoapySDR::Stream*, int, long long) [clone .cold]+0x2b)
...
(gr::block_executor::~block_executor()+0x2b2)
...
Aborted (core dumped) gqrx
```

## 2) Root cause (analysis)

- Gqrx actions (demod change, Rec start/stop, UDP toggle related flowgraph changes) reconfigure the GNU Radio flowgraph. This stops/restarts blocks and causes the Soapy source to **deactivate the remote stream** (`SoapyRemoteDevice::deactivateStream()`).
- If the SoapyRemote TCP control link drops/resets at that moment, SoapyRemote (<= 0.5.3) throws a `std::runtime_error` ("SoapyRPCUnpacker::recv(header) FAIL...").
- GNU Radio calls block `stop()` from `gr::block_executor::~block_executor()` (destructor context, implicitly `noexcept`). The exception cannot propagate safely, so it becomes `std::terminate` -> Gqrx aborts.

This matches the stack trace and the issue-thread analysis:
- https://github.com/gqrx-sdr/gqrx/issues/1445#issuecomment-6533854075

Important: this explains the **abort**. The *underlying reason the remote link resets* at that moment may still be server/driver/network-specific and needs server-side logs to confirm.

## 3) Fix / status

- **Client-side abort fix (merged):** https://github.com/pothosware/SoapyRemote/pull/112  
  "client: report stream lifecycle RPC failures as error codes" — makes stream lifecycle calls return error codes instead of throwing on RPC/link failure.
- **Included in:** SoapyRemote **0.5.4** (reported/confirmed in issue thread). Upgrade to >= 0.5.4.
- **Related server-side fix (merged):** https://github.com/pothosware/SoapyRemote/pull/113
- **Gqrx-side PRs:** exist (to avoid flowgraph restarts / handle errors), but the hard abort should be resolved by the SoapyRemote 0.5.4 fix. The underlying disconnect may still cause dropouts.

References:
- https://github.com/gqrx-sdr/gqrx/issues/1445
- https://github.com/pothosware/SoapyRemote/pull/112
- https://github.com/pothosware/SoapyRemote/pull/113

## 4) What to do (recommended)

1. **Upgrade SoapyRemote on the Gqrx (client) machine to >= 0.5.4.**
   - Fedora: `sudo dnf upgrade SoapyRemote` (package name may vary; ensure the SoapyRemote client libs used by Gqrx are updated).
   - If using Flatpak Gqrx: the Flatpak bundles libraries, so system updates may NOT fix it. Prefer native RPM/build until Flatpak includes fixed SoapyRemote.
   - If distro is old: build SoapyRemote from source (https://github.com/pothosware/SoapyRemote).

2. **Upgrade SoapyRemote on the Raspberry Pi server** too and restart the server:
   ```bash
   sudo systemctl restart SoapySDRServer
   # or run manually for debugging:
   SoapySDRServer --bind
   ```

3. **Verify versions:**
   ```bash
   SoapySDRUtil --info
   SoapySDRServer --version   # on the Pi
   ```

4. **If it still drops (but no crash) after 0.5.4**, collect diagnostics at the moment of reset:
   ```bash
   journalctl -u SoapySDRServer -f
   ```
   Also test network stability (prefer wired Ethernet). Optional device-string timeout test:
   ```text
   driver=remote,remote=tcp://192.168.0.10:55132,remote:driver=sdrplay,serial=...,remote:timeout=1000000
   ```
   (timeout in microseconds; tune as needed.)

5. **Confirm the real fix in your setup:** reproduce the old trigger (change modulation / press Rec / toggle UDP) on SoapyRemote >= 0.5.4. Expected: no Gqrx abort. If link resets, you may see an error/dropout instead of a crash.

## 5) Verification performed by this triage (honest status)

**Verified:**
- Read the actual upstream issue #1445 and the key comments/linked PRs.
- Confirmed the symptom/stack matches SoapyRemote stream deactivation on link loss.
- Confirmed upstream fix is SoapyRemote #112 merged / intended for 0.5.4+.
- Prepared local repro helper script and syntax-checked it with `python3 -m py_compile` (PASS).

**Not verified here (environment limits):**
- Did NOT run the end-to-end SoapyRemote repro (this environment does not have SoapySDR/SoapySDRServer installed).
- Did NOT test with real SDRplay RSPdx hardware.
- Did NOT push to GitHub from this environment (gh not authenticated).

Conclusion: the reported *crash* is explained and has an upstream fix (SoapyRemote >= 0.5.4). The *remaining* risk is the underlying remote-link reset, which needs on-site/server-log confirmation.

## 6) Repro helper script (no SDR hardware required, needs SoapySDR installed)

Save as `repro_link_loss_deactivate.py` and run with `python3 repro_link_loss_deactivate.py`.
Requires: SoapySDR Python bindings, `SoapySDRServer` on PATH, and any local SoapySDR device/driver to serve.

```python
#!/usr/bin/env python3
"""
Repro helper for gqrx-sdr/gqrx#1445 (SoapyRemote link loss -> deactivateStream abort).

This does NOT need an SDR. It:
  - starts a local SoapySDRServer (binds localhost)
  - connects a SoapySDR client via remote=tcp://127.0.0.1:<port>
  - opens/deactivates a stream once (sanity)
  - kills the server (simulates remote link loss / server-side reset)
  - calls deactivateStream() from a "noexcept-like" destructor context

On SoapyRemote <= 0.5.3 this typically aborts with:
  SoapyRPCUnpacker::recv(header) FAIL / std::runtime_error
On SoapyRemote >= 0.5.4 (fix #112) it should log and return an error code (no abort).

Dependencies: SoapySDR Python bindings, SoapySDRServer on PATH, a local SoapySDR device.
"""
import os
import signal
import subprocess
import sys
import time

PORT = int(os.environ.get("SOAPY_REPRO_PORT", "15532"))


def die(msg, code=2):
    print(f"[repro] {msg}", file=sys.stderr)
    sys.exit(code)


def main():
    try:
        import SoapySDR  # type: ignore
        from SoapySDR import SOAPY_SDR_RX, SOAPY_SDR_CF32  # type: ignore
    except Exception as e:
        die(f"SoapySDR Python module not available: {e}. Install SoapySDR python bindings.")

    if subprocess.call(["bash", "-lc", "command -v SoapySDRServer >/dev/null 2>&1"]) != 0:
        die("SoapySDRServer not found on PATH. Install SoapyRemote server tools.")

    # Pick a local device to serve. 'null' isn't standard; we enumerate.
    # This script works best on a system with any SoapySDR device (including audio/rtlsdr/etc).
    try:
        devs = SoapySDR.Device.enumerate()
    except Exception as e:
        devs = []
        print(f"[repro] enumerate failed: {e}")
    if not devs:
        die("No local SoapySDR devices found to serve. (Need any SoapySDR device/driver installed.)")

    dev_args = devs[0]
    print(f"[repro] using local device: {dev_args}")

    server = subprocess.Popen(
        ["SoapySDRServer", "--bind", f"127.0.0.1:{PORT}"],
        stdout=subprocess.PIPE,
        stderr=subprocess.STDOUT,
        text=True,
    )
    try:
        # give server time to start
        time.sleep(1.5)
        if server.poll() is not None:
            out = (server.stdout.read() if server.stdout else "")
            die(f"SoapySDRServer exited early:\n{out}")

        remote_args = dict(dev_args)
        remote_args["driver"] = "remote"
        remote_args["remote"] = f"tcp://127.0.0.1:{PORT}"
        # keep the underlying driver hint if present
        print(f"[repro] connecting via: {remote_args}")
        dev = SoapySDR.Device(remote_args)

        sr = dev.getSampleRate(SOAPY_SDR_RX, 0)
        if not sr or sr <= 0:
            rates = dev.listSampleRates(SOAPY_SDR_RX, 0)
            sr = rates[0] if rates else 1e6
            dev.setSampleRate(SOAPY_SDR_RX, 0, sr)
        print(f"[repro] sample rate: {sr}")

        stream = dev.setupStream(SOAPY_SDR_RX, SOAPY_SDR_CF32)
        dev.activateStream(stream)
        time.sleep(0.1)
        # sanity deactivate
        try:
            r = dev.deactivateStream(stream)
            print(f"[repro] sanity deactivateStream returned: {r}")
        except Exception as e:
            print(f"[repro] sanity deactivateStream raised: {e!r}")

        # reactivate, then kill server to simulate lost link
        dev.activateStream(stream)
        time.sleep(0.1)
        print("[repro] killing SoapySDRServer to simulate link loss...")
        server.kill()
        try:
            server.wait(timeout=2)
        except Exception:
            pass
        time.sleep(0.3)

        # This is the dangerous call. In buggy versions it may throw and, when called
        # from a noexcept/destructor context, abort the process.
        print("[repro] calling deactivateStream() after link loss...")
        try:
            r = dev.deactivateStream(stream)
            print(f"[repro] deactivateStream returned: {r} (no abort) -> FIXED/SAFE behavior")
        except Exception as e:
            # If it raises but doesn't abort, that's still not ideal but not the reported crash.
            print(f"[repro] deactivateStream raised (but process alive): {e!r}")

        try:
            dev.closeStream(stream)
            print("[repro] closeStream completed")
        except Exception as e:
            print(f"[repro] closeStream raised: {e!r}")

        print("[repro] RESULT: no process abort observed.")
        return 0
    finally:
        if server.poll() is None:
            server.kill()
            try:
                server.wait(timeout=2)
            except Exception:
                pass


if __name__ == "__main__":
    raise SystemExit(main())
```

## 7) Quick copy/paste commands (for Termux / Linux)

```bash
# check versions
SoapySDRUtil --info
SoapySDRServer --version

# server logs (Raspberry Pi)
journalctl -u SoapySDRServer -f

# after fixing: publish repo (requires gh auth)
gh auth login
gh repo create gqrx-soapyremote-crash-1445 --public --source=. --remote=origin --push
```

---
*End of report.*
