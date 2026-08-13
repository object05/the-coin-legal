# the-coin-legal

Published Terms of Service and Privacy Policy for the mobile app **"the coin"**, operated by DOSLA d.o.o. (Slovenia). Served via GitHub Pages: https://object05.github.io/the-coin-legal/

This repo exists separately from the app's main (private) source repo purely because GitHub Pages on the free plan can't serve a private repo — see that repo's `app/CLAUDE.md` for the full picture, including where these documents' source of truth is edited (`app/legal/*.md` there).

## Files

- `terms-of-service.md`, `privacy-policy.md` — the published documents.
- `version.json` — `{"version": "YYYY-MM-DD"}`. The app fetches this on every login-screen launch to decide whether to re-prompt a returning player for consent. **Bump this (and the "Effective date" in both docs) every time either document changes materially** — a stale version number here means updated terms silently apply to existing players without a fresh consent tap.
