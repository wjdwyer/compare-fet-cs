# ct-compare

## Installation

Clone the repository and install dependencies:

```bash
git clone <repo-url>
cd ct-compare
uv sync
```

## Usage

Via the CLI entrypoint:

```bash
uv run ct_compare
```

With dev environment:

```bash
uv run --env-file .env ct_compare
```

Via Python module:

```bash
uv run python -m ct_compare
```

## Environment Variables

Copy `.env.example` to `.env` for development defaults:

```bash
cp .env.example .env
```

| Variable    | Default   | Description                                                    |
|-------------|-----------|----------------------------------------------------------------|
| `LOG_LEVEL` | `INFO`    | Console log level. Set to `DEBUG` in `.env` for verbose output |
| `LOG_FILE`  | `app.log` | Path to the log file                                           |

Run with `uv run --env-file .env ct_compare` to load the dev environment explicitly (no auto-loading).

## Testing

Run tests:

```bash
uv run pytest
```

Run tests with coverage:

```bash
uv run pytest --cov
```

## Documentation

Preview docs locally:

```bash
uv run python scripts/serve_docs.py
```

Build static docs:

```bash
uv run mkdocs build
```
