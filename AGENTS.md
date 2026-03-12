# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Ouroboros is a self-modifying AI agent (v3.24.1) — a Python desktop application with a web UI. It is **not** a coding assistant; it's an autonomous AI agent that reads/rewrites its own source code and evolves autonomously. See `README.md` for full architecture and `docs/DEVELOPMENT.md` for coding standards.

### Running services

- **Server**: `python3 server.py` — Starlette + uvicorn on `http://127.0.0.1:8765`. Serves both the web UI and API. Without an `OPENROUTER_API_KEY`, the supervisor is not started but the UI still loads and is fully navigable.
- No database, Docker, or Node.js required. State is filesystem-based (`~/Ouroboros/data/`).

### Commands

| Task | Command |
|------|---------|
| Run tests | `python3 -m pytest tests/ -q --tb=short` (or `make test`) |
| Lint | `ruff check .` (config in `pyproject.toml`) |
| Start server | `python3 server.py` |
| Health check | `curl http://127.0.0.1:8765/api/health` |

### Gotchas

- Use `python3` not `python` — the VM does not have a `python` alias.
- pip installs go to `~/.local/bin` — ensure `PATH` includes `$HOME/.local/bin`.
- The server starts without an API key; the supervisor simply skips initialization. All UI pages remain functional for development/testing.
- Tests (298 total) are pure unit/smoke tests with no external service dependencies.
- Ruff reports ~200 pre-existing lint issues (mostly import ordering) — these are in the existing codebase.
