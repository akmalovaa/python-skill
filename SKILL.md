---
name: python-skill
description: Use when writing, reviewing, debugging or testing Python code, starting a Python project, choosing Python libraries, or configuring pyproject.toml and Python tooling.
license: MIT
---

# Python Stack

- **Existing projects** — follow their tools, dependencies, layout, conventions and check commands. Don't migrate or flag the stack unless asked. Apply the coding and testing guidance below within those conventions.
- **New projects** — start with uv, Ruff, Pyright and pytest. Add other dependencies only when needed.
- **One-off scripts** — skip project setup. For external dependencies, use PEP 723 inline metadata and `uv run --script`.

## Defaults for new projects

| Task | Use | Replaces |
|---|---|---|
| Packages, venv, Python versions | **uv** | pip, poetry, pipenv, pyenv |
| Project files | `pyproject.toml` + `uv.lock` | requirements.txt, setup.py |
| Lint + format | **ruff** | black, isort, flake8, pylint |
| Type checking | **pyright** | mypy |
| Boundary models | **pydantic v2** | — |
| Env / `.env` config | **pydantic-settings** | python-dotenv, scattered os.environ |
| HTTP client | **[httpx2](https://github.com/pydantic/httpx2)** | requests, aiohttp, httpx |
| Logging | **structlog** | print for logging |
| Tests | **pytest** | unittest |
| Time control in tests | **time-machine** | freezegun |

For web apps, use **FastAPI** or **Litestar** with uvicorn, following the user's choice. Check the [Litestar docs](https://docs.litestar.dev/) for the target version before coding. The [SQLAlchemy integration](https://docs.litestar.dev/main/tutorials/sqlalchemy/index.html) requires Advanced Alchemy.

Other options include **SQLAlchemy 2.0** + alembic + psycopg 3 for PostgreSQL, **typer** for CLIs and **tenacity** for retries.

## Layout & commands for new projects

Use `src/<package>/` and `tests/`. Manage dependencies with `uv add` (`--dev` for dev tools). Keep `uv.lock` in version control.

```bash
uv init --package            # use --lib for a library
mkdir -p tests
uv add --dev ruff pyright pytest
uv sync

# Local
uv run ruff check --fix-only . && uv run ruff format . && uv run ruff check .
uv run pyright && uv run pytest

# CI — check without fixing
uv sync --locked
uv run --locked ruff check . && uv run --locked ruff format --check .
uv run --locked pyright && uv run --locked pytest
uv audit --locked            # audit dependencies for known vulnerabilities
```

Wrap remaining E501 lines manually after formatting.

```toml
[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "SIM", "N", "PTH", "ARG", "ASYNC2", "RUF"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["ARG"]  # fixtures can look like unused arguments

[tool.pyright]
typeCheckingMode = "strict"  # use "basic" if strict is too noisy
```

## Naming

Apply these rules to code you write or change. In reviews, flag naming only on changed lines. Rename across a file only on request.

- Name functions and methods with a verb and an object, e.g. `load_user_profile()`. Keep protocol names, framework hooks, noun properties and conventional verbs like `main()`, `close()` and `commit()`.
- Use predicates for booleans (`is_active`, `can_retry`) and nouns for classes with one responsibility (`InvoiceGenerator`).
- Pick one verb per concept. Use short snake_case domain nouns for modules and packages.
- Keep `data`, `info`, `utils`, `helper`, `manager`, `process`, `handle` and `tmp` out of names unless they identify a domain concept like a file handle.
- Avoid single-letter names even in loops and comprehensions. Allow only `e` in `except ... as e` and `_` for discards.
- Replace magic numbers with `UPPER_SNAKE_CASE` constants.

## Rules

- Use type hints throughout, including return types. Use modern syntax (`list[str]`, `X | None`) compatible with `requires-python`.
- Validate external inputs at boundaries (HTTP, env, external APIs) using the project's validation tools. Keep unvalidated dicts out of domain logic.
- Use async for async callers or concurrent I/O. Keep simple scripts synchronous. In asyncio code, prefer async APIs and move unavoidable blocking I/O to `asyncio.to_thread()`.
- Use `pathlib.Path`, `is None` and `isinstance()`. Avoid mutable argument defaults and wildcard imports.
- Catch specific exceptions and preserve causes with `raise X(...) from e`. Never use bare `except:`. Reserve `except Exception` for entry points such as `main()`, request handlers and worker loops.

## HTTP

- In new projects, import `httpx2`. A transitive `httpx` dependency is fine.
- Reuse one `Client` or `AsyncClient` per configuration. Close it with a context manager or during app shutdown.
- Set explicit timeouts. Call `raise_for_status()` unless the protocol expects other statuses.
- Retry only transient failures of idempotent operations. Bound attempts and use backoff with jitter.

## Fail loud

- Preserve exception types and tracebacks. Avoid `return {"error": str(e)}`.
- Never substitute sample data when fetching or parsing fails.
- In batches, report per-item failures or fail fast if partial success is invalid. Never silently skip failures.
- Check optional scalars with `is None`. A truthiness check like `if timeout:` loses a valid `0`.
- At entry points, translate failures to domain errors or API responses. Log unexpected failures once with the traceback and keep it out of client responses.

## Tests

- Mock external boundaries such as HTTP and subprocesses. Exercise the real function under test.
- For httpx2, use `httpx2.MockTransport` or the pytest-httpx2 fixture, e.g. `httpx2_mock.get(url).respond(json={"status": "ready"})`.
- Set pytest-asyncio's `asyncio_mode` to `"auto"` for asyncio-only suites. Use `"strict"` alongside other async frameworks.
- Assert preconditions first. Never hide assertions behind conditionals.
- Reproduce bugs with a failing regression test before fixing them. If the fix already exists, verify the failure on a separate pre-fix copy when available. Preserve the user's edits.
