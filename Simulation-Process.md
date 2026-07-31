# The Simulation Process

> This page is conceptual — what actually happens when a simulation runs,
> in plain language. For how it's implemented in code (files, functions,
> the S3 class), see [Architecture Overview](Architecture-Overview) next.

## Periods and horizons

A **period** is one simulated year (by default — the step size is
configurable). A **horizon** is a chain of periods run forward
one after another under one consistent policy — one "what if we ran the
workforce this way for N years" story.

Each period takes the workforce as it stood at the end of the previous
period and moves it forward by one year: some people retire, some leave
for other reasons, some get promoted or transferred, new people get hired,
everyone ages by a year, and pay scales get adjusted for cost-of-living.
Periods are not independent snapshots — each one **starts from exactly
where the last one left off**. The workforce, the pension register, and
the pay scale all carry forward.

## What happens inside one period

Six things happen, always in the same order, because each step depends on
the workforce as it stood after the step before it:

```mermaid
flowchart TD
    A["Snapshot A<br/>record starting wage bill & headcount"] --> B
    B["Retirement<br/>remove retirees, record their pensions"] --> C
    C["Exit<br/>remove other leavers (resignation, dismissal, non-renewal)"] --> D
    D["Movement<br/>apply promotions & transfers"] --> E
    E["Hiring<br/>fill vacancies with new hires"] --> F
    F["Aging<br/>everyone still active gets a year older / more tenure"] --> G
    G["COLA<br/>rescale the pay table & salaries for the period"] --> H
    H["Snapshot B<br/>record ending wage bill & headcount"]
    H -.->|"next period starts here"| A
```

A few things worth internalizing about this order:

- **Retirement and exit both happen before anyone is hired or moved.**
  The workforce a promotion or a new hire "sees" already has that period's
  departures removed from it — so, for example, hiring demand computed as
  "replace people who left" is replacing people who left *this* period,
  not last period's headcount.
- **Retirement happens before exit.** Someone who's eligible to retire is
  removed via the retirement path, with a pension recorded, rather than
  being counted as a generic exit.
- **Aging happens after everyone who's leaving has already left.** Only
  people still in the workforce at that point get a year added to their
  age and tenure — a retiree from earlier in the period doesn't get aged
  first and then removed.
- **COLA is the last thing that touches pay before the period closes.**
  Movement and hiring both look up salaries from the pay scale as it
  stood *before* this period's COLA adjustment — the raise shows up
  starting next period, not retroactively within the period it's applied.

## The pensioner register isn't part of the wage bill

Retirement produces two separate outputs, and it's an easy thing to
conflate:

- The **wage bill** (`wage_bill_start` / `wage_bill_end`, from Snapshot A
  and B) is the sum of active contract salaries only. A retiree's salary
  drops out of it the moment they retire.
- The **pensioner register** is a separate, running audit ledger of who
  retired, when, and what pension they were assigned. It accumulates
  across periods but is never added into the wage-bill totals — pensions
  are tracked, not billed.

If you're looking at simulation output and the wage bill drops sharply in
a period with a lot of retirements, that's expected — the departing
salaries left the wage bill, and their pensions live somewhere else
entirely.

## Comparing policies: horizons are run one at a time

It's tempting to think of the package as comparing scenarios internally —
it doesn't. **One call to the horizon-level simulation runs exactly one
policy path forward.** To compare, say, a proposed hiring freeze against
business as usual, you run the simulation twice — once per policy — and
tag each run with a scenario label so the two result sets can be told
apart when combined:

```mermaid
flowchart LR
    subgraph SQ["Status quo horizon"]
        direction TB
        SQ1["Period 1"] --> SQ2["Period 2"] --> SQ3["..."] --> SQN["Period N"]
    end
    subgraph HF["Hiring-freeze horizon"]
        direction TB
        HF1["Period 1"] --> HF2["Period 2"] --> HF3["..."] --> HFN["Period N"]
    end
    SQN --> CMP["Combined comparison table<br/>one row per period × scenario"]
    HFN --> CMP
```

Each horizon run is entirely self-contained — same starting workforce, but
its own thread of state moving forward under its own policy. The
comparison only happens afterward, when the two runs' period-by-period
results are stacked together by scenario label.

## Where to go next

- [Architecture Overview](Architecture-Overview) — how this process maps
  onto actual files, functions, and the module structure.
- [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) — how the
  "policy" that stays constant across a horizon's periods is actually
  specified.
