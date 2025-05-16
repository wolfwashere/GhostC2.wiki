
# 👻 Payload Generator UI

The GhostC2 Payload Generator lets operators create polymorphic implants from a web-based interface. Payloads support runtime encryption, optional persistence, and compile-to-exe features for Windows delivery.

---

## ⚙️ Access

Navigate to:

```
/generate
```

You must be logged in as an authenticated operator.

---

## 🧪 Features

| Option              | Description                                                                          |
|---------------------|--------------------------------------------------------------------------------------|
| `Beacon URL`        | The endpoint the payload will beacon to (e.g., http://yourc2.com/beacon)            |
| `Result URL`        | The endpoint for sending execution results (e.g., http://yourc2.com/result)         |
| `Format`            | Choose output format: `.py`, `.exe`, `.bat`, `.ps1`                                 |
| `Obfuscate Strings` | Renames variables, scrambles identifiers (experimental)                             |
| `AES Encrypt`       | Encrypts beacon and result data using AES before transmission                      |
| `Add Persistence`   | Includes basic startup persistence stub (optional, in development)                 |

---

## 📦 Output

After generation:
- Payload is saved in `builds/` directory
- Browser auto-redirects to download the generated file

Example output:
```
ghost_payload_20250516_153412.py
```

---

## 🖥️ Notes

- `.exe` payloads are compiled with PyInstaller (`--onefile`, `--noconsole`)
- All payloads use a polymorphic template with randomized variable names per build
- You can trigger builds without leaving the GhostC2 dashboard

---

## 🔒 Security Notes

- Payloads are encrypted on-disk and in transit
- AES keys are embedded per-build (future: detached key exchange)
- Obfuscation is static for now; dynamic stub engine coming in v2

---

## 🛠️ Planned Features

- Real-time build log and status
- Icon injection and PE spoofing for EXEs
- Remote stager loader templates for `.bat` / `.ps1`
- Environment-aware evasion options

---

**Last Updated:** May 16, 2025
