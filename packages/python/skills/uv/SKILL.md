---
name: uv
description: Manage Python environments, dependencies, and scripts with uv instead of pip/venv/poetry. Use for any Python dependency, environment, or packaging task.
---

# uv

This project manages Python with [uv](https://docs.astral.sh/uv/). Never call
pip, pip-tools, poetry, or `python -m venv` directly.

- Add a dependency: `uv add <pkg>` (dev-only: `uv add --dev <pkg>`). This
  updates `pyproject.toml` and `uv.lock` together — never edit the lock by hand.
- Remove: `uv remove <pkg>`.
- Run anything in the project env: `uv run <cmd>` (e.g. `uv run pytest`).
  There is no need to activate a venv first.
- Sync an environment to the lockfile: `uv sync`.
- One-off tools: `uvx <tool>` (e.g. `uvx ruff check .`).
- Pin the interpreter with `uv python pin <version>`; it lands in
  `.python-version`.
- Standalone scripts get inline metadata: `uv add --script script.py <pkg>`,
  then `uv run script.py`.

If `uv.lock` and `pyproject.toml` disagree, `uv sync` is the fix, not manual
edits.
