# Architecture

Voyagent is one Python process: a Streamlit page that talks to a plain service, which hands the AI work to a team of LangChain agents. There's no database and no separate backend; every run starts from the form and ends on the page.

## The big picture

```mermaid
flowchart TB
    subgraph UI["Presentation · app/ui"]
        page["trip_page.py<br/>form, worker thread, polling loop"]
        progress["PlanningProgressTracker<br/>thread-safe snapshots"]
        html["HTML builders<br/>team panel · result · styles"]
    end

    subgraph SVC["Service · app/services"]
        service["TripPlanningService<br/>trip length · cost totals · budget verdict"]
    end

    subgraph AG["Agents · app/agents"]
        planner["Trip Planner<br/>≤ 8 model calls"]
        scout["Destination Scout<br/>≤ 6 model calls"]
        cost["Cost Checker<br/>≤ 8 model calls"]
        run["run_for_structured_output<br/>one error type: AgentRunFailedError"]
    end

    subgraph INF["Tools and providers · app/tools, app/providers"]
        tool["search_web tool"]
        tavily["TavilyWebSearcher<br/>15 s · 5 results"]
    end

    subgraph EXT["Outside"]
        openai[("OpenAI · gpt-5.4-mini")]
        tav[("Tavily search API")]
    end

    subgraph WIRE["Wiring"]
        config["config.py · Settings from .env"]
        deps["dependencies.py · build_trip_planning_service"]
    end

    page -- PlanTripRequest --> service
    service -- "plan(request, progress)" --> planner
    planner -- "find_destinations ≤ 2" --> scout
    planner -- "check_costs ≤ 2" --> cost
    scout & cost --> tool --> tavily --> tav
    planner & scout & cost -.-> run
    planner & scout & cost -.-> openai
    planner -. "report_scouting / shortlist / pricing / choosing" .-> progress
    page -- "snapshot() every 0.4 s" --> progress
    page --> html
    config --> deps -. builds .-> service
```

## Layers

Each layer only depends on the one below it, and mostly through a small `typing.Protocol` instead of a concrete class. That's what lets the tests replace any layer with a fake.

| Layer | Folder | Knows about | Depends on (protocol) |
| --- | --- | --- | --- |
| Presentation | `app/ui/` | Streamlit, HTML | `TripPlanningService` |
| Service | `app/services/` | trip rules, money | `TripPlanner` |
| Agents | `app/agents/` | LangChain, prompts | `DestinationFinder`, `CostChecker`, `PlanningProgress`, `BaseTool` |
| Tools | `app/tools/` | LangChain tools | `WebSearcher` |
| Providers | `app/providers/` | the Tavily client | `TavilySearchClient` |
| Models | `app/dtos/`, `app/enums/` | Pydantic only | nothing |
| Wiring | `app/dependencies.py`, `app/config.py` | everything concrete | |

`app/dependencies.py` is the only file that imports `ChatOpenAI` and `TavilyClient`. Swapping the model or the search provider means changing that one function.

## A request, step by step

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Page as Trip page
    participant T as Worker thread
    participant Svc as TripPlanningService
    participant P as Trip Planner
    participant Sc as Scout
    participant C as Cost Checker
    participant Prog as Progress tracker

    You->>Page: Press "Find my place"
    Page->>Page: Build PlanTripRequest (Pydantic validates every field)
    Page->>T: submit(plan_trip, request, tracker)
    loop every 0.4 s until done
        Page->>Prog: snapshot()
        Page->>Page: redraw team panel if it changed
    end
    T->>Svc: plan_trip(request, tracker)
    Svc->>Svc: 1 ≤ nights ≤ 30, else InvalidTripDatesError
    Svc->>P: plan(request, tracker)
    P->>Prog: report_scouting()
    P->>Sc: find_destinations(request, [])
    Sc-->>P: DestinationShortlist
    P->>Prog: report_shortlist(places)
    P->>Prog: report_pricing(places)
    P->>C: check_costs(request, places)
    C-->>P: CostReport
    P->>Prog: report_choosing()
    P-->>Svc: TripPlan
    Svc->>Svc: total = flight + hotel + food<br/>within budget = total ≤ budget AND hotel ≤ nightly × nights
    Svc-->>T: PlanTripResponse
    T-->>Page: result
    Page->>Page: keep it in session_state, render result HTML
    Page-->>You: The pick, route, budget bar, restaurants, runner-ups
```

## The page and its thread

Streamlit reruns the whole script on every interaction, and an agent run takes about a minute. If the page simply called the service, it would sit blank for that minute. So `_plan_trip_with_progress`:

1. creates a `PlanningProgressTracker` and a one-worker `ThreadPoolExecutor`,
2. submits `plan_trip` to it and immediately calls `shutdown(wait=False)`, so a rerun (say, you change a field mid-plan) isn't blocked until the agents finish,
3. polls the tracker every 0.4 seconds and only redraws the panel when the snapshot changes.

The tracker guards its state with a lock and hands out frozen `PlanningProgressSnapshot` dataclasses, so the page never reads half-updated state from the worker thread.

The finished result goes into `st.session_state`, so it survives the next rerun. The trip planning service itself is built once per process with `@st.cache_resource`.

## How the page is drawn

The team panel and the result are HTML strings built by pure functions in `planning_progress_html.py` and `trip_result_html.py`, with styles in `page_styles.py` and the theme in `.streamlit/config.toml`. Pure functions are easy to test: given a request and a response, assert on the HTML. Every string that came from a model or from the form is passed through `html.escape` first.

The team panel has three stops (Scout, Cost checker, Planner), and each is *idle*, *waiting*, *working* or *done*. While the scout works it says "Looking for places that fit." and then lists what it found; the cost checker lists what it's pricing; the planner says "Weighing the options and writing up the pick."

## Logging

`configure_logging()` sends INFO and above to stderr. A custom `KeyValueFormatter` appends any `extra=` fields as `key=value`, so events read like `agent_run_failed agent=cost_checker failure=APITimeoutError`. The events are:

| Event | Fields | Where |
| --- | --- | --- |
| `settings_invalid` | `invalid_settings` (names only) | `config.py` |
| `web_search_completed` | `result_count` | `providers/tavily.py` |
| `web_search_failed` | `failure` (exception class) | `providers/tavily.py` |
| `agent_run_completed` | `agent` | `agents/structured_run.py` |
| `agent_run_failed` | `agent`, `failure` | `agents/structured_run.py` |
| `trip_planning_failed` | | `services/trip_planning_service.py` |
| `trip_planned` | `is_within_budget` | `services/trip_planning_service.py` |

Search queries, trip details and keys are never logged.
