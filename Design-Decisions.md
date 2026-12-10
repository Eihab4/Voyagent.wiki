# Design decisions

This page records why Voyagent is built the way it is: what was chosen, what it costs, and what was left out.

## 1. A lead agent with two specialists

**Chosen:** a Trip Planner whose tools are a Destination Scout and a Cost Checker.

**Why:** one agent asked to find, price and decide tends to blur the steps, and its prompt gets long. Splitting the work gives each agent a short prompt about one thing, its own answer schema and its own tests. Making the specialists *tools* of the planner, rather than a fixed scout → pricing → choose pipeline, lets the planner react: if nothing fits the budget it can go back to the scout, with the places already priced excluded.

**Cost:** the planner adds its own model calls on top of the helpers', so a run is slower and dearer than one agent. Its freedom is fenced in by the call limits below.

**Left out:** running the specialists in parallel. Pricing needs the shortlist, so the order is real.

## 2. Code does the arithmetic

**Chosen:** the planner copies the costs it was given; `TripPlanningService` adds them up and decides whether the pick fits.

**Why:** language models are unreliable at adding three numbers and comparing the sum to a fourth, and "within budget" is the one claim a traveller will hold us to. It's also testable as plain Python. The check covers both budgets, so a cheap trip with an over-budget hotel is still flagged.

## 3. Typed answers, not text

**Chosen:** every agent answers through LangChain's `ToolStrategy` with a frozen Pydantic model.

**Why:** the page needs numbers and lists, not prose to parse. Bounds on the schema (≤ 5 candidates, ≤ 2 runner-ups, non-negative costs) stop bad output at the border. When the model gets the shape wrong it's told why and tries again; when it can't, the run fails with one clear error.

## 4. Every run has a ceiling

| Limit | Value |
| --- | --- |
| Scout model calls | 6 |
| Cost Checker model calls | 8 |
| Planner model calls | 8 |
| Times the planner may ask each helper | 2 |
| OpenAI timeout / retries | 60 s / 2 |
| Search timeout / results | 15 s / 5 |

**Why:** agent loops are open-ended by nature. Caps make the worst case known, in time and in money. The helper limit is enforced in the tool itself, so the model is told plainly when it's used up its asks.

## 5. Degrade instead of crash

**Chosen:** failures are turned into messages one level up, until the very top.

- A failed search tells the agent *"Web search is unavailable right now. Continue without it."*
- A failed helper tells the planner *"... could not finish. Plan with what you have."*
- Only a failed planner reaches the page, as one friendly sentence.

**Why:** a slightly less informed answer is better than no answer. And because `run_for_structured_output` turns every OpenAI error and every missing answer into `AgentRunFailedError`, each caller handles exactly one exception type. See [[Error Handling and Limits]].

## 6. Show the work while it happens

**Chosen:** planning runs in a worker thread; the planner reports each step to a lock-guarded tracker; the page polls it every 0.4 s and redraws the team panel.

**Why:** a minute with a spinner feels broken. Seeing "Found Hurghada, Sharm El Sheikh, Alexandria and Marsa Alam" tells you it's working and what it's thinking. The executor shuts down without waiting so a Streamlit rerun is never stuck behind a running plan.

**Left out:** token streaming. The steps are what matter to a traveller, not the words being typed.

## 7. Small protocols at every seam

**Chosen:** `TripPlanner`, `DestinationFinder`, `CostChecker`, `PlanningProgress`, `WebSearcher` and `TavilySearchClient` are `typing.Protocol`s; concrete classes meet only in `dependencies.py`.

**Why:** each layer can be tested with a fake of the layer below, so the entire suite runs offline in under a second. Changing the model or the search provider touches one function.

## 8. Streamlit for the UI

**Why:** it's Python end to end, the form widgets (date range, pills, sliders, toggle) come for free, and the app runs with one command. Custom HTML and CSS give it its own look (a sea-chart panel, the Anybody typeface) instead of the stock one.

**Cost:** Streamlit reruns the script on every interaction, which is why the worker thread, `session_state` and `cache_resource` are there.

## 9. Safe by default

- Everything a model or the form produced is HTML-escaped before it's shown.
- Keys are `SecretStr`, read from `.env`, never logged.
- Logs record outcomes (`result_count`, `is_within_budget`, the failure's class), never the query or the trip.

## 10. Strict tooling

mypy in strict mode, Ruff, and pytest with fakes. The project targets Python 3.14 and uses its newer typing features, such as `def run_for_structured_output[OutputT: BaseModel](...)` and `StrEnum`.
