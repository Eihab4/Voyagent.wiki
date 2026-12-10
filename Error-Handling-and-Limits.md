# Error handling and limits

Voyagent depends on two outside services that can be slow, down or rate-limited. This page shows what happens in each case, from the bottom up.

```mermaid
flowchart BT
    T["Tavily fails<br/>(bad key, quota, timeout, network, malformed reply)"] --> A["TavilyWebSearcher raises WebSearchFailedError<br/>logs web_search_failed"]
    A --> B["search_web returns:<br/>'Web search is unavailable right now. Continue without it.'"]
    B --> C["Scout / Cost Checker carry on<br/>with the model's own knowledge"]

    O["OpenAI fails in a helper<br/>(timeout, outage, rate limit)<br/>or no valid answer within the call cap"] --> D["AgentRunFailedError<br/>logs agent_run_failed"]
    D --> E["Planner's tool returns:<br/>'... could not finish. Plan with what you have.'"]
    E --> F["Planner carries on"]

    G["OpenAI fails in the planner<br/>or the planner gives no valid answer"] --> H["AgentRunFailedError"]
    H --> I["TripPlanningService raises TripPlanningFailedError<br/>logs trip_planning_failed"]
    I --> J["Page: 'The agents couldn't finish because OpenAI<br/>or the web search didn't answer. Try again in a minute.'"]
```

## What you see on the page

| Situation | Message |
| --- | --- |
| A key is missing from `.env` | Add OPENAI_API_KEY and TAVILY_API_KEY to your .env file, then reload the page. |
| Only one date picked | Pick a return date as well. |
| Trip under 1 or over 30 nights | Pick a return date 1 to 30 nights after you leave. |
| No home city | Add the city you're leaving from. |
| No interests | Pick at least one thing you're into. |
| The planner couldn't finish | The agents couldn't finish because OpenAI or the web search didn't answer. Try again in a minute. |

## Limits

| Limit | Value | Where |
| --- | --- | --- |
| Trip length | 1 to 30 nights | `trip_planning_service.py` |
| Scout model calls per run | 6 | `scout.py` |
| Cost Checker model calls per run | 8 | `cost_checker.py` |
| Planner model calls per run | 8 | `planner.py` |
| Planner asks per helper | 2 | `planner.py` |
| OpenAI timeout / retries | 60 s / 2 | `dependencies.py` |
| Search timeout / results | 15 s / 5 | `providers/tavily.py` |

When a model-call cap is reached the middleware ends the run (`exit_behavior="end"`); if no structured answer exists by then, it counts as a failed run.

## Search failures that are caught

`BadRequestError`, `ForbiddenError`, `InvalidAPIKeyError`, `MissingAPIKeyError`, `UsageLimitExceededError` and Tavily's `TimeoutError`, any `requests` network error, and a reply that doesn't match the expected shape. All of them become `WebSearchFailedError`.
