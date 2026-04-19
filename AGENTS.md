# Career-Ops for Codex

Codex is the primary supported agent workflow for this repo.

Read in this order:
- `docs/CODEX.md` for Codex setup and routing
- `CLAUDE.md` for the shared project playbook, data contract, onboarding flow, and mode behavior

Key points:
- Reuse the existing modes, scripts, templates, and tracker flow; do not create parallel logic.
- Store user-specific customization in `config/profile.yml`, `modes/_profile.md`, or `article-digest.md`; never in `modes/_shared.md`.
- Never submit an application on the user's behalf.

`CLAUDE.md` remains the legacy filename for the shared playbook so Claude-compatible clients can keep working.
