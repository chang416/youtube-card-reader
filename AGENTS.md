# Notes for coding agents

- Backend: FastAPI in `backend/app`, tests in `backend/tests` (`python -m pytest -q tests`
  from `backend/`). Tests never touch the network or real API keys; keep it that way by
  injecting fakes.
- Frontend: React + Vite in `frontend/` (`npm ci && npm run build`).
- `backend/app/agents/cli.py` launches Codex CLI / Claude Code. Changes there must keep
  working on Windows (see `_WINDOWS_KEEP`) and must not forward `ANTHROPIC_*`,
  `OPENAI_*` or `CLAUDE_CODE_*` variables to the child process.
- Prompt bodies under `backend/app/prompts/` are intentionally written in Traditional
  Chinese and calibrated against real output. Do not translate or reformat them.
- Version: `frontend/package.json` and a `CHANGELOG.md` heading; the release workflow
  checks that the tag matches.
