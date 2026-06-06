# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

Arabic RTL Eid/Hajj quiz SPA for **مدرسة رهام الابتدائية** (Al-Raham Primary School). Single-package React + Vite app; no monorepo, no backend server in-repo, no automated test suite.

### Required services

| Service | Purpose |
|---------|---------|
| **Vite dev server** (`npm run dev`, port **3000**) | Only local process needed for development and E2E |
| **Firebase Auth + Firestore** (hosted) | Optional for full auth/score-sync flow; quiz gameplay works without login |

### Standard commands (see `package.json`)

- **Install deps:** `npm install`
- **Dev:** `npm run dev` → http://localhost:3000
- **Lint:** `npm run lint` (`tsc --noEmit`)
- **Build:** `npm run build` → `dist/`
- **Preview prod build:** `npm run preview`

### Dev server startup

Use a tmux-backed session for long-running dev:

```bash
SESSION_NAME="vite-dev-server"
tmux -f /exec-daemon/tmux.portal.conf has-session -t "=$SESSION_NAME" 2>/dev/null \
  || tmux -f /exec-daemon/tmux.portal.conf new-session -d -s "$SESSION_NAME" -c "/workspace" -- "${SHELL:-zsh}" -l
tmux -f /exec-daemon/tmux.portal.conf send-keys -t "$SESSION_NAME:0.0" 'cd /workspace && npm run dev' C-m
```

Verify with `curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/` (expect `200`).

### Environment variables

`.env.example` lists `GEMINI_API_KEY` and `APP_URL` for AI Studio scaffolding; current `src/` does not read them. Firebase client config is in `firebase-applet-config.json`.

### Hello-world / E2E without Google login

1. Open home page → click **"ابدأ التحدي والمرح!"**
2. Answer a multiple-choice question → score/timer UI updates
3. Session score is local unless user signs in with Google (requires live Firebase + browser OAuth)

### Gotchas

- **No unit/e2e tests in repo** — use `npm run lint` plus manual or Playwright browser checks.
- **Firebase Google sign-in** cannot be fully automated in headless CI without real credentials/OAuth; test quiz flow without login first.
- **Question history** persists in browser `localStorage` key `al_raham_asked_questions`.
