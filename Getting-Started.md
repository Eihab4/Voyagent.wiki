# Getting started

## What you need

- **Python 3.14** or newer. The project uses the new generic syntax (`def f[T: BaseModel](...)`), so older versions won't run it.
- **[uv](https://docs.astral.sh/uv/)**. It installs the locked dependencies from `uv.lock`, and can fetch Python 3.14 for you if you don't have it.
- An **OpenAI API key**. All three agents run on `gpt-5.4-mini`.
- A **Tavily API key**. Tavily is the web search the scout and the cost checker use. There's a free tier at [tavily.com](https://tavily.com).

## Install

```bash
git clone https://github.com/Eihab4/Voyagent.git
cd Voyagent
uv sync
```

`uv sync` creates `.venv/` and installs the app plus the dev tools (pytest, mypy, Ruff).

## Add your keys

```bash
cp .env.example .env
```

Then fill in `.env`:

```env
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=tvly-...
```

`app/config.py` loads this file with python-dotenv and validates both keys as non-empty `SecretStr` values, so they never show up in a log line or a repr. `.env` is git-ignored.

If a key is missing, the page doesn't crash. The first time you press **Find my place** it says: *"Add OPENAI_API_KEY and TAVILY_API_KEY to your .env file, then reload the page."* The terminal also logs `settings_invalid` with the names (never the values) of the settings that failed.

## Run

```bash
uv run streamlit run streamlit_app.py
```

Open <http://localhost:8501>, fill in the form and press **Find my place**. A run usually takes about a minute.

Your terminal shows what's happening, one line per event:

```text
2026-12-10 19:49:12 INFO app.providers.tavily web_search_completed result_count=5
2026-12-10 19:49:20 INFO app.agents.structured_run agent_run_completed agent=destination_scout
2026-12-10 19:49:41 INFO app.agents.structured_run agent_run_completed agent=cost_checker
2026-12-10 19:49:55 INFO app.agents.structured_run agent_run_completed agent=trip_planner
2026-12-10 19:49:55 INFO app.services.trip_planning_service trip_planned is_within_budget=True
```

## Using the form

| Field | Limits | Default |
| --- | --- | --- |
| Leaving from | 2 to 100 characters | (empty) |
| Dates | from tomorrow; 1 to 30 nights | 30 days from today, for 7 nights |
| Total budget | 1 to 1,000,000 | 2,000 |
| Hotel per night | 1 to 100,000 | 120 |
| Currency | USD, EUR, GBP | USD |
| What you're into | at least one | Nature, Sea |
| Longest flight | 1 to 20 hours | 4 h |
| Biggest time difference | 0 to 12 hours | 2 h |
| Restaurants within walking distance | on / off | on |

If something's off, the page tells you in one sentence which field to fix ("Add the city you're leaving from.", "Pick a return date 1 to 30 nights after you leave.").

## Configuration you might change

| What | Where | Value |
| --- | --- | --- |
| Chat model | `app/dependencies.py`, `CHAT_MODEL_NAME` | `gpt-5.4-mini` |
| OpenAI timeout and retries | `app/dependencies.py` | 60 s, 2 retries |
| Search timeout and result count | `app/providers/tavily.py` | 15 s, 5 results |
| Model-call caps per agent | `SCOUT_MODEL_CALL_LIMIT`, `COST_CHECKER_MODEL_CALL_LIMIT`, `PLANNER_MODEL_CALL_LIMIT` | 6, 8, 8 |
| How often the planner may ask each helper | `app/agents/planner.py`, `SUB_AGENT_CALL_LIMIT` | 2 |
| Trip length | `app/services/trip_planning_service.py` | 1 to 30 nights |
| Prompts | `app/agents/prompts.py` | |
| Theme | `.streamlit/config.toml` | navy, sea-green, the Anybody font |

## Troubleshooting

- **"The agents couldn't finish because OpenAI or the web search didn't answer."** OpenAI timed out, was down, or rate-limited you, or the planner never produced a valid answer. Wait a minute and try again; the terminal log says which agent failed and why (`agent_run_failed agent=... failure=RateLimitError`).
- **`web_search_failed failure=InvalidAPIKeyError`** in the log. Your Tavily key is wrong. The agents keep going without search, so you'll still get an answer, but it'll be based on the model's own knowledge.
- **uv can't find Python 3.14.** Run `uv python install 3.14`.
