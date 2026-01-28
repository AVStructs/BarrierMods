# Barrier: Deterministic Plaintext Setup
## Windows 11 ↔ Kali Linux (Raspberry Pi 5)

A reproducible, GUI-independent configuration guide for Barrier keyboard/mouse sharing between Windows 11 and Kali Linux on Raspberry Pi 5. This documentation addresses persistent SSL/TLS issues where Barrier continues to request certificates even when SSL is disabled in the GUI.

**This is not user error. This is a tooling and abstraction problem.**

**Note:** This configuration represents an edge case (Windows 11 + Kali Linux on Raspberry Pi 5 + ARM64) that is not covered in Barrier's official documentation. The issues documented here are specific to this hardware/software combination and may not apply to other setups.

---

## Table of Contents

- [Why This Guide Exists](#why-this-guide-exists)
- [System Architecture Overview](#system-architecture-overview)
- [Prerequisites](#prerequisites)
- [Kali Linux / Raspberry Pi 5 Build Instructions](#kali-linux--raspberry-pi-5-build-instructions)
- [Windows Setup (Server)](#windows-setup-server)
- [Kali / Raspberry Pi 5 Setup (Client)](#kali--raspberry-pi-5-setup-client)
- [Starting the System](#starting-the-system)
- [Verification Checklist](#verification-checklist)
- [Troubleshooting](#troubleshooting)
- [Known Edge Cases Solved](#known-edge-cases-solved)
- [Security Considerations](#security-considerations)
- [Technical Details: Build Fixes](#technical-details-build-fixes)

---

## Why This Guide Exists

Barrier's GUI is not authoritative over runtime behavior. In mixed environments (Windows 11 + Kali Linux on Raspberry Pi 5 + ARM64), the following issues commonly occur:

- SSL fingerprints appear in logs even when SSL is disabled in the GUI
- Windows continues enforcing TLS internally despite GUI settings
- Kali attempts SSL handshakes despite `--disable-crypto` flag
- Connection errors such as:
  - `unexpected eof while reading`
  - `failed to connect secure socket`
  - Silent connection failures or infinite loops

**Root cause:** Hidden state inside the GUI wrapper and SSL persistence across restarts.

**Solution:** This guide bypasses the GUI at runtime entirely and enforces plaintext mode deterministically through explicit configuration and process control.

---

## System Architecture Overview

### Barrier Binary Components

| Binary | Purpose | Reliability |
|--------|---------|-------------|
| `barrier.exe` | Windows GUI + wrapper | Unreliable for crypto state |
| `barriers.exe` | Windows server binary | Authoritative |
| `barrier` | New wrapper client | Problematic on ARM/OpenSSL 3.x |
| `barrierc` | Legacy client binary | Respects `--disable-crypto` |

### Design Principle

**All state must be explicit, inspectable, and user-owned.**

No hidden GUI state. No implicit crypto. No ephemeral configurations.

---

## Prerequisites

### Windows 11

- Barrier installed (standard installation)
- Administrator access
- Known hostname (e.g., `windows-host`)
- Local network IP address (e.g., `192.168.1.100`)
- PowerShell access

### Kali Linux / Raspberry Pi 5

- Kali Linux installed on Raspberry Pi 5
- Root or sudo access
- Network connectivity to Windows host
- X11 session (not Wayland)
- Build tools: `cmake`, `make`, `g++`
- Required system libraries (see build instructions)

---

## Kali Linux / Raspberry Pi 5 Build Instructions

### Step 1: Verify X11 Session

Barrier requires X11, not Wayland. Verify your session type:

```bash
echo $XDG_SESSION_TYPE
```

Expected output: `x11`

If you see `wayland`, switch to an X11 session before proceeding.

### Step 2: Install System Dependencies

Install required packages for building Barrier:

```bash
sudo apt update
sudo apt install -y \
    build-essential \
    cmake \
    libcurl4-openssl-dev \
    libavahi-compat-libdnssd-dev \
    libssl-dev \
    libx11-dev \
    libxext-dev \
    libxinerama-dev \
    libxrandr-dev \
    libxtst-dev \
    libxi-dev \
    qtbase5-dev \
    qtbase5-dev-tools \
    qttools5-dev \
    qttools5-dev-tools
```

**Critical dependencies:**
- `libcurl4-openssl-dev` - Required for CMake configuration (CURL)
- `libavahi-compat-libdnssd-dev` - Zeroconf/Bonjour support
- `libssl-dev` - OpenSSL development headers

### Step 3: Clone Barrier Source

```bash
git clone https://github.com/debauchee/barrier.git
cd barrier
```

### Step 4: Build Barrier

Create build directory and configure:

```bash
mkdir build && cd build
cmake .. -DBARRIER_BUILD_TESTS=OFF
```

**Why `-DBARRIER_BUILD_TESTS=OFF`:** This avoids Flatpak sandboxing issues and reduces build time on Raspberry Pi 5.

Build with parallel compilation:

```bash
make -j$(nproc)
```

**Note:** The build may take 15-30 minutes on Raspberry Pi 5 depending on system load.

### Step 5: Verify Build Output

After successful compilation, verify binaries exist:

```bash
ls build/bin/
```

You must see:
- `barrier` - GUI wrapper (do not use for client)
- `barrierc` - Legacy client binary (use this)
- `barriers` - Server binary

### Step 6: Kill Stale Processes

Before testing, ensure no Barrier processes are running:

```bash
pkill -f barrier
pkill -f barrierc
```

This prevents "client stuck on Starting" errors from zombie processes.

---

## Windows Setup (Server)

### Step 1: Kill All Barrier Processes

Open PowerShell as Administrator:

```powershell
taskkill /IM barrier.exe /F
taskkill /IM barriers.exe /F
```

Verify nothing is running:

```powershell
Get-Process barrier* -ErrorAction SilentlyContinue
```

If any processes appear, repeat the kill command.

### Step 2: Verify Port Availability

Ensure port 24800 is not in use:

```powershell
netstat -ano | findstr :24800
```

If output appears, identify and kill the process using that port.

### Step 3: Create Manual Server Configuration

Create the configuration file:

```powershell
notepad $env:LOCALAPPDATA\Barrier\server.conf
```

Paste the following configuration (adjust names to match your hostnames):

```
section: screens
    windows-host:
    kali-client:
end

section: links
    windows-host:
        right = kali-client
    kali-client:
        left = windows-host
end
```

**Critical requirements:**
- Screen names are **case-sensitive**
- `windows-host` must match your Windows hostname exactly
- `kali-client` must match the client name you will use
- No trailing spaces or extra characters

Save and close the file.

### Step 4: Start the Windows Server (Plaintext Mode)

From PowerShell (Administrator), navigate to Barrier installation:

```powershell
cd "C:\Program Files\Barrier"
.\barriers.exe --disable-crypto --config "$env:LOCALAPPDATA\Barrier\server.conf"
```

**Expected output:**
- `encryption disabled`
- Client connection messages when client connects
- **No SSL/TLS references**

**Important:** Leave this PowerShell window open. Closing it will stop the server.

---

## Kali / Raspberry Pi 5 Setup (Client)

### Step 1: Determine Windows IP Address

On Windows, find your local IP:

```powershell
ipconfig | findstr IPv4
```

Note the IP address (e.g., `192.168.1.100`).

### Step 2: Start the Client (Plaintext Mode)

From your Barrier source directory (where you built it):

```bash
cd ~/barrier/build/bin
./barrierc --disable-crypto --name kali-client 192.168.1.100
```

**Replace `192.168.1.100` with your Windows IP address.**

**Critical:** Use `barrierc`, not `barrier`. The wrapper binary ignores `--disable-crypto` in some builds.

**Optional:** For detailed debugging:

```bash
./barrierc --debug INFO --disable-crypto --name kali-client 192.168.1.100:24800
```

### Step 3: Verify Connection

You should see connection messages in both:
- Windows server window (PowerShell)
- Kali client terminal

---

## Starting the System

**Order matters:**

1. Start Windows server first (`barriers.exe`)
2. Wait for server to initialize (see "encryption disabled" message)
3. Start Kali client (`barrierc`)
4. Move mouse toward the configured screen edge

**Expected behavior:**
- Mouse cursor transitions smoothly between screens
- Keyboard input works on both systems
- Clipboard sharing works

---

## Verification Checklist

### Success Indicators

- Mouse crosses screens correctly
- Keyboard input shared between systems
- Clipboard works (copy/paste)
- No SSL prompts or certificate requests
- No OpenSSL handshake logs
- Server logs show "encryption disabled"

### Failure Indicators (Must Not Appear)

- SSL fingerprint messages
- OpenSSL handshake attempts
- "secure socket" errors
- Certificate prompts
- "unexpected eof while reading"
- "failed to connect secure socket"
- Connection loops or silent failures

---

## Troubleshooting

### Problem: Client Shows "Starting" But Never Connects

**Solution:**
1. Kill all Barrier processes on both systems
2. Verify port 24800 is free on Windows
3. Check firewall rules (Windows Firewall may block port 24800)
4. Verify hostnames match exactly (case-sensitive)

### Problem: "Unknown screen name" Error

**Solution:**
- Screen names in `server.conf` must match:
  - Windows hostname (exactly as shown in `hostname` command)
  - Client `--name` parameter (exactly as specified)
- Check for trailing spaces or case mismatches

### Problem: Mouse Moves in Wrong Direction

**Solution:**
Edit `server.conf` and swap the link directions:

```
section: links
    windows-host:
        left = kali-client
    kali-client:
        right = windows-host
end
```

Restart both server and client.

### Problem: Build Fails with Missing Dependencies

**Solution:**
- Verify all packages from [Step 2](#step-2-install-system-dependencies) are installed
- Run `sudo apt update && sudo apt upgrade` before building
- Check CMake output for specific missing libraries

### Problem: Client Binary Not Found

**Solution:**
- Verify you're in the correct directory: `~/barrier/build/bin`
- Check build completed successfully: `ls build/bin/barrierc`
- If missing, rebuild from source

---

## Known Edge Cases Solved

| Edge Case | Root Cause | Resolution |
|-----------|------------|------------|
| SSL enabled despite GUI toggle | GUI state ≠ runtime behavior | Bypassed GUI entirely |
| Kali still requesting certs | Wrapper binary ignores flags | Used `barrierc` instead of `barrier` |
| `--disable-crypto` ignored | Binary selection issue | Forced plaintext on both binaries explicitly |
| "No configuration available" | GUI ephemeral configs | Manual server config created |
| "Unknown screen name" errors | Hostname mismatch | Matched hostnames exactly (case-sensitive) |
| Inverted screens | Physical ≠ logical mapping | Corrected link directions in config |
| Build fails on Raspberry Pi 5 ARM64 | Missing dependencies | Installed `libcurl` and `avahi-compat-libdns_sd` |
| Compile errors with `std::uint8_t` | GCC 15 compatibility on ARM64 | Switched to global `uint8_t` + explicit includes |

---

## Security Considerations

**This setup runs without encryption.**

This is intentional and acceptable when:
- Network is trusted (private LAN)
- Devices are on the same physical network segment
- Threat model excludes man-in-the-middle attacks
- No sensitive data is transmitted

**Philosophy:** A broken secure system is worse than an explicitly insecure one.

If encryption is required for your use case, Barrier in its current state may not be suitable. Consider alternative solutions or wait for Barrier to resolve SSL state management issues.

---

## Technical Details: Build Fixes

This section documents the specific code changes required to build Barrier on Kali Linux / Raspberry Pi 5 (ARM64) with GCC 15 and OpenSSL 3.x. These fixes address compatibility issues not documented in Barrier's official build instructions.

### C++ Type Compatibility Fixes

#### Problem: `std::uint8_t` Type Resolution Failures

**Error:**
```
error: 'uint8_t' is not a member of 'std'
error: template argument 1 is invalid
```

**Root Cause:** Barrier's codebase assumes `std::uint8_t` is always available, but GCC 15 + libstdc++ requires explicit `<cstdint>` includes and proper namespace handling.

**Solution:** Replaced `std::uint8_t` with global `uint8_t` in affected headers.

**Files Modified:**
- `src/lib/base/String.h`
- `src/lib/net/FingerprintData.h`

**Changes:**
```cpp
// Before
std::vector<std::uint8_t> from_hex(const std::string& data);

// After
#include <cstdint>
std::vector<uint8_t> from_hex(const std::string& data);
```

#### Problem: Missing `<cstdint>` Includes

**Error:**
```
'uint8_t' was not declared in this scope
```

**Solution:** Added explicit `#include <cstdint>` to all headers using `uint8_t`.

**Files Modified:**
- `src/lib/base/String.h`
- `src/lib/net/FingerprintData.h`

#### Problem: Corrupted Header Content

**Error:**
```
error: 'e' does not name a type
error: expected declaration before '}'
```

**Root Cause:** Stray text in `String.h` broke the AST.

**Solution:** Removed stray text and corrected unmatched closing braces.

### Build Configuration

**CMake flags used:**
```bash
cmake .. -DBARRIER_BUILD_TESTS=OFF
```

**Why:** Avoids Flatpak sandboxing issues on Kali and reduces build time.

**Build command:**
```bash
make -j$(nproc)
```

Uses all available CPU cores for parallel compilation.

### Warnings Ignored (Non-Blocking)

The following warnings are safe to ignore:
- OpenSSL deprecated API warnings (ABI-safe)
- Qt `endl` deprecation warnings (non-breaking)
- QLabel pixmap warnings (cosmetic)

These do not affect functionality.

---

## License

This documentation is provided as-is for educational and troubleshooting purposes. Barrier itself is licensed under GPL-2.0.

---

## Contributing

If you encounter additional edge cases or have improvements to this guide, please:
1. Document the specific symptoms
2. Identify the root cause
3. Provide a deterministic solution
4. Submit via issue or pull request

---

## References

- [Barrier GitHub Repository](https://github.com/debauchee/barrier)
- [Barrier Official Documentation](https://github.com/debauchee/barrier/wiki)
- [Technical Analysis: Forced SSL/TLS Negotiation](TECHNICAL-ANALYSIS.md) - Deep dive into root causes and architectural analysis

---

**Last Updated:** 2026

**Tested On:**
- Windows 11
- Kali Linux (Raspberry Pi 5, ARM64)
- Barrier (source build, latest main branch)
