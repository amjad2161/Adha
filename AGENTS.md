# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

Single-package Vite + React SPA: **تحدي العيد** (Eid Challenge) — an Arabic RTL quiz app for Al-Raham Primary School. Quiz content is bundled locally in `src/data.ts`; no local backend or Docker services.

### Required service

| Service | Command | Port |
|---------|---------|------|
| Vite dev server | `npm run dev` | 3000 |

Firebase Auth/Firestore are optional hosted services (Google sign-in and cloud score sync). Core quiz, info, and badge flows work without signing in.

### Standard commands

See `package.json` scripts and `README.md`:

- Install: `npm install`
- Dev: `npm run dev` (binds `0.0.0.0:3000`)
- Lint: `npm run lint` (`tsc --noEmit`)
- Build: `npm run build`
- Preview prod build: `npm run preview`

There is no automated test suite in this repo.

### Non-obvious caveats

- `GEMINI_API_KEY` in `.env.example` / README is unused in `src/`; no `.env.local` is required for local dev.
- `express` and `server.js` references in `package.json` are legacy; no server file exists.
- Firebase config is committed in `firebase-applet-config.json`; Firestore rules are in `firestore.rules`.
- Vite HMR can be disabled via `DISABLE_HMR=true` (see `vite.config.ts`); useful when file watching causes flicker during agent edits.
- For long-running dev server work in Cloud Agent VMs, prefer a tmux session (e.g. `vite-dev-server`) over one-shot background shells.
