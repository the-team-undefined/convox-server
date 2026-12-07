# AGENTS.md

## Project (Frozen)

`chat-app-server` is the Express 5 + Socket.io 4 backend for ConvoX. **Read [docs/TIME-CAPSULE.md](docs/TIME-CAPSULE.md) first, and run `docs-time-capsule` revive mode before editing code.**

## Commands

```bash
npm run dev      # nodemon index.js (set PORT=5000 in .env; defaults to 3000)
npm start        # node index.js
node --check index.js
```

## Rules

- Update `openapi.yaml` and `docs/schema.md` in the same change as any route (`src/routes/`) or model (`src/models/`) edit.
- Never leak `JWT_SECRET`, OAuth secrets, `BREVO_API_KEY`, `R2_*`, `LIVEKIT_*`, or `OPENROUTER_API_KEY` outside `.env` / Heroku Config Vars; document names only in `.env.example`.
- Respect `BR-*` rules in `docs/glossary-and-rules.md` and `TD-003`..`TD-005` in `docs/tech-debt.md` (single-dyno Socket.io, Google DNS override in `src/utility/db.js`).
