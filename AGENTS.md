# AGENTS.md

Kindle Scribe live status dashboard driven over SSH from Windows, with offline KOReader fallback.

## Verify
- Run `node --check run.js agents.js extras.js` after edits.
- Preview locally with `npm run preview` (`node run.js --preview`).

## Repo invariants
- **Multi-account Windows coordination:** Only the active Windows session drives the Kindle; inactive sessions still update their local `playing-<user>.json` cache so music state carries across accounts.
- **Reachability & sleep safety:** Confirm SSH reachability before collecting data or rendering, and respect Kindle sleep/powerd state.
- **Repo hygiene:** Never commit runtime files (`panel*.log`, `panel*.pid`, `limits-cache*.json`, `playing-*.json`, `weather-cache.json`, `preview*.png`).
- **UI & design:** Follow [DESIGN.md](DESIGN.md) for typography, tabular metrics, layout alignment, and e-ink-friendly contrast.
- **Hidden spawns:** Spawn PowerShell/SSH child processes hidden (`windowsHide: true`).
- **Git & PRs:** Branch off `main`, open a PR, verify checks pass, and **always merge your PR** once ready—then sync local `main` and delete the merged branch. Never leave completed PRs sitting open unless asked.
