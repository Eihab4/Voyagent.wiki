# Data models

Every piece of data that crosses a boundary (form to service, model to code, service to page) is a frozen Pydantic model. Frozen means nobody downstream can quietly change it, and validation means a bad value is caught where it enters, not three layers later.

```mermaid
classDiagram
    direction LR
    class PlanTripRequest {
        home_city: str
        start_date: date
        end_date: date
        total_budget: int
        hotel_budget_per_night: int
        currency: Currency
        interests: list~Interest~
        max_flight_hours: int
        max_time_zone_difference_hours: int
        wants_restaurants_nearby: bool
    }
    class DestinationShortlist {
        candidates: list~DestinationCandidate~ ≤5
    }
    class DestinationCandidate {
        city, country, why_it_matches
        flight_hours: float
        time_zone_difference_hours: float
    }
    class CostReport {
        estimates: list~DestinationCostEstimate~ ≤5
    }
    class DestinationCostEstimate {
        city, country
        flight_cost, hotel_cost, food_cost: int
        nearby_restaurants: list~str~ ≤5
    }
    class TripPlan {
        recommendation: PlannedDestination
        runner_ups: list~PlannedDestination~ ≤2
    }
    class PlannedDestination {
        city, country, reason
        flight_hours, time_zone_difference_hours
        flight_cost, hotel_cost, food_cost
        nearby_restaurants
    }
    class PlanTripResponse {
        recommendation: DestinationRecommendation
        runner_ups: list~DestinationRecommendation~
    }
    class DestinationRecommendation {
        destination: PlannedDestination
        total_cost: int
        is_within_budget: bool
    }
    DestinationShortlist *-- DestinationCandidate
    CostReport *-- DestinationCostEstimate
    TripPlan *-- PlannedDestination
    PlanTripResponse *-- DestinationRecommendation
    DestinationRecommendation *-- PlannedDestination
```

## Where each one lives in the flow

| Model | Made by | Read by |
| --- | --- | --- |
| `PlanTripRequest` | the form | the service and all three agents |
| `DestinationShortlist` | Destination Scout | Trip Planner |
| `CostReport` | Cost Checker | Trip Planner |
| `TripPlan` | Trip Planner | the service |
| `PlanTripResponse` | the service | the page |
| `WebSearchResult` (`url`, `content`) | Tavily adapter | `search_web` tool |

## The request

`PlanTripRequest` (`app/dtos/trip/plan_trip_request.py`) forbids unknown fields and checks every bound:

| Field | Rule |
| --- | --- |
| `home_city` | stripped, 2 to 100 characters |
| `total_budget` | 1 to 1,000,000 |
| `hotel_budget_per_night` | 1 to 100,000 |
| `currency` | `usd`, `eur`, `gbp` |
| `interests` | 1 to 8 of `nature`, `sea`, `mountains`, `culture`, `food`, `nightlife`, `shopping`, `quiet` |
| `max_flight_hours` | 1 to 20 |
| `max_time_zone_difference_hours` | 0 to 12 |

The trip length (1 to 30 nights) is checked by the service rather than the model, because it depends on two fields and is a business rule.

## What the agents must answer

The answer models double as the schema the model is asked to fill, so their bounds are the guard rails on LLM output:

- at most **5** candidates, **5** cost estimates, **5** restaurants and **2** runner-ups,
- flight hours greater than 0 and at most 24; time-zone difference 0 to 14,
- costs are whole numbers and never negative,
- text fields are non-empty and capped (a reason is at most 800 characters).

Field descriptions such as *"Return flight for one person."* and *"Hotel for the whole stay."* are sent to the model as part of the schema, which keeps the cost checker from pricing per night when the service expects a total.

## The response

`PlanTripResponse` is the only thing the page sees. It wraps each `PlannedDestination` in a `DestinationRecommendation` with two values computed in `TripPlanningService._recommend`:

```text
total_cost       = flight_cost + hotel_cost + food_cost
is_within_budget = total_cost <= total_budget
                   and hotel_cost <= hotel_budget_per_night × nights
```

So a pick can be under the total but still flagged, if the hotel breaks the nightly limit. The page then says *"The hotel costs more than your nightly budget"* rather than a misleading "within budget".
