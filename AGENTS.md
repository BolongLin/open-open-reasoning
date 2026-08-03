# Repository Guidelines

## Project Structure & Module Organization

This is a small Flask application with a self-contained browser client. `server.py` owns configuration, API routes, in-memory sessions, upstream Anthropic calls, logging, and static-file serving. `static/index.html` contains the vendored HTML, CSS, and JavaScript frontend. Reusable command-line utilities live in `tools/`; `decode_signature.py` parses signature envelopes, while `prompt_sweep_04.py` runs an API-backed elicitation experiment. `examples/` stores documented result fixtures. Keep protocol findings in `ANALYSIS.md` and user-facing setup in `README.md`.

## Build, Test, and Development Commands

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add local credentials; never commit this file
set -a; source .env; set +a
python server.py              # serve http://127.0.0.1:8000
curl http://127.0.0.1:8000/api/status
python3 -m compileall server.py tools
python tools/decode_signature.py @path/to/signature.txt
```

There is no packaging build or automated test suite yet. Treat `compileall` plus focused endpoint checks as the minimum validation. Run `python3 tools/prompt_sweep_04.py` only with a configured server and API budget; it performs paid upstream requests and writes under `logs/`.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, type hints on public helpers, short docstrings for non-obvious behavior, `snake_case` functions and variables, `_leading_underscore` internal helpers, and `UPPER_SNAKE_CASE` constants. Keep imports grouped standard-library first, then third-party. No formatter or linter is configured, so preserve surrounding conventions. Keep the frontend dependency-free and retain its compact two-space CSS/JavaScript indentation and bilingual `.en`/`.zh` patterns.

## Testing Guidelines

Add tests for deterministic parsing, pricing, validation, and response-shaping logic before changing those paths. Name future pytest files `tests/test_<module>.py` and test functions `test_<behavior>`. Mock upstream HTTP calls; tests must not require credentials, spend API funds, or write real signatures outside a temporary directory.

## Commit & Pull Request Guidelines

History uses concise, imperative subjects such as `Document cross-model signature decode finding`. Keep commits narrowly scoped and explain protocol-sensitive behavior in the body. Pull requests should summarize behavior changes, list validation commands, link relevant issues, and include screenshots for `static/index.html` changes. Call out API-cost or configuration changes explicitly.

## Security & Configuration

Use `.env.example` as the configuration template. Never commit `.env`, API keys, `logs/`, raw provider responses, or harvested signatures. Redact sensitive reasoning artifacts from issues and review screenshots.
