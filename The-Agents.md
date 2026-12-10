# The agents

All three agents are built with LangChain's `create_agent`, share one `ChatOpenAI` client (`gpt-5.4-mini`, 60 s timeout, 2 retries), and follow the same pattern:

- a **system prompt** that gives the agent one job (all prompts live in `app/agents/prompts.py`),
- a **task template** filled from the traveller's `PlanTripRequest`,
- a **response format**: `ToolStrategy(SomePydanticModel)`, so the final answer is a validated object, not free text,
- a **`ModelCallLimitMiddleware`** that ends the run after a fixed number of model calls,
- and a call through **`run_for_structured_output`**, which turns any OpenAI error or missing answer into `AgentRunFailedError`.

```mermaid
flowchart LR
    P["Trip Planner<br/>answers TripPlan"]
    S["Destination Scout<br/>answers DestinationShortlist"]
    C["Cost Checker<br/>answers CostReport"]
    W["search_web"]
    P -- "find_destinations(excluded)" --> S
    P -- "check_costs(destinations)" --> C
    S --> W
    C --> W
```

## Destination Scout

`app/agents/scout.py` · name `destination_scout` · up to **6** model calls · tool: `search_web`

Finds places that suit the traveller. It's told to use search for anything it's unsure of, such as flight times from the home city and local time zones, and to only suggest a place if the usual flight is within the maximum and the time zone is within the maximum difference. It never suggests an excluded place, and returns up to 5 candidates (an empty list only when nothing fits).

It receives the home city, dates, interests, the two limits, and the places to leave out. Each candidate in its `DestinationShortlist` has a city, a country, why it matches, the flight hours and the time-zone difference.

## Cost Checker

`app/agents/cost_checker.py` · name `cost_checker` · up to **8** model calls · tool: `search_web`

Given a list of places written as "City, Country", it estimates, in the traveller's currency:

- a return flight for one person from the home city,
- a hotel for the whole stay that keeps within the nightly budget,
- food for the whole stay.

It searches for current prices and, when it can't find one, gives a careful estimate rather than leaving a gap. If the traveller wants restaurants nearby it lists up to 5 within walking distance of a suitable hotel area. It reports on every place, in the order given, as a `CostReport`.

## Trip Planner

`app/agents/planner.py` · name `trip_planner` · up to **8** model calls · tools: `find_destinations`, `check_costs`

The planner doesn't search the web itself. Its two tools *are* the other agents, wrapped as LangChain `StructuredTool`s:

| Tool | Calls | Returns to the model |
| --- | --- | --- |
| `find_destinations(excluded_destinations)` | `ScoutAgent.find_destinations` | the shortlist as JSON |
| `check_costs(destinations)` | `CostCheckerAgent.check_costs` | the cost report as JSON |

Its instructions are short: call the scout, then price what it found. A place fits when flight + hotel + food is within the total budget. If none fits, ask the scout once more with the places already checked left out, and price the new ones. Recommend the best fit for interests, budget, flight time, time zone and restaurants, plus up to two runner-ups, preferring places within budget. Copy the numbers exactly as the team reported them, and explain the pick to the traveller in two or three plain sentences, as "you".

The tools are built fresh for every run (inside `plan()`), because each one closes over the request, the progress listener and its own call counter:

- **Call limit.** Each tool can run at most twice (`SUB_AGENT_CALL_LIMIT = 2`). A third call gets *"You already asked the Destination Scout twice. Plan with what you have."*
- **Failure.** If the helper raises `AgentRunFailedError`, the tool returns *"The Destination Scout could not finish. Plan with what you have."* (or the cost checker equivalent) instead of crashing the planner.
- **Progress.** `find_destinations` reports *scouting* before and *shortlist* after; `check_costs` reports *pricing* before and *choosing* after. These drive the team panel on the page.

## Structured answers

`run_for_structured_output` in `app/agents/structured_run.py` is shared by all three agents:

```python
def run_for_structured_output[OutputT: BaseModel](run_agent, output_type, agent_name) -> OutputT:
    try:
        final_state = run_agent()
    except OpenAIError:
        # log agent_run_failed, raise AgentRunFailedError
    structured_output = final_state.get("structured_response")
    if not isinstance(structured_output, output_type):
        # log agent_run_failed failure=no_structured_answer, raise AgentRunFailedError
    # log agent_run_completed
    return structured_output
```

`ToolStrategy` presents the answer schema to the model as a tool. If the model's first attempt doesn't validate (a negative price, six candidates), LangChain feeds the error back and the model tries again, within the call cap. If the cap runs out first, there's no `structured_response` and the run fails cleanly.

## Changing the prompts

Every prompt, template, tool description and fallback message is a constant in `app/agents/prompts.py`. The tests check that the important parts of the request (budget, dates, limits, exclusions) reach the model, so if you rename a template field, run `uv run pytest` to catch it.
