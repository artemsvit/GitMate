# Git Mate — agent guide

Git Mate (formerly Gitler; the folder keeps the old name) is a local Git client for macOS on Apple Silicon, built with Electron, a TypeScript server, and a Vite client. It has an on-device AI copilot (Qwen models, or LM Studio / Ollama). Public repository `artemsvit/GitMate`, MIT. Ships as a notarized DMG on GitHub Releases with electron-updater.

## Project map

- `src/`: Vite client. `server/`: TypeScript API (`server/main.ts`, bundled to `server/index.cjs`). `electron/`: main process (`userData.cjs` migrations).
- `tests/*.test.ts`: tests (`tsx --test`). `scripts/`: release helpers (`sync-version.cjs`, `notarize-app.cjs`, `finalize-release.cjs`, `verify-package.cjs`).
- `electron-builder.yml`, `build/` (icons, entitlements). `landing/`: website `gitmate.artsvit.com` (Cloudflare, deployed by hand).
- `.github/workflows/`: `check.yml`, `release.yml` (on `v*` tags or manual), `secret-scan.yml` (Gitleaks).
- Docs: `README.md`, `docs/GUIDE.md`, `RELEASE_STRATEGY.md`, `SECRETS_TEMPLATE.md`.

## Commands

| Task | Command |
| --- | --- |
| Dev (API + web) | `npm run dev` (web on port 3000) |
| Checks | `npm run check` (typecheck + tests) |
| Build | `npm run build` |
| Desktop app from source | `npm run dev:desktop` |
| Local DMG | `npm run dist:mac` |

## Rules

- Local dev and test runs must use a scratch `GITMATE_CONFIG_DIR` and `--user-data-dir`. Otherwise they move or create the user's real data and SSH keys.
- Test fixtures create bare remotes with `git init --bare -b main`. CI runners default to `master`.
- Copilot may read repository context. It must never edit files, run commands, commit, or push.
- A migration in `electron/userData.cjs` must check folder content, not existence. Electron creates the folder before `main.cjs` runs.
- Never commit release secrets. See `SECRETS_TEMPLATE.md`.
- A new tag creates a draft release. Publish only after the user approves.
- The DMG is notarized and stapled but not code-signed at the DMG level. That is by design.

## Verify before handoff

- `npm run check` and `npm run build`. Look at the changed UI in the desktop app or at `http://localhost:3000`.
- For startup migrations or the updater, use the `test-updater` skill. Unit tests do not cover them.

## Git and release

- Branch `master`. `origin` fetches from GitHub and pushes to both GitHub (`artemsvit/GitMate`) and the Gitea on the NAS (`artsvit/GitMate`, remote `gitea`). Push tags with `git push origin --tags`. Commit or push only when asked; after a push, check both with `git ls-remote github`-style checks on `origin` and `gitea`.
- Release with the `release` skill.

## Skills

- `release`: tag, CI build, verify the draft, publish, update the landing.
- `test-updater`: test the real electron-updater path and data migrations before publishing.
- `log-papercut`: record friction with docs, scripts, or skills in `.agents/papercuts.md`.

When the user gives a durable rule, add it to this file.
