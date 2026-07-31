# Architecture Overview

> **Audience:** developers contributing to govhrcast. For how to *use* the
> package, see the pkgdown vignettes instead — this page (and the rest of
> this wiki) is about how the package is built and how to extend it safely.
> If you haven't read [Simulation Process](Simulation-Process) yet, start
> there — this page maps that conceptual walkthrough onto actual code.

## The five-module lifecycle

govhrcast simulates a workforce forward in time by modelling five things that
can happen to a person in a given simulation period:

| Module | Question it answers |
|---|---|
| **Retirement** | Who is eligible to retire this period, and what pension do they receive? |
| **Exit** | Who leaves for non-retirement reasons (resignation, dismissal, non-renewal)? |
| **Hiring** | How many people are hired this period, and into which groups? |
| **Movement** | Who is promoted or transferred, and how does their salary change? |
| **Horizon** | Orchestrates the above across many periods and scenarios, and reports results. |

Each of the first four modules is a directory of one topic split across two
files, plus (for retirement) a third file for pension math:

```
retirement_core.R      exit_core.R      hiring_core.R      movement_core.R
retirement_update.R    exit_update.R    hiring_update.R    movement_update.R
retirement_pension.R
```

## Module and call diagram

```mermaid
flowchart TD
    SH["simulate_horizon()<br/>simulate_horizon.R — top-level orchestrator"]
    SH --> SC["simulate_scenario()<br/>simulate_horizon.R — runs one period"]

    SC --> SR["simulate_retirement()<br/>retirement_core.R → retirement_pension.R → retirement_update.R"]
    SR --> RV["check_retirement_inputs()<br/>validation.R"]

    RV --> SX["simulate_exits()<br/>exit_core.R → exit_update.R<br/>⚠ no check_exit_inputs()"]

    SX --> SM["simulate_promotions_transfers()<br/>movement_core.R → movement_update.R"]
    SM --> MV["check_movement_inputs()<br/>validation.R"]

    MV --> SHi["simulate_hiring()<br/>hiring_core.R → hiring_update.R<br/>⚠ no resolve_policy_table()"]
    SHi --> HV["check_hiring_inputs()<br/>validation.R"]

    HV --> AG["Aging + COLA<br/>inline in simulate_scenario(), simulate_horizon.R"]
    AG --> EFF["compute_*_effect() family<br/>simulate_horizon.R — wage-bill attribution"]
    EFF --> HC["horizon object<br/>horizon_class.R"]

    HC -.->|"next period"| SC

    style SX fill:#fff3cd,stroke:#856404
    style SHi fill:#fff3cd,stroke:#856404
    style RV fill:#d1ecf1,stroke:#0c5460
    style MV fill:#d1ecf1,stroke:#0c5460
    style HV fill:#d1ecf1,stroke:#0c5460
```

**Legend:** solid arrows follow the actual per-period call/execution order
(matching [Simulation Process](Simulation-Process)); the dashed arrow on
the right loops from the end of one period back into `simulate_scenario()`
for the next. Teal = a module's validation gate-keeper in `validation.R`.
Amber = a documented gap or deviation from the pattern the other modules
follow — see the module deep dives below and
[Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) for what each one
means. `resolve_policy_table()`, `salary_scale_utils.R`, and `zzz.R` are
used throughout the core/update files in this chain but are left off the
diagram itself to keep it readable — see
[Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) and
[Data Conventions](Data-Conventions) for those.

## Module deep dives

Each subsection below covers one module's actual functions — what's in
`*_core.R`, what's in `*_update.R`, and (for retirement) the pension file.
This is the level of detail to read before touching a specific module; see
[Types of Contributions](Types-of-Contributions) for what to do once you
know which one you're changing.

Jump to: [Retirement](#retirement) · [Exit](#exit) · [Hiring](#hiring) ·
[Movement](#movement)

### Retirement

```mermaid
flowchart TD
    SR["simulate_retirement()"]
    SR --> RV["check_retirement_inputs()<br/>validation.R"]
    RV --> IE["identify_eligibility()<br/>retirement_core.R"]
    IE --> PRD["prepare_retiree_data()<br/>retirement_core.R"]
    PRD --> CP["compute_pension()<br/>retirement_pension.R"]

    CP --> DB["compute_db_pension()"]
    CP --> DC["compute_dc_pension()"]
    CP --> FL["compute_flat_pension()"]
    CP --> HY["compute_hybrid_pension()"]

    DB -.->|"shared helper"| RATE["compute_rate_pension()"]
    DC -.-> RATE
    FL -.-> RATE
    HY -.-> RATE

    DB --> UCR
    DC --> UCR
    FL --> UCR
    HY --> UCR

    UCR["update_contracts_for_retirees()<br/>retirement_update.R"] --> UPR["update_personnel_for_retirees()<br/>retirement_update.R — writes pensioner register"]
    UPR --> SUM["compute_retirement_summary()<br/>retirement_core.R"]

    style RV fill:#d1ecf1,stroke:#0c5460
```

**Files:** `retirement_core.R`, `retirement_pension.R`,
`retirement_update.R`

**Core (`retirement_core.R`):**
- `identify_eligibility()` — resolves `min_age`/`min_tenure`/
  `eligibility_type` via the three-slot pattern (see
  [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern)) and flags which
  personnel are eligible to retire this period.
- `prepare_retiree_data()` — assembles the eligible-retiree working table
  that gets passed on to pension calculation and the update step.
- `compute_retirement_summary()` — period-level summary stats (counts,
  by-group breakdowns) for reporting.

**Pension math (`retirement_pension.R`):** retirement is the one module
with a dedicated third file, because pension calculation is genuine domain
complexity beyond eligibility + state update. `compute_pension()` is the
dispatcher, routing to one of four formula implementations depending on
`pension_type`: `compute_db_pension()` (defined-benefit),
`compute_dc_pension()` (defined-contribution), `compute_flat_pension()`,
and `compute_hybrid_pension()`, plus `compute_rate_pension()` as a shared
helper. **Known gap:** pension calculation returns `NA` when reference
salary is missing, and the file's doc-block lists candidate imputation
strategies (paygrade+seniority+occupation average, establishment median,
regression-based) that haven't been implemented — worth checking before
designing a fresh solution here.

**Update (`retirement_update.R`):** `update_contracts_for_retirees()` and
`update_personnel_for_retirees()` do the actual state mutation — ending
the retiree's contract and recording the pension in the pensioner
register. See
[The pensioner register isn't part of the wage bill](Simulation-Process)
for why this output is tracked separately from `wage_bill_end`.

### Exit

```mermaid
flowchart TD
    SX["simulate_exits()<br/>⚠ no check_exit_inputs() gate-keeper"]
    SX --> EHR["estimate_historical_exit_rates()<br/>exit_core.R"]

    EHR --> SQE["compute_status_quo_exits()"]
    EHR --> FRE["compute_fixed_rate_exits()"]

    SQE --> SEL[".select_exits()<br/>exit_core.R (internal)"]
    FRE --> SEL

    SEL --> UCE["update_contracts_for_exits()<br/>exit_update.R"]
    UCE --> UPE["update_personnel_for_exits()<br/>exit_update.R"]
    UPE --> EFF["compute_non_retirement_exit_effect()<br/>exit_update.R"]

    style SX fill:#fff3cd,stroke:#856404
```

**Files:** `exit_core.R`, `exit_update.R`

**Core (`exit_core.R`):**
- `estimate_historical_exit_rates()` — derives exit rates from panel data,
  mirroring hiring's historical-rate estimation.
- `compute_status_quo_exits()` / `compute_fixed_rate_exits()` — the two
  exit-selection strategies (rate estimated from history vs. a supplied
  fixed rate).
- `.select_exits()` — internal helper that both strategies funnel into to
  actually pick which personnel exit this period.

**Update (`exit_update.R`):** `update_contracts_for_exits()` and
`update_personnel_for_exits()` mutate state; `compute_non_retirement_exit_effect()`
lives here too, feeding into the `compute_*_effect()` family described
below.

**Known gap:** every other module (retirement, hiring, movement) has a
dedicated `check_*_inputs()` gate-keeper in `validation.R`, called first
thing in the module's `simulate_*()` function (see
[Validation Conventions](Validation-Conventions)). Exit does not — there
is no `check_exit_inputs()` anywhere in the codebase. `exit_core.R` still
calls `resolve_policy_table()`, which does its own internal checks, but
exit is missing the same upfront validation gate the other three modules
have. If you're touching the exit module, this is either a real gap worth
closing or there's a reason it was left out that isn't documented anywhere
obvious — worth confirming before assuming either way.

### Hiring

```mermaid
flowchart TD
    SHi["simulate_hiring()"]
    SHi --> HV["check_hiring_inputs()<br/>validation.R"]
    HV --> CS["compute_current_stock()<br/>hiring_core.R"]
    CS --> MODE{"policy_params$mode<br/>⚠ read directly, no resolve_policy_table()"}

    MODE -->|"flow"| FD["compute_flow_demand()<br/>uses historical rates"]
    MODE -->|"stock"| SD["compute_stock_demand()<br/>uses stock_targets"]
    MODE -->|"combined"| CD["compute_combined_demand()<br/>blends flow + stock logic"]

    RATE["estimate_historical_hiring_rates()<br/>compute_status_quo_hiring()"] -.->|"supplies rate table"| FD
    RATE -.-> CD

    FD --> DEMAND["hiring demand<br/>group_cols + total_hires"]
    SD --> DEMAND
    CD --> DEMAND

    DEMAND --> GNP["generate_new_personnel()<br/>hiring_update.R"]
    GNP --> GNC["generate_new_contracts()<br/>hiring_update.R"]
    GNC --> AC["assign_compensation()<br/>hiring_update.R → salary_scale_utils.R"]
    AC --> SPR["select_personnel_to_remove()<br/>only if demand is negative"]
    SPR --> USA["update_state_with_adjustment()<br/>folds into contract_dt/personnel_dt"]
    USA --> SUM["compute_hiring_summary()<br/>hiring_core.R"]

    style MODE fill:#fff3cd,stroke:#856404
    style HV fill:#d1ecf1,stroke:#0c5460
```

**Files:** `hiring_core.R`, `hiring_update.R`

**Core (`hiring_core.R`):** the largest core file, because hiring supports
three distinct demand-computation modes selected via `policy_params$mode`:
- `compute_flow_demand()` — replace-the-people-who-left, scaled by
  `replacement_rate`.
- `compute_stock_demand()` — hire toward an explicit `stock_targets`
  headcount target.
- `compute_combined_demand()` — blends both.

Supporting functions: `compute_current_stock()` (current headcount, used
by all three modes), `estimate_historical_hiring_rates()` and
`compute_status_quo_hiring()` (historical-rate-based hiring, analogous to
exit's status-quo path), and `compute_hiring_summary()` for reporting.

**Known deviation:** hiring does not use the three-slot policy pattern at
all — see [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) for the
full detail. In short, `compute_flow_demand()` and friends read bespoke
fields (`group_cols`, `replacement_rate`, `stock_targets`, `rate_mult`,
`mode`) straight off `policy_params` rather than going through
`resolve_policy_table()`.

**Update (`hiring_update.R`):** this module's update step is the most
involved of the four, because hiring has to *create* new people rather
than just flag existing ones — `generate_new_personnel()` and
`generate_new_contracts()` build the new rows, `assign_compensation()`
sets their starting pay via `salary_scale_utils.R`,
`select_personnel_to_remove()` handles the case where computed demand is
negative (net downsizing), and `update_state_with_adjustment()` folds it
all into `contract_dt`/`personnel_dt`.

### Movement

```mermaid
flowchart TD
    SM["simulate_promotions_transfers()"]
    SM --> MV["check_movement_inputs()<br/>validation.R"]
    MV --> TIG["compute_time_in_grade()<br/>movement_core.R"]
    TIG --> EMB["estimate_movement_baseline()<br/>movement_core.R — via roll_snapshot_pairs() + .compute_transition_pair()"]

    EMB --> CMD["compute_movement_demand()"]
    EMB --> CFRM["compute_fixed_rate_movements()"]

    CMD --> IM["identify_movers()<br/>movement_update.R"]
    CFRM --> IM

    IM --> USM["update_state_with_movement()<br/>movement_update.R — uses stochastic_round() + salary_scale_utils.R"]
    USM --> SUM["compute_movement_summary()<br/>movement_core.R"]

    style MV fill:#d1ecf1,stroke:#0c5460
```

**Files:** `movement_core.R`, `movement_update.R`

**Core (`movement_core.R`):**
- `estimate_movement_baseline()` — the historical-rate estimator for this
  module; per its doc-block, it processes consecutive snapshot pairs via
  `roll_snapshot_pairs()` (in `utils.R`) and `.compute_transition_pair()`
  (internal, called by `roll_snapshot_pairs()` for each pair) to derive
  empirical promotion/transfer transition rates.
- `compute_time_in_grade()` — tenure-in-current-paygrade, an input some
  movement policies condition on.
- `compute_movement_demand()` / `compute_fixed_rate_movements()` — analogous
  to exit and hiring's dual estimated-vs-fixed-rate pattern.
- `compute_movement_summary()` — reporting.

**Update (`movement_update.R`):** `identify_movers()` selects who actually
moves this period from the demand computed in core;
`update_state_with_movement()` applies the promotion/transfer (paygrade
change, salary lookup via `salary_scale_utils.R`); `stochastic_round()` is
a shared rounding helper used when movement counts need to be
probabilistically rounded to integers rather than truncated.

## The top-level `simulate_*()` wrappers

Each module's core + update logic is orchestrated for a single simulation
period by a `simulate_*()` function (`simulate_retirement()`,
`simulate_exits()`, `simulate_hiring()`, `simulate_promotions_transfers()`).
These are the functions that get exported — see
[Types of Contributions](Types-of-Contributions) 5e for conventions on
adding a new exported function.

## `simulate_horizon()` and the `horizon` class

`simulate_horizon()` (in `simulate_horizon.R`, the largest file in the
package) drives the four `simulate_*()` wrappers forward across many
periods and scenarios, and returns a `horizon` S3 object (defined in
`horizon_class.R`) wrapping:

- `comparison` — a data.table, one row per (scenario × period), with at
  least `period_date` and `wage_bill_end`.
- `metadata` — a named list of the policy arguments and call context that
  produced the simulation, captured via `match.call()`.

`horizon` objects get `print()` and `summary()` S3 methods for quick console
inspection, and `is.horizon()` for type-checking. If you're adding a new
module, its output eventually needs to flow into `comparison` — check how
an existing module's period-level output gets folded in before assuming a
new column shape will "just work."

## Effect functions

`simulate_horizon.R` also defines the `compute_*_effect()` family
(`compute_exit_effect()`, `compute_movement_effect()`, etc.) — these convert
a module's raw period output (who exited, who moved) into a wage-bill delta
that gets attributed to that module in the final comparison table. If you
add a module, it needs a matching `compute_*_effect()` or its impact won't
show up in horizon-level reporting.

## Salary scale utilities

`salary_scale_utils.R` is intentionally domain-neutral: it exposes
`apply_salary_scale_adjustment()` and friends as generic multiplier/lookup
tools. The doc-block is explicit that *labelling* an adjustment (COLA,
regrading, compression policy) is the caller's job, not the function's —
keep new salary-scale helpers generic in the same way rather than baking in
a specific policy concept.

## Where to go next

- [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) — the parameter
  dispatch mechanism every module uses.
- [Validation Conventions](Validation-Conventions) — shared input-checking.
- [Data Conventions](Data-Conventions) — required columns, dataset naming.
- [Types of Contributions](Types-of-Contributions) — pick the page that
  matches the change you're making.