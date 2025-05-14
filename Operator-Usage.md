# 🎮 Operator Console & Usage

This page outlines how to log in, view active agents, send commands, and receive results using the GhostC2 web interface.

---

## 🔐 1. Login to the Dashboard

Navigate to:

```
http://your.server.ip:8080/login
```

Default credentials:

- **Username:** `admin`  
- **Password:** `ghostpass123`

> You can change these credentials in `server/app.py` under the `USER_CREDENTIALS` dictionary.

---

## 🖥️ 2. Dashboard Overview (`/`)

The main dashboard provides:

- A table of **recent beacons** (agent check-ins)
- A **task submission form**
- A list of **pending, dispatched, and completed tasks**

---

## ✍️ 3. Submitting a Task

1. In the dashboard, select the hostname of the agent
2. Type a shell command (e.g. `whoami`, `ipconfig`, `dir`)
3. Click **Submit**

The task will be:

- Saved in the database
- Picked up by the agent on its next beacon or WebSocket request
- Executed
- The result returned and stored

---

## 📟 4. Console View (`/console`)

This is a live terminal-style interface powered by WebSockets. It provides:

- A dropdown to select an agent
- A real-time command input field
- Instant output via WebSocket when the agent responds

You can:

- Type commands and press **Send**
- Watch the output stream live, just like a remote shell

---

## 🛠 Backend Process

Behind the scenes:

- Tasks are stored in SQLite (`tasks` table)
- Results are updated in-place when the agent responds
- Task statuses: `pending` → `dispatched` → `result`

---

## 🧪 Example Commands

Try the following to verify functionality:

```bash
whoami
hostname
ipconfig
netstat -an
```

---

## 🔄 Task Statuses

| Status      | Meaning                              |
|-------------|--------------------------------------|
| `pending`   | Task created, waiting to be picked up |
| `dispatched`| Agent received task, working on it    |
| `result`    | Output received and stored            |

---

## 💡 Tips

- Multiple agents can be handled at once
- Tasking is persistent across reboots (stored in SQLite)
- Console view is ideal for live interactions

---

## ⏭ Next

- [Deployment Tips](./Deployment-Tips)
- [Red Team Scenarios](./Red-Team-Scenarios)
