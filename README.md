# DeepAgent Inbox Monitor

A local-first financial inbox research application for Oracle-backed email sources. It copies selected email rows and attachments into SQLite, parses supported files, extracts structured data, and records verification, review, traces and estimated model costs.

## Data flow

```mermaid
flowchart LR
    A[Oracle adapter] --> B[Local SQLite audit store]
    B --> C[Attachment parsing]
    C --> D[Extraction and verification]
    D --> E[Review and trace reports]
```

## Start with offline fixtures

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync --locked
uv run inbox-da --help
uv run pytest tests/test_cli.py::test_cli_init_sync_process_inspect_export
```

The last command uses a fake Oracle client and test fixtures to demonstrate routing, extraction and inspection without connecting to an actual inbox. It is an implementation check, not a live model-quality measurement.

For a local database skeleton only:

```bash
uv run inbox-da init-db
```

The [full operation guide](docs/user-and-developer-guide.md#command-map) covers Oracle configuration, sync, offline processing, watch, export and web monitoring. The live configuration and default model are separately documented; do not configure a real mail source or Gemini credentials merely to run this demo.

## Privacy and scope

Oracle is read-only on the source adapter; local processing and reviews are persisted in SQLite. Use synthetic data for development and obtain permission before ingesting real email or attachments. Live provider calls may send content outside the local machine; inspect and sanitize inputs and traces before sharing. Retain raw and reviewed evidence separately. Never publish credentials, actual mail data, attachments or traces.

See [portability](PORTABILITY.md), the [technical and operator guide](docs/user-and-developer-guide.md), [contributing](CONTRIBUTING.md) and [security](SECURITY.md).

No standalone repository license is currently declared; confirm reuse rights with the maintainer.
