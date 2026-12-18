> **Paused prototype.** ApexWheel F1 is an experimental prototype and is not currently under active development. No APK or Windows binaries are distributed from this repository. The old v1.3.0 build (and earlier releases) has been removed.

# ⚡ The Portfolio — 2 flagships

Master plan & interview pitches: **[PROJECTS.md](PROJECTS.md)** · Every recurring error we ever
hit, hunted down and closed: **[FIXED.md](FIXED.md)**

## Start everything

- Windows: double-click **`start-all.bat`**
- Git Bash: `bash start-all.sh`

| Project | URL | Real right now? | One thing it needs from you |
|---|---|---|---|
> **LeadPilot was REMOVED at owner request** (moved to `_archive/leadpilot/`). ClipBlitz is the only active project.

| **LeadPilot 2.0** — WhatsApp AI lead automation + n8n | http://localhost:3002 | AI replies, scoring, CRM dashboard, drag & drop kanban, chat simulator ✅ | scan the QR (`npm start`) *or* connect n8n + Meta Cloud API (see `leadpilot/n8n/README.md`) for full production mode |
| **ClipBlitz 3.5.0** — AI shorts factory (ProX engine) | http://localhost:4301 | YouTube URL ingest, word-level STT, ProX factor scoring, Candidate Lab, custom cuts, caption burn ✅ | paste a YouTube link → done. OAuth keys (SETUP-YOUTUBE.md) unlock full auto-post |

**Ports 3000 and 8787 are intentionally left free** (unrelated apps occupy loopback 3000/3001 —
that's why LeadPilot is on 3002). ZERO and SiteForge were retired to `_archive/`.

## Keys (already wired)

- `leadpilot/.env` → `AI_BASE_URL=https://api.groq.com/openai/v1`, `AI_MODEL=openai/gpt-oss-120b`, `AI_API_KEY=gsk_…`
- `clipblitz/.env` → `CB_AI_BASE=https://api.groq.com/openai/v1`, `CB_AI_MODEL=openai/gpt-oss-120b`, `CB_AI_KEY=gsk_…`, `CB_STT_MODEL=whisper-large-v3-turbo`

Both files are gitignored — never commit them.

## Smoke tests

- `leadpilot: npm run smoke` (offline pipeline test)
- `clipblitz: python scripts/smoke.py` (offline e2e with mock STT)

## n8n automation (LeadPilot)

`leadpilot/n8n/` has two importable workflows (WhatsApp lead automation + daily hot-lead digest)
and a click-by-click setup guide: **[leadpilot/n8n/README.md](leadpilot/n8n/README.md)**.
