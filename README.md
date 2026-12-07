# ConvoX Server

Backend REST API, Socket.io realtime server, and scheduled-message worker for ConvoX, built with Express 5, Mongoose 9, Redis 5, and LiveKit. This project was created for Programming Hero's End Game program and is currently **frozen** for handoff; read [docs/TIME-CAPSULE.md](docs/TIME-CAPSULE.md) before starting new work.

## Run locally

Prerequisites: Node.js `v22.23.1`, npm `10.9.8`, a reachable MongoDB database (`MONGODB_URI`), and Redis (`REDIS_URL`) for OTPs, presence, typing indicators, and scheduled messages.

```bash
cd chat-app-server
cp .env.example .env
# Set PORT=5000 (index.js defaults to 3000, which collides with Next.js)
npm ci
npm run dev
```

Verify with `curl -fsS http://localhost:5000/health`. You should see HTTP `200` with `"status": "ok"` and `"database": "Connected"`.

## Scripts

| Script | Command | What it does |
|---|---|---|
| `npm run dev` | `nodemon index.js` | Starts Express, Socket.io, and scheduler with auto-reload |
| `npm start` | `node index.js` | Starts production server |
| `npm test` | `echo "Error: no test specified" && exit 1` | Placeholder (no test suite exists) |

Syntax check `node --check index.js` passed on `2026-12-08`.

## Architecture and modules

| Area | Entry points | Responsibility |
|---|---|---|
| HTTP entry & health | `index.js` | Express middleware, CORS (`SITE_URL` + `localhost:3000`), `/health`, idempotent `migrateReputation()`, mounts all routers |
| REST API (20 route files) | `src/routes/` | Auth/OAuth, password reset, DMs/groups, pins, polls, read receipts, scheduling, workspaces, modules, social feed, notifications, user profiles, R2/ImgBB uploads, LiveKit calls |
| Realtime events (12 modules) | `src/socket/` | JWT socket auth (`handler.js`), presence, DMs/groups, typing, workspaces, modules, voice channels, feed, calls, Word Spy |
| Background scheduler | `src/utility/scheduler.js` | Polls Redis `sched:messages` every 2s with `lock:sched:{jobId}` to dispatch scheduled messages |
| Data models (12 schemas) | `src/models/` | `User`, `Conversation`, `Message`, `ScheduledMessage`, `Workspace`, `Module`, `ModuleMessage`, `Post`, `Comment`, `Notification`, `CallLog`, `WordSpyGame` |
| Middleware & config | `src/middleware/`, `src/config/` | JWT auth, group/workspace RBAC, Passport Google/GitHub OAuth, Redis client, Cloudflare R2 S3 client |

## Where things are

- [Time capsule](docs/TIME-CAPSULE.md): freeze record, exact lockfile versions, hosted accounts, and dated risks
- [OpenAPI spec](openapi.yaml): REST API contract across all route files
- [Database schema & ERD](docs/schema.md): entity relationships and state machines
- [Deployment & backups](docs/deployment.md): Vercel/Heroku deployment and `mongodump` instructions
- [Runbook](docs/runbooks/startup-and-realtime.md): startup, Redis, MongoDB DNS, and LiveKit recovery steps
- [AGENTS.md](AGENTS.md): instructions for AI coding agents

## Owner

Md. Rezaul Karim — repo owner (`https://github.com/the-team-undefined/convox-server`).
