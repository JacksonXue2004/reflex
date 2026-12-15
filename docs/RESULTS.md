# Test results and discussion

Reflex course project · December 14, 2026

## Actual automated output

Tested the exact source packaged in `Reflex_Python_Project.zip` after extraction, using macOS, Python 3.14.11, Tk 9.1.0, and the dependencies in `requirements.txt`.

```text
$ python -m pytest -q -rs
................................................                         [100%]
48 passed, 1 warning in 8.12s
```

The warning comes from FastAPI/Starlette's test-client dependency (`httpx` deprecation); it is not a test failure. The UI smoke test opened a real Tk window, registered a user against a live server, ran a three-trial visual session with generated key presses, displayed the report, confirmed upload, and found the session in history.

## Actual server and data output

The server started on `127.0.0.1:8765` with a temporary SQLite database. `seed-demo` created the `demo` account with 28 sessions. HTTP checks returned 200 for `/api/health`, `/docs`, `/api/tasks`, login, `/api/auth/me`, and `/api/sessions`. The last response contained session history. The temporary database was used only for verification and is not included in this package.

## Discussion

The automated checks cover the scoring rules, task engine, API, privacy boundaries, session idempotency, offline buffer and retry, plus one full desktop UI flow. The live server check confirms that the packaged code starts and can create and read records. The screenshots in `docs/screenshots/` show the home, trial, report, progress and comparison views.

These checks do not establish audio quality on every device, cross-platform behavior, or a live public deployment. Reaction-time accuracy remains limited by display and audio hardware latency; see the main project report's limitations section. The project defense should include a manual run on the actual presentation computer and a verified backup plan.
