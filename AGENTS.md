# AGENTS.md

Build-stamping CLI. Per-repo `stampver.toml` selects `semver` / `semverrun` / `date`; auto-detects `pyproject.toml`, `package.json`, `manifest.json`, `Cargo.toml`, `build_info.py`, `index.html`, `build.gradle.kts`, `version.txt`.

## Commands

| Task | Command |
|---|---|
| CLI | `uv run stampver stamp [--stage] [--only-if-staged] [--force] [--json]` / `stampver check [--json]` |
| Test | `uv run pytest` (parallel via `pytest-xdist`: `-n auto --maxprocesses=4`) |
| Lint / Format | `uv run ruff check .` / `uv run ruff format` |

## Conventions

- Dogfooding: repo self-stamps; keep `.pre-commit-hooks.yaml`, `stampver.toml`, and self-stamping consistent.
- `.pre-commit-hooks.yaml`: `stampver` (stamps & stages; skips clean index) vs `stampver-check` (read-only drift check for CI).
- Formats: `date` (`2026.08.11-2057`), `semver` (`v0.18.0-2026.08.11-2057`), `semverrun` (+ CI run). Date strings are never parsed as SemVer.
- Locked legacy templates (`version.py`/`version.js`: `VERSION`/`COMMIT_HASH`/`BUILD_DATE`/`FULL_VERSION`): do not change without updating tests.
- 64-char build hash = SHA-256 HMAC(Version+Date+Commit+Salt); treat salt handling as security-sensitive.
- Tests run in parallel (`pytest-xdist` `-n auto --maxprocesses=4`); keep tests isolated via `tmp_path` and avoid artificial sleeps (`time.sleep`/`asyncio.sleep`) in unit tests.
