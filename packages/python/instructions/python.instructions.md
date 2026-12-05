---
applyTo: "**/*.py"
---

# Python

- Target the Python version in `pyproject.toml`; don't use newer syntax.
- Type-hint public function signatures; skip hints where inference is obvious.
- Prefer stdlib over new dependencies: `pathlib` over `os.path`, `dataclasses`
  over hand-rolled classes, `functools.lru_cache` over custom memoization.
- Raise specific exceptions; never `except:` bare or `except Exception: pass`.
- Use f-strings, never `%` or `.format()`.
- Keep functions small and module-level; reach for a class only when there is
  state worth encapsulating.
- Tests are pytest style: plain `assert`, fixtures over setup methods,
  parametrize over copy-pasted cases.
