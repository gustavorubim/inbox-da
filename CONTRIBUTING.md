# Contributing

Use a topic branch for changes. Review [the project overview](README.md) and [the full guide](docs/user-and-developer-guide.md) first. Keep PRs focused, describe the problem and verification, and use synthetic fixtures only. Document changes to commands, dependencies, configuration or output contracts.

## Local checks

Run from the repository root. CI uses Python 3.12, avoids live provider credentials and uses the same scoped checks:

```bash
uv sync --locked --python 3.12
uv run --locked ruff format --check .
uv run --locked ruff check .
uv run --locked pytest --cov=src/inbox_da --cov-report=term-missing --cov-fail-under=90
```

Do not include secrets, actual inbox/financial records, confidential documents, generated private outputs or broad unrelated refactors. Report any skipped checks and why. Live-provider quality is separate from deterministic checks.

Confirm applicable reuse rights with the maintainer before submitting or redistributing code; no license is newly designated by this documentation.
