# Replacing Localhost in GhostC2

GhostC2 uses `localhost` in various places for default communication between the operator panel, payloads, and C2 server. When deploying GhostC2 outside of a local environment (e.g. over a VPS or LAN), you **must replace `localhost`** with your actual IP address or domain.

---

## 🔍 Where `localhost` Appears

### 1. `generate.html`

**File**: `templates/generate.html`  
**Fields to Update**:
- `C2 Beacon URL`: `http://localhost:8080/beacon`
- `Result URL`: `http://localhost:8080/result`

> ✅ These fields are pre-filled in the UI but can be changed manually when generating a payload.

---

### 2. `generate_payload.py`

**File**: `tools/generate_payload.py`  
**Default Usage**: If not overridden, payloads may be manually configured to use localhost C2 URLs.

**What to change**:
- When testing on remote targets, always pass `--c2 http://<your-ip>:8080/beacon`
- Likewise, set `--result http://<your-ip>:8080/result`

---

### 3. Flask Server Bind

**File**: `server/app.py`  
**Line**:
```python
socketio.run(app, host='0.0.0.0', port=8080)
```

> This ensures GhostC2 listens on all interfaces — no changes needed here unless you're binding to a specific IP.

---

## 🛠️ How to Replace

When deploying GhostC2 on a VPS or another machine, replace all `localhost` values with your server's IP address or domain name. Example:

```text
localhost → 192.168.1.15
localhost → c2.yourdomain.com
```

You can also set up a reverse proxy (e.g. Nginx) and serve GhostC2 over HTTPS on a custom domain.

---

## 🧪 Tips

- Always test the connection from a remote machine before deploying payloads.
- Run `curl http://<your-ip>:8080` from another device to verify connectivity.
- Make sure firewall rules allow inbound TCP connections on port `8080`.

---

## 📁 Related Files

| File | Context |
|------|---------|
| `generate.html` | UI default fields |
| `generate_payload.py` | Payload CLI generation |
| `app.py` | Server binding |
| `config.json` (optional) | Use for storing persistent C2 settings |

---

Stay stealthy. Replace `localhost` before deploying outside your test box.
