# BirthdayTwin 🎂

Find and connect with people who share your exact birthday. Chat, video call, and celebrate together.

## Features
- 🎂 Birthday twin matching (exact, same day/month, same month)
- 💬 Real-time chat — text, images, voice messages
- 📞 Audio & video calls (WebRTC + TURN relay)
- 👥 Friend requests & connections
- 📊 Birthday statistics & famous birthdays
- 🌍 Global user base with country stats
- 🔒 JWT auth, bcrypt passwords, rate limiting

---

## Production Deployment

### 1. Clone & configure
```bash
git clone https://github.com/Elite-Pulse/Birthdaytwin
cd birthdaytwin
cp .env.example .env
nano .env        # fill in ALL values
```

### 2. Setup TURN server (required for cross-network calls)
```bash
chmod +x setup-turn.sh
sudo ./setup-turn.sh
```

### 3. Build & start
```bash
docker compose up -d --build
```

### 4. Verify
```bash
docker compose ps          # all 4 services should be Up
curl http://localhost/api/health
```

---

## Services

| Service  | Port       | Description                        |
|----------|------------|------------------------------------|
| frontend | 80, 443    | React app served by Nginx          |
| backend  | 5000       | Node/Express API + Socket.IO       |
| db       | 5432       | PostgreSQL (internal only)         |
| coturn   | 3478, 5349 | STUN/TURN relay for WebRTC calls   |

---

## TURN Server Ports (open in firewall)

```bash
sudo ufw allow 3478/tcp    # STUN/TURN
sudo ufw allow 3478/udp
sudo ufw allow 5349/tcp    # TURNS (TLS)
sudo ufw allow 5349/udp
sudo ufw allow 49152:65535/udp  # Media relay
```

---

## Environment Variables

See `.env.example` for all required variables with descriptions.

**Key variables:**
- `DB_PASSWORD` — PostgreSQL password
- `JWT_SECRET` — Random 64-char string (generate: `node -e "console.log(require('crypto').randomBytes(48).toString('base64'))"`)
- `SMTP_USER` / `SMTP_PASS` — Gmail + App Password for password reset emails
- `TURN_URL` / `TURN_USER` / `TURN_PASS` — Your TURN server credentials

---

## Useful Commands

```bash
# View logs
docker compose logs -f backend
docker compose logs -f coturn

# Restart a service
docker compose restart backend

# Database shell
docker compose exec db psql -U btuser -d birthdaytwin

# Full rebuild
docker compose down && docker compose up -d --build
```
