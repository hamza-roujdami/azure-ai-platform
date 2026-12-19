---
applyTo: "**/*.py"
description: "Python conventions: typing, async, configuration, identity and logging"
---
# Python

- Python 3.13, dependencies in `pyproject.toml`, managed with `uv`. Ruff for lint and format.
- Type hints on every signature; Pydantic models at boundaries; no bare `except`.
- Async for I/O. In async code use `azure.identity.aio.DefaultAzureCredential`.
- Configuration via `pydantic-settings` from environment variables; document each one in
  `.env.example`. Never hardcode or log secrets or request payloads.
- Tests run offline with fakes; no live Azure calls in unit tests.
