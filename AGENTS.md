# Teardrop CLI agent rules

## Project
Python >= 3.11 CLI built with Typer and Rich, wrapping `teardrop-sdk`. Source lives in `src/teardrop_cli/`; command modules in `src/teardrop_cli/commands/` are registered by `cli.py`.

## Conventions
- Keep credential handling in `config.py`. Never log secrets, JWTs, or private keys.
- Surface actionable errors through the Rich helpers in `formatting.py`; use `typer.Exit(1)` for fatal CLI errors.
- Add tests under `tests/` for new command behavior and follow the existing fixture patterns.
- Update `README.md` and `docs/` when CLI behavior or flags change.
- Docs use plain punctuation (commas, colons, semicolons), not em dashes.

## Checks
- `ruff format src/ tests/`, then `ruff check src/ tests/`
- `pytest` (e2e tests are excluded by default; opt in per `tests/e2e/README.md`)

## OMP workflow
- Repo skills are tracked in `.github/skills/`: `deep-researcher`, `speedy-coder`, `ruthless-critic-verifier`. Load them with `skill://<name>`.
- Delegate read-only research to `scout`, implementation to `task`, and review to `reviewer` or `security-reviewer`.
- Skills use OMP frontmatter: `name`, `description`, and `metadata` as a YAML map. Do not reintroduce editor-specific fields such as `argument-hint` or `user-invocable`.
