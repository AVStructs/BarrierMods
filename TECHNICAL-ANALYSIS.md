# Troubleshooting SSL/TLS Negotiation When Encryption Is Disabled
## Technical Analysis and Mitigation

**Document Version:** 1.0  
**Last Updated:** January 2026  
**Status:** Technical Reference

---

## Abstract

This document analyzes cases where Barrier attempts SSL/TLS negotiation despite encryption being disabled. The issue primarily affects heterogeneous environments combining x86_64 and ARM64 systems using OpenSSL 3.x. Diagnostic steps and deterministic mitigation strategies using direct daemon invocation are provided.

---

## Quick Resolution Summary

**If you just need to fix the issue:**

1. **Kill all Barrier processes** on both systems
2. **Use `barriers.exe` on Windows** with `--disable-crypto` flag
3. **Use `barrierc` on Linux** (not the `barrier` wrapper binary)
4. **Do not rely on GUI encryption settings** - use explicit command-line flags

See [Section 5: Mitigation Strategy](#5-mitigation-strategy) for detailed steps.

---

## 1. Introduction

Barrier is an open-source software implementation of KVM switching functionality, enabling keyboard, mouse, and clipboard sharing across multiple systems via network transport. The software provides optional SSL/TLS encryption with a GUI toggle mechanism for encryption control.

### 1.1 Problem Definition

In specific deployment scenarios, Barrier initiates SSL/TLS handshakes despite encryption being disabled through the graphical interface. This behavior results in connection failures, as client and server fail to establish compatible transport security states.

### 1.2 Affected Systems

The issue exhibits highest prevalence in the following configurations:

- **Windows 11 (x86_64) server** with ARM64 Linux clients
- **Raspberry Pi 4/5** systems running 64-bit operating systems
- **Linux distributions** utilizing OpenSSL 3.x (Debian testing, Kali Linux)
- **Mixed-architecture** network deployments

---

## 2. Symptomatology

### 2.1 Observable Failures

Systems experiencing this issue demonstrate one or more of the following behaviors:

**Connection Layer:**
- `failed to connect secure socket`
- `unexpected eof while reading`
- SSL handshake timeout

**Application Layer:**
- Certificate fingerprint verification prompts
- Client process suspended in "Starting" state
- Silent reconnection loops without state progression
- SSL/TLS protocol messages in debug output

### 2.2 Environmental Factors

The issue demonstrates correlation with:

- OpenSSL library version mismatches between client and server
- Architecture heterogeneity (x86_64 ↔ ARM64)
- Process state persistence across application restarts
- Wrapper binary execution versus direct daemon invocation

---

## 3. Technical Architecture

### 3.1 Binary Component Analysis

Barrier consists of multiple executable components with distinct responsibilities:

| Component | Platform | Role | Crypto Flag Handling |
|-----------|----------|------|---------------------|
| `barrier.exe` | Windows | GUI launcher | Non-authoritative |
| `barriers.exe` | Windows | Server daemon | Authoritative |
| `barrier` | Linux | Client wrapper | Inconsistent |
| `barrierc` | Linux | Client daemon | Deterministic |

### 3.2 Configuration Propagation Model

The GUI configuration interface writes settings to persistent storage but does not guarantee atomic propagation to runtime daemon processes. In affected environments, the following failure modes occur:

- **Flag Ignorance:** Wrapper binaries may not pass `--disable-crypto` to underlying daemons
- **State Persistence:** Cryptographic context from previous sessions remains active
- **Race Conditions:** Configuration updates occur asynchronously with process initialization
- **Default Behavior Override:** Compiled defaults supersede configuration file directives

---

## 4. Diagnostic Methodology

### 4.1 Process Identification

Verify which Barrier components are executing:

**Windows:**
```cmd
tasklist /FI "IMAGENAME eq barrier*"
```

**Linux:**
```bash
ps aux | grep -E 'barrier[sc]?$'
```

### 4.2 Log Analysis

Examine daemon output for encryption state indicators.

**Expected plaintext operation:**
```
[timestamp] INFO: encryption disabled
[timestamp] INFO: listening for clients on 0.0.0.0:24800
```

**Unintended SSL/TLS enforcement:**
```
[timestamp] INFO: OpenSSL 3.0.x initialized
[timestamp] WARNING: certificate fingerprint: [SHA256 hash]
[timestamp] ERROR: failed to connect secure socket
```

### 4.3 Process Termination Protocol

Complete process cleanup prior to configuration changes:

**Windows:**
```cmd
taskkill /IM barrier.exe /F
taskkill /IM barriers.exe /F
```

**Linux:**
```bash
killall -9 barrier barrierc barriers
```

Verify termination:
```bash
pgrep -f barrier
```

Expected output: none

---

## 5. Mitigation Strategy

### 5.1 Manual Configuration Approach

This methodology bypasses GUI-based configuration to establish deterministic encryption state.

#### 5.1.1 Server Configuration (Windows)

Create configuration file: `%LOCALAPPDATA%\Barrier\server.conf`

```
section: screens
    WIN-SERVER:
    LINUX-CLIENT:
end

section: links
    WIN-SERVER:
        right = LINUX-CLIENT
    LINUX-CLIENT:
        left = WIN-SERVER
end

section: options
    screenSaverSync = false
end
```

**Configuration Requirements:**
- Screen names must match exactly (case-sensitive)
- Client name must correspond to `--name` parameter
- Configuration file must use CRLF line endings on Windows

#### 5.1.2 Server Daemon Invocation

```cmd
cd "C:\Program Files\Barrier"
.\barriers.exe --disable-crypto --config "%LOCALAPPDATA%\Barrier\server.conf" --address 0.0.0.0:24800
```

**Parameters:**
- `--disable-crypto`: Explicit plaintext mode
- `--config`: Direct configuration file specification
- `--address`: Bind address and port (optional)

#### 5.1.3 Client Configuration (Linux)

Direct daemon invocation:
```bash
barrierc --disable-crypto --name LINUX-CLIENT <SERVER_IP>:24800
```

Debug mode for verification:
```bash
barrierc --debug INFO --no-daemon --disable-crypto --name LINUX-CLIENT <SERVER_IP>:24800
```

**Critical Implementation Note:** The `barrier` wrapper binary must not be used. Direct invocation of `barrierc` is required for deterministic crypto flag handling.

### 5.2 Initialization Sequence

1. Terminate all Barrier processes on both systems
2. Invoke `barriers.exe` with explicit `--disable-crypto` flag
3. Verify "encryption disabled" message in server output
4. Invoke `barrierc` with matching screen name
5. Verify connection establishment in both logs

---

## 6. Validation Protocol

### 6.1 Success Criteria

**Log Verification:**
```
[Server] encryption disabled
[Server] accepted client connection from <CLIENT_IP>
[Client] connected to server <SERVER_IP>:24800
```

**Functional Testing:**
- Mouse cursor transitions between screens
- Keyboard input functions on remote system
- Clipboard synchronization operational
- No certificate prompts displayed

### 6.2 Failure Indicators

**Connection Failures:**
```
failed to connect secure socket
SSL handshake error
certificate verification failed
```

**Behavioral Indicators:**
- Client remains in "Starting" state
- Repeated connection attempts without progression
- SSL/TLS messages in logs despite configuration

---

## 7. Security Considerations

### 7.1 Threat Model

Disabling encryption exposes the following attack vectors:

- Plaintext credential transmission (if authentication enabled)
- Keystroke interception via network sniffing
- Clipboard data exposure
- Mouse position and click event monitoring

### 7.2 Acceptable Use Cases

This configuration is appropriate only when:

- All systems operate on physically isolated networks
- Network infrastructure is under complete administrative control
- No sensitive data is transmitted via keyboard or clipboard
- SSL/TLS cannot be stabilized due to library incompatibilities

### 7.3 Risk Mitigation

If plaintext operation is required:

- Implement network-layer encryption (WireGuard, IPsec)
- Use VLAN isolation for KVM traffic
- Deploy network intrusion detection systems
- Restrict Barrier traffic to specific source/destination pairs via firewall rules

---

## 8. Scope and Limitations (Advanced Analysis)

### 8.1 Unaffected Configurations

This issue does not manifest in:

- Homogeneous x86_64 environments
- Systems with identical OpenSSL library versions
- Configurations where SSL/TLS operates as intended
- Single-architecture deployments

### 8.2 Alternative Solutions

For environments where plaintext operation is unacceptable:

- **Library Synchronization:** Install matching OpenSSL versions on all systems
- **Architecture Homogeneity:** Use consistent CPU architectures
- **Alternative Software:** Evaluate Synergy, Input-Leap, or hardware KVM switches
- **Containerization:** Deploy Barrier in containers with controlled library versions

---

## 9. Root Cause Analysis (Advanced)

### 9.1 Configuration Propagation Failure

The GUI writes configuration to persistent storage but does not enforce runtime state. Daemon processes may initialize with default or cached settings before configuration is applied.

### 9.2 Binary Hierarchy Issues

The wrapper binary (`barrier`) introduces an additional layer of indirection where command-line arguments may be transformed, ignored, or supplemented with default values before reaching the underlying daemon.

### 9.3 State Persistence

OpenSSL context initialization occurs during process startup and may persist across configuration changes. Some environments cache cryptographic state in memory structures that survive GUI-initiated restarts.

### 9.4 Architecture-Dependent Behavior

ARM64 systems with OpenSSL 3.x demonstrate higher failure rates, suggesting architecture-specific code paths or library behavior differences that affect SSL/TLS initialization logic.

---

## 10. Conclusions

In certain environments, GUI-based encryption configuration in Barrier may exhibit non-deterministic behavior in heterogeneous computing environments. Direct daemon invocation with explicit command-line flags provides a deterministic alternative that bypasses configuration propagation failures.

The `barriers.exe` and `barrierc` binary pair, when invoked with `--disable-crypto` flags and manual configuration files, eliminates the state ambiguity introduced by wrapper binaries and GUI-based configuration mechanisms.

Organizations deploying Barrier in mixed-architecture environments should implement direct daemon control for production use cases where reliable encryption state is required.

---

## References

- [Barrier GitHub Repository](https://github.com/debauchee/barrier)
- [OpenSSL 3.x Migration Guide](https://www.openssl.org/docs/man3.0/man7/migration_guide.html)
- Synergy Protocol Specification (original implementation)
