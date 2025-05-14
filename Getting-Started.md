# 🚀 Getting Started with GhostC2

This guide walks you through installing and launching GhostC2 on your own system or VPS.

---

## ⚙️ Requirements

- Python 3.8+
- `pip` (Python package manager)
- Git
- (Optional) A VPS or Linux host for real-world deployment

---

## 🔧 1. Clone the Repository

```bash
git clone https://github.com/wolfwashere/GhostC2.git
cd GhostC2
```

---

## 🧱 2. Install Dependencies

Install Python libraries:

```bash
pip install flask flask-login flask-socketio eventlet
```

---

## 🖥️ 3. Run the C2 Server

Navigate to the server folder and launch the backend:

```bash
cd server
python3 app.py
```

The server will start on:

```
http://localhost:8080
```

---

## 🔐 4. Log Into the Web Dashboard

Navigate to:

```
http://localhost:8080/login
```

Default credentials:

- **Username:** `admin`  
- **Password:** `ghostpass123`

You can change these in `server/app.py` inside the `USER_CREDENTIALS` dictionary.

---

## 🌐 5. Public Deployment (Optional)

To expose your C2 to the internet:

1. Deploy on a VPS (e.g., DigitalOcean, AWS, Oracle)
2. Install Nginx and use it as a reverse proxy
3. (Optional) Add TLS with Let’s Encrypt
4. Make sure ports `80`, `443`, or `8080` are open

---

## 📦 What’s Next?

- [Payload Generation](./Payload-Generation)
- [Stagers](./Stagers)
- [Persistence Techniques](./Persistence)
- [Operator Console](./Operator-Usage)

---

> ⚠️ This framework is for **educational and authorized red team use only**. Unauthorized deployment is illegal and unethical.
