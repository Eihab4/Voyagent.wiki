# Voyagent wiki

Voyagent finds you one place to travel that fits your taste, your limits and your budget. You fill in a short form; three AI agents search the web, price the options and come back with a pick, a cost breakdown, nearby restaurants and two runner-ups.

![The trip result: Sharm El Sheikh from Cairo, 1,310 of a 2,000 USD budget](https://raw.githubusercontent.com/Eihab4/Voyagent/master/docs/images/trip-result.png)

The [README](https://github.com/Eihab4/Voyagent#readme) is the quick tour. This wiki is the long version, for when you want to understand how a piece works or why it was built that way.

## Pages

| Page | Read it when you want to... |
| --- | --- |
| [[Getting Started]] | install it, add your keys and run it |
| [[Architecture]] | see how the layers fit and how a request flows through them |
| [[The Agents]] | understand what each agent does, its prompt, its limits and its answer |
| [[Data Models]] | know exactly what goes in and what comes out |
| [[Design Decisions]] | understand the trade-offs behind the design |
| [[Error Handling and Limits]] | know what happens when OpenAI or the search goes down |
| [[Testing]] | run the checks or write a new test |
| [[Roadmap]] | see the known limits and what could come next |

## The one-minute version

```mermaid
flowchart LR
    you([You]) -->|form| page[Trip page]
    page --> service[Planning service]
    service --> planner[Trip Planner]
    planner -->|"1. find places"| scout[Destination Scout]
    planner -->|"2. price them"| cost[Cost Checker]
    scout & cost -->|search| web[(Tavily)]
    planner -->|"3. pick + why"| service
    service -->|"totals + budget verdict"| page
    page -->|result| you
```

- **Destination Scout** finds up to five places that match your interests within your flight-time and time-zone limits.
- **Cost Checker** prices the return flight, the hotel and food for each place, and lists restaurants within walking distance.
- **Trip Planner** leads: it asks the other two, goes back for more places if nothing fits, and picks the winner.
- **The planning service**, plain Python, adds up the costs and decides whether the pick is within budget. That call never rests on the model.

Built with Python 3.14, LangChain, OpenAI (`gpt-5.4-mini`), Tavily search, Pydantic and Streamlit.
