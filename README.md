# Production Planning Board — month plan for 49 machines, from the order book to the shop floor

> Takes four ERP extracts and builds a feasible month plan in the browser. The same plan is shown three ways: to customers, to the shop floor, and to the board.

**Live demo (synthetic data):** https://chitransh1410.github.io/production-planning-board/

![Customer orders — 'where is my order?' for any customer](docs/images/01-customer-orders.png)

## The business problem

Monthly production planning was a manual Excel exercise across pending sales orders, BOMs, routings and machine capacity. It took days. The plan couldn't answer the questions people actually asked: *"Will customer X get their order this month?"*, *"What does machine Y run next week?"*, *"How much of the order book can we actually ship?"* The plant normally runs above 90% utilisation, so a plan that looks easy is a wrong plan.

## Who uses it

- **Production planner**: builds and adjusts the plan
- **Sales / customer service**: answer "where is my order?" with a date
- **Shop floor / department heads**: what to load on each machine, day by day
- **CEO / board**: the same plan expressed in money

## Use case: how it works day to day

1. At the start of the month the planner uploads four files: pending sales orders, BOM, routing, and machine capacity & utilisation, plus stock and the MRP report.
2. The engine explodes kits and assemblies, nets off stock and WIP, and schedules by oldest delivery date. It respects the single plant-wide maintenance team's daily tool-change limit.
3. A salesman types a customer name and sees which orders are covered this month, which machines are making them, and when the last one finishes.
4. The planner drags a run on the machine board to re-plan. Everything recalculates.
5. The CEO opens **Board report**: order book, what's wanted this month, what we deliver, the backlog by stream in months, and what's blocked by credit.

## What I built

- Planning engine in plain JavaScript, running entirely in the browser (no server needed)
- Kit/assembly explosion, stock netting, min-max stock-build, "build ahead" to fill idle presses
- Changeover policy with a plant-wide daily cap, setup hours, and small vs large tool handling
- Three synchronised views plus a drag-and-drop machine loading board
- **Ask the plan**: a local query engine. Every answer shows the arithmetic that produced it, because a number without its working isn't trusted on a shop floor
- Excel round-trip via SheetJS; light and dark themes

## Architecture

![Architecture](docs/images/architecture.png)

## How I delivered it (FDE approach)

- Encoded the planner's real rules, not textbook ones. Examples: one maintenance team for all machines (so the changeover cap is plant-wide), orders on hold included, the plan covering only the remaining days of the month, and combination items assembled from child items.
- Validated against the planner's own spreadsheet until totals matched, then switched over
- Kept it file-driven (monthly uploads) so it works without IT integration work

## Outcome

- Monthly planning went from a multi-day spreadsheet job to an upload-and-review step
- Sales can give customers a dated answer for their order
- The board sees backlog by product stream in months of capacity, which drives the capacity and hiring discussion

## Screenshots

**Machine loading board**

![Machine loading board](docs/images/02-machine-loading-board.png)

**Board report — the same plan in money**

![Board report — the same plan in money](docs/images/03-board-report.png)

**Ask the plan**

![Ask the plan](docs/images/04-ask-the-plan.png)

## Tech stack

Vanilla JS planning engine · SheetJS (Excel import/export) · inline SVG charts · single self-contained HTML

## Run it

```bash
python -m http.server 8000
# open http://localhost:8000
```

## About the data

This tool was built for and used inside a mid-size manufacturer in the GCC. **Everything in this repository is demo data.** Companies, people, products, item codes and every figure are generated from scratch; none of it comes from the real business. The code is the real code that ran in production. It has a small shim (`demo-runtime.js`) that stands in for the hosted runtime it used (shared database, signed-in user, LLM and MCP calls), so it runs as a static page.

## Author

**Chitransh Meena** — Data Analyst working as a forward-deployed builder inside a manufacturing business: sitting with the people who run sales, the plant, procurement and finance, then shipping the tool that fixes their problem.

[GitHub](https://github.com/Chitransh1410) · [LinkedIn](https://www.linkedin.com/in/chitransh141) · [Portfolio](https://chitransh1410.github.io)
