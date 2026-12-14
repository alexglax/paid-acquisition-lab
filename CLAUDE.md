# CLAUDE.md — paid-acquisition-lab

Rules for Claude Code in this repo. Personal instructions live in `CLAUDE.local.md` (not committed).

## Structure
- `audits/` — website tracking audits (tags, events, UTM/gclid capture, consent)
- `sql/` — SQL queries on ad-platform exports (DuckDB locally)
- `reports/` — generated reports
- `data/` — raw exports, local only (in `.gitignore`)
- `.claude/skills/` — reusable skills (e.g. `tracking-audit`, `weekly-report`)

## How to work
- Spec first, then build. Don't add features or "later" concerns that weren't asked for.
  Don't change things that weren't requested.
- Code, comments, docs, identifiers and commit messages in English.
- One logical change per commit, with a clear message.

## Data and secrets
- Secrets only via `.env` (in `.gitignore`) or environment variables. Never hardcode or commit tokens.
- Numbers must be verifiable against the source data. No unsupported assumptions; say when something
  is a guess.
- When pulling from APIs, fetch the maximum available history.
- Always keep explicit ownership in data (which account, which client). Never mix silently.
- Agents propose, a human approves: nothing changes in a live ad account without explicit OK.
