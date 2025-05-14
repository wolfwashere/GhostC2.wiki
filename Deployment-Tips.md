# 🌍 Deployment Tips

This page outlines how to safely and effectively deploy GhostC2 outside of localhost — either on a public server for red team ops or within an internal testing lab.

---

## ⚙️ VPS Setup (Recommended)

Use a Linux-based VPS (Ubuntu 22.04+ recommended) from providers like:

- DigitalOcean
- Linode
- Oracle Cloud (Free Tier)
- AWS Lightsail
- Vultr

---

### 🔧 Basic Setup

```bash
sudo apt update
sudo apt install -y git python3 python3-pip
git clone https://github.com/wolfwashere/GhostC2.git
cd GhostC2
pip3 install flask flask-login flask-socketio eventlet
```

---

### 🛠 Start the Server

```bash
cd server
python3 app.py
```

To keep it running:

```bash
tmux new -s ghostc2
# Run the server inside tmux, then press Ctrl+B, then D to detach
```

---

## 🌐 Exposing the Server

To receive agent callbacks from outside networks:

- Ensure ports `8080` or `80`/`443` are open
- Use a domain and HTTPS for stealthy traffic
- Run GhostC2 behind a **reverse proxy**

---

## 🔐 Optional: Reverse Proxy + HTTPS (Nginx)

Create `/etc/nginx/sites-available/ghostc2`:

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable the site and restart Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/ghostc2 /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

---

### 🌐 HTTPS with Let’s Encrypt

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

---

## 🔒 Hardening & Security

- Change `app.secret_key` in `server/app.py`
- Update default login credentials
- Run behind HTTPS only
- Block IPs using UFW or Fail2Ban
- Log all access and failed logins

---

## 🧪 Lab Testing

For internal lab testing (without internet):

- Run GhostC2 on a local Kali box or Linux VM
- Use a separate Windows VM as the victim
- Share host-only networking or NAT between them

---

## 📁 Hosting Payloads

Make sure your payload `.exe` files are accessible:

```bash
scp builds/ghost_payload.exe user@your.vps.ip:/var/www/html/builds/
```

Then reference them in your stagers:

```
http://your.vps.ip/builds/ghost_payload.exe
```

---

## 🧠 Naming Recommendations

- Rename payloads to things like:
  - `update.exe`
  - `svchost32.exe`
  - `runtime_broker.exe`
- Place them in:
  - `%APPDATA%\Microsoft\CLR`
  - `/home/user/.config/.svc/`

---

## ✅ Deployment Summary

| Component      | Purpose                       |
|----------------|-------------------------------|
| Flask Server   | Command queue + result viewer |
| Nginx Proxy    | Stealthy reverse proxy        |
| `.exe` Payload | Target agent running tasks    |
| Stager Scripts | Delivery loaders              |

---

## ⏭ Next

- [Red Team Scenarios](./Red-Team-Scenarios)
