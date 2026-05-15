# Bose SoundTouch Synology Port (Node.js)

This folder contains a **new Synology-ready port** of your XPages Bose SoundTouch app.

- Backend: Node.js + Express
- Frontend: static HTML/CSS/JS
- Storage: JSON file under `data/appState.json`
- Docker: included (`Dockerfile` + `docker-compose.yml`)

## Features included

- Save settings:
  - default host
  - speaker list (`Name=IP, Name=IP`)
  - timeout
- Station loading and selection
- Play selected station:
  - on one speaker
  - on all speakers
- Turn off:
  - one speaker
  - all speakers
- Now playing metadata parsing from Bose `/now_playing`
- Song history persistence with dedupe and cap

## Run locally (without Docker)

```bash
npm install
npm start
```

Open:

- `http://localhost:3000`

## Run with Docker (Synology-friendly)

```bash
docker compose up -d --build
```

Open:

- `http://<synology-ip>:3000`

## Synology deployment steps

1. Copy this folder (`synology-node-port`) to your Synology.
2. In Synology Container Manager, open the folder as a compose project.
3. Deploy `docker-compose.yml`.
4. Ensure NAS/container can reach Bose speakers on:
   - `http://<speaker-ip>:8090`
   - `http://<speaker-ip>:8091`
5. Open app and set:
   - `Default host`
   - `Speakers (Name=IP...)`

## Data persistence

State file:

- `data/appState.json`

This is bind-mounted by compose, so settings/stations/history survive restarts.

## API overview

- `GET /health`
- `GET /api/settings`
- `PUT /api/settings`
- `GET /api/stations?enabled=true`
- `PUT /api/stations`
- `POST /api/stations/select`
- `POST /api/play/one`
- `POST /api/play/all`
- `POST /api/power/off/one`
- `POST /api/power/off/all`
- `POST /api/now-playing`
- `GET /api/history`
- `DELETE /api/history`

## Notes

- UPNP playback requires `http://` stream URLs for best compatibility.
- This port is for same-LAN speaker control. Multi-home control requires an agent/VPN architecture.
