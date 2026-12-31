# Clicky Recurring Runs

A local FastAPI demo that stores explicit recurring schedules in SQLite and queues one run row per due occurrence. It does not call HeyClicky, run an agent, or execute the stored prompt. Runs stay `queued`.

HeyClicky is a voice-first interface for AI agents on the Mac. This demo explores one backend detail behind recurring work: turning an explicit schedule into inspectable run records without inferring when someone wants an agent to act. Public product pages: [HeyClicky careers](https://www.heyclicky.com/careers), [HeyClicky Trust](https://www.heyclicky.com/trust), [HeyClicky changelog](https://www.heyclicky.com/changelog).

## Highlights

- **Schedules are explicit.** `POST /schedules` needs `title`, `prompt` and `every_minutes` (1 to 43200). `starts_at` is optional and must include a timezone. Without it, the first run is one interval after creation.
- **Ticks enqueue due work.** `POST /scheduler/tick` uses the current UTC time, or `at` if you send one. There is no background loop: nothing is queued until a tick runs.
- **Duplicate occurrences are blocked.** A tick takes SQLite `BEGIN IMMEDIATE`. `UNIQUE (schedule_id, occurrence_at)` plus `ON CONFLICT DO NOTHING` stop a second row for the same occurrence. Tests fire 8 concurrent ticks and expect one run.
- **Catch-up is capped.** One tick creates at most 500 occurrences across schedules.
- **Pause and resume.** Pause stops ticks from enqueueing that schedule. Resuming a paused schedule sets `next_run_at` to now plus one interval, so missed slots are not replayed. Repeated pause or resume requests leave the schedule unchanged.

## Architecture

```text
HTTP  FastAPI (app/main.py)
         |
      app/store.py
         |
      SQLite  (.data/heyclicky-demo.db, or CLICKY_DEMO_DB)
```

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | `{ "status": "ok" }` |
| `POST` | `/schedules` | Create a schedule (`201`) |
| `GET` | `/schedules` | List schedules and `next_run_at` |
| `POST` | `/schedules/{id}/pause` | Disable a schedule |
| `POST` | `/schedules/{id}/resume` | Enable a paused schedule with a fresh interval |
| `POST` | `/scheduler/tick` | Enqueue due occurrences |
| `GET` | `/runs` | List queued runs. Optional `schedule_id`. `limit` default 100, max 500 |

OpenAPI UI is served by FastAPI at `/docs`.

## Quick start

Python 3.9 or newer (`pyproject.toml`).

```bash
python -m venv .venv
```

Activate the venv (`.venv\Scripts\activate` on Windows, `source .venv/bin/activate` on Unix), then:

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open the URL Uvicorn prints. FastAPI serves the OpenAPI UI at `/docs` on that host. The curl examples below use port 8000.

The SQLite file is created at `.data/heyclicky-demo.db`. Set `CLICKY_DEMO_DB` to another path if you want.

```bash
curl -s http://localhost:8000/schedules \
  -H "content-type: application/json" \
  -d "{\"title\":\"Morning digest\",\"prompt\":\"Summarize my project updates.\",\"every_minutes\":60}"
```

A schedule created without `starts_at` is due after `every_minutes` (one hour in this example). Then:

```bash
curl -s -X POST http://localhost:8000/scheduler/tick -H "content-type: application/json" -d "{}"
curl -s http://localhost:8000/runs
```

A second tick at the same time creates no duplicate run. [`demo/session.txt`](demo/session.txt) is a captured session. [`demo/run_demo.py`](demo/run_demo.py) replays that flow against a temporary database.

## Tests and CI

```bash
python -m pip install -r requirements.txt
pytest
```

`tests/test_api.py` covers catch-up, a repeated tick, concurrent ticks, pause/resume, a timezone-free `starts_at`, and a missing schedule on pause. There is no CI workflow.

## Limits

- Local demo. No worker consumes queued runs. Status is only `queued`.
- No authentication.
- This repository does not connect to HeyClicky.
- `requirements.txt` includes `pytest` and `httpx`. `pyproject.toml` lists those as optional `test` extras.

## License

MIT. See [LICENSE](LICENSE).
