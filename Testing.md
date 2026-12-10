# Testing

```bash
uv run pytest          # 139 tests, offline, well under a second
uv run mypy app tests  # strict
uv run ruff check .
uv run ruff format .
```

No test calls OpenAI or Tavily. Every outside dependency sits behind a protocol, and `tests/conftest.py` provides a fake for each one.

## The fakes

| Fake | Stands in for | Lets a test... |
| --- | --- | --- |
| `ScriptedChatModel` | the OpenAI chat model | script the exact messages and tool calls the model "sends", and inspect what it received |
| `FailingChatModel` | the OpenAI chat model | raise a timeout, connection error or rate limit on the first call |
| `FakeTavilySearchClient` | the Tavily client | return a raw response or raise a Tavily error |
| `FakeWebSearcher` | `WebSearcher` | return results or fail |
| `FakeDestinationFinder` | the Scout | return a shortlist or fail, and record the exclusions it was given |
| `FakeCostChecker` | the Cost Checker | return a report or fail, and record the places it was given |
| `FakeTripPlanner` | the Planner | return a plan or fail |
| `FakePlanningProgress` | the progress tracker | record every step reported |

`build_tool_call_message(name, args)` makes the `AIMessage` a model sends to call a tool, so a test can walk an agent through a whole run: search, then answer.

## What's covered

| File | Covers |
| --- | --- |
| `test_plan_trip_request.py` | parsing, trimming, boundary values, every invalid and missing field |
| `test_tavily_provider.py` | results, empty results, timeout and result cap, provider and malformed failures, logs without the query |
| `test_web_search_tool.py` | JSON results, the "unavailable" message, invalid input |
| `test_scout_agent.py` | the shortlist, what reaches the model, retry after a malformed answer, no answer, OpenAI failures |
| `test_cost_checker_agent.py` | the report, what reaches the model, OpenAI failures |
| `test_planner_agent.py` | scout then cost checker, progress steps, helpers failing, the two-call limit on each helper, planner failure |
| `test_trip_planning_service.py` | totals, both budget checks, trip-length bounds, failures logged without trip details |
| `test_planning_progress.py` | tracker state moves, snapshots don't change under you |
| `test_planning_progress_html.py` | idle and working panels, stop states, place names as plain text |
| `test_trip_result_html.py` | route, costs, verdicts, over-budget bar, escaping, runner-ups, missing sections |
| `test_config.py` | loading keys, logging invalid setting names without values |
| `test_logging_setup.py` | `key=value` formatting, INFO to stderr, DEBUG dropped |

OpenAI failures are parametrised over `timeout`, `provider_down` and `rate_limited`, so every agent is tested against all three.

## Writing a new agent test

```python
def test_scout_returns_shortlist(trip_request, fake_web_searcher):
    model = ScriptedChatModel(messages=iter([
        build_tool_call_message("DestinationShortlist", {"candidates": [SPLIT_CANDIDATE]}),
    ]))
    scout = ScoutAgent(model, build_web_search_tool(fake_web_searcher))

    shortlist = scout.find_destinations(trip_request, [])

    assert shortlist.candidates[0].city == "Split"
```

Test names read as sentences (`test_plan_lets_the_scout_run_at_most_twice`), which keeps the suite readable as a spec.
