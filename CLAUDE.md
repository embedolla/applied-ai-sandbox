# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A tiny Flask web application used as the practice playground for the
**Code2College Applied AI Cohort**. It's intentionally incomplete — each
task in `tasks/` walks the student through fixing or adding one piece.

## Stack

- Python 3.10+
- Flask 3.x
- pytest
- Jinja2 templates, vanilla HTML/CSS

## How to run things

```bash
# Run the app
python app.py
# → http://localhost:5000

# Run all tests
pytest

# Run a single task's tests
pytest tests/test_task_01.py -v
```

`pyproject.toml` sets `pythonpath = ["."]` so `pytest` (without `python -m`) can import `app.py` from the repo root.

## Architecture

**App factory.** `app.py` exports a single `create_app(config=None)` function that wires up routes and returns a Flask instance. Run directly (`python app.py`) or imported by tests. Never instantiate `Flask` outside this factory.

**In-memory stores.** There is no database. Two attributes are attached to the app instance at creation time and reset on every restart:
- `app.notes` — `list[dict]` with keys `title` and `body`
- `app.users` — `dict[str, str]` mapping username → werkzeug-hashed password

**Auth.** Session-based via Flask's built-in `session`. A custom `login_required` decorator (defined inside `create_app`) redirects unauthenticated requests to `/login`. Passwords are hashed with `werkzeug.security.generate_password_hash` / `check_password_hash`.

**Test fixtures.** `tests/conftest.py` provides `app` (a `TESTING=True` instance) and `client` (its test client). The fixtures do **not** pre-authenticate, so any test hitting a `@login_required` route must set up `session["username"]` first — typically via `client.post("/login", data={"username": ..., "password": ...})` or by using `app.test_request_context` and manually writing to the session.

## Conventions

- Each task corresponds to a `tests/test_task_NN.py` file. The task is "done" when those tests pass.
- Don't edit `tests/` to make them pass — change `app.py` / `templates/` instead.
- Keep changes scoped to the task. Don't refactor unrelated files.
- When unsure, read the test file first — it tells you exactly what behavior is expected.

## Working with Claude here

- Always read the task file (`tasks/TASK_NN.md`) before writing code.
- Plan before implementing — ask for a plan first, review it, then implement.
- Run `pytest` after each substantive change.
- If Claude proposes editing a test to "make it pass," push back. The tests are the spec.

## Auth
- Use Flask session + werkzeug password hashing. Do not install Flask-Login.
- Never apply @login_required to existing routes unless the task explicitly says to.
- Password reset and email verification are out of scope.
