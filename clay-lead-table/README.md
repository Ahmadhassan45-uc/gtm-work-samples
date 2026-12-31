# Clay lead qualification table

A test on US salons and spas: find independent, single-location businesses, the person in charge, and the booking software they use.

![Clay table layout with sample companies](table.png)

Files: [sample-table.csv](sample-table.csv) and [research-prompt.md](research-prompt.md). The companies are made up. The columns and the prompt come from my working table.

## What happened

![15,000+ companies matched, 200 got cheap checks, 50 got full AI research, 12 qualified](funnel.png)

**The whole test used 307 credits, about $22.**

## How it works

| Step | What runs | Credits per company |
|---|---|---|
| 1. Source | Clay's Sculptor, from a plain-language brief: type of business, US, 2 to 50 employees | |
| 2. Cheap checks on 200 | Company enrichment | 0.5 |
| | AI check against the ideal customer | 0.1 |
| 3. Full research on 50 | AI web research with [this prompt](research-prompt.md) | 3 |
| 4. Filter | Four rules, below | |

A company stays only if all four are true:

1. `Qualified` is checked
2. `Phone` is not empty
3. `Contact Found` is checked
4. `Work Email` is not empty

## What I would change

Full AI research costs 3 credits per company, so it should run last and on as few rows as possible. Next time I would look up contacts in Apollo first, confirm the decision maker in Sales Navigator, and use AI research only for the gaps.
