# 🧨 Red Team Scenarios

This page outlines example scenarios to practice using GhostC2 in realistic environments. Each exercise focuses on core offensive techniques: delivery, execution, persistence, and post-exploitation.

---

## 🎯 Scenario 1: Phishing with PowerShell Stager

**Objective:** Deliver GhostC2 using a malicious email attachment and establish persistent access.

### 🔹 Setup

- Host your compiled payload at:
  ```
  http://your.vps.ip/builds/ghost_payload.exe
  ```
- Edit `payload_stager.ps1` to match that URL.

### 🔹 Delivery

- Create a fake `.zip` with a `.lnk` or `.ps1` file inside.
- Use social engineering: e.g. "`Q4_Invoice_Review.zip`"

### 🔹 Execution

- User opens `.ps1` → downloads and runs GhostC2 agent

### 🔹 Persistence

- Chain the stager with:
  ```powershell
  reg add HKCU\...\Run /v ghostsvc /d "%APPDATA%\ghostsvc.exe"
  ```

---

## 🔐 Scenario 2: Internal Post-Ex & Pivot

**Objective:** Run GhostC2 on a compromised internal workstation and collect data or move laterally.

### 🔹 Setup

- Launch GhostC2 inside a Kali or VPS machine accessible from the internal lab.

### 🔹 Payload

- Use `generate_payload.py --exe` and transfer via reverse shell, USB, or file share

### 🔹 Execution

- Manually execute the payload or drop into Startup

### 🔹 Use Console

- Log into `/console`
- Run:
  - `whoami`
  - `ipconfig /all`
  - `dir C:\Users`
  - `netstat -an`

---

## 📄 Scenario 3: Red Team Lab (Multi-Stage Kill Chain)

**Objective:** Simulate a full engagement end-to-end.

### 🔹 Stage 1: Initial Access

- Use a macro-enabled Word doc or shortcut file
- Stager fetches GhostC2 `.exe` and runs it

### 🔹 Stage 2: Persistence

- Use Scheduled Task or Registry

### 🔹 Stage 3: Reconnaissance

- Dump user and system info:
  ```bash
  whoami /all
  net user
  net localgroup administrators
  systeminfo
  ```

### 🔹 Stage 4: Credential Access

- Dump memory (if tools allowed)
- Search for passwords in files:
  ```bash
  findstr /si password *.txt *.xml *.ini
  ```

### 🔹 Stage 5: Lateral Movement (Optional)

- Upload additional tooling
- Use shares or RDP if present

---

## 🧠 Operator Challenges

| Challenge                        | Goal                                         |
|----------------------------------|----------------------------------------------|
| Deliver payload with no AV alert | Modify stager name, use obfuscation          |
| Maintain persistence for 48h     | Test persistence via reboot/logoff           |
| Exfiltrate simulated secrets     | Dump files or command output via C2          |
| Stealth under detection tools    | Avoid triggering Defender, network IDS       |

---

## ⚠️ Legal Warning

These scenarios are for **educational and authorized use only**. Running GhostC2 in live environments without permission is illegal.

---

## 🔁 More Scenarios Coming Soon

- AV evasion techniques
- Multi-agent coordination
- Obfuscated PowerShell loaders
- Reverse proxying GhostC2 traffic via Tor

---

## ⏭ Explore More

- [Getting Started](./Getting-Started)
- [Payload Generation](./Payload-Generation)
- [Stagers](./Stagers)
