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
graph TD
    subgraph ORCH["Orchestration — simulate_horizon.R"]
        SH["simulate_horizon()"]
        EFF["compute_*_effect() family"]
    end
    HC["horizon_class.R<br/>horizon S3 object"]

    subgraph RET["Retirement"]
        SR["simulate_retirement()"]
        RC["retirement_core.R<br/>identify_eligibility(), rate estimation"]
        RP["retirement_pension.R<br/>compute_pension()"]
        RU["retirement_update.R"]
    end

    subgraph EXIT["Exit"]
        SX["simulate_exits()"]
        XC["exit_core.R"]
        XU["exit_update.R"]
        XGAP["no check_exit_inputs found"]
    end

    subgraph HIRE["Hiring"]
        SHi["simulate_hiring()"]
        HIC["hiring_core.R<br/>compute_flow_demand(), etc."]
        HIU["hiring_update.R"]
    end

    subgraph MOVE["Movement"]
        SM["simulate_promotions_transfers()"]
        MC["movement_core.R"]
        MU["movement_update.R"]
    end

    subgraph SHARED["Shared"]
        UT["utils.R<br/>resolve_policy_table(), roll_snapshot_pairs()"]
        VA["validation.R<br/>check_*_inputs(), validate_*()"]
        SS["salary_scale_utils.R"]
        ZZ["zzz.R — globalVariables()"]
    end

    SH --> SR
    SH --> SX
    SH --> SHi
    SH --> SM
    SH --> EFF --> HC
    SH --> HC

    SR --> RC --> RU
    SR --> RP
    SR --> VA
    RC -.-> UT

    SX --> XC --> XU
    XC -.-> UT
    SX -.-> XGAP

    SHi --> HIC --> HIU
    SHi --> VA
    HIC -.-> SS
    HIU -.-> SS

    SM --> MC --> MU
    SM --> VA
    MC -.-> UT

    UT -.-> ZZ
    VA -.-> ZZ

    style XGAP fill:#fff3cd,stroke:#856404
```

**Legend:** solid arrows are confirmed direct function calls; dashed arrows
are shared dependencies (a module reaching into `utils.R`, `validation.R`,
or `salary_scale_utils.R`). The yellow "no `check_exit_inputs` found" node
flags a real gap: retirement, hiring, and movement each have a dedicated
gate-keeper function that validates all inputs before `simulate_*()` does
any work; no equivalent was found for exit in the files reviewed for this
wiki. Either exit's inputs are validated some other way not yet documented
here, or this is a genuine inconsistency worth an issue.

## The `*_core.R` / `*_update.R` split

This is the most important structural convention in the codebase, and it's
consistent across every module:

- **`*_core.R`** — pure functions. Estimate historical rates from panel data
  (e.g. `estimate_historical_exit_rates()`), and/or select *which* personnel
  are affected this period (e.g. `select_exits()`-style functions). Nothing
  in `*_core.R` mutates `contract_dt` or `personnel_dt`.
- **`*_update.R`** — state mutation. Given the selection from `*_core.R`,
  these functions update `contract_dt` (and sometimes `personnel_dt`) by
  reference — setting end dates, changing status flags, appending new rows
  for hires, etc.

The module doc-blocks say this explicitly and cross-reference each other —
e.g. `exit_core.R` states it "mirrors the structure of `hiring_core.R`," and
`exit_update.R` states it "mirrors `retirement_update.R`." **If you're
adding a new module, read the sibling module it's supposed to mirror before
writing anything** — the convention is enforced by convention, not by code,
so drifting from it silently makes the codebase harder to navigate.

### A known gap: exit has no input-check gate-keeper

Retirement, hiring, and movement each have a `check_*_inputs()` gate-keeper
in `validation.R`, called first thing in their `simulate_*()` function (see
[Validation Conventions](Validation-Conventions)). Exit does not — there is
no `check_exit_inputs()` anywhere in the codebase. `exit_core.R` still calls
`resolve_policy_table()`, which does its own internal checks, but exit is
missing the same upfront validation gate the other three modules have. If
you're touching the exit module, this is either a real gap worth closing or
there's a reason it was left out that isn't documented anywhere obvious —
worth confirming before assuming either way.

## Retirement's third file: `retirement_pension.R`

Retirement is the one module with genuine domain complexity beyond
eligibility + state update, so pension calculation gets its own file. It
supports four pension systems (defined-benefit, defined-contribution, flat,
and hybrid). Its doc-block flags a known gap: pension calculation returns
`NA` when reference salary is missing, and lists candidate imputation
strategies (paygrade+seniority+occupation average, establishment median,
regression-based) that haven't been implemented yet — worth checking before
you start a fresh design for this.


## Module call graph

```mermaid
graph TD
    subgraph ORCH["Orchestration — simulate_horizon.R"]
        SH["simulate_horizon()"]
        EFF["compute_*_effect() family"]
    end
    HC["horizon_class.R<br/>horizon S3 object"]

    subgraph RET["Retirement"]
        SR["simulate_retirement()"]
        RC["retirement_core.R<br/>identify_eligibility(), rate estimation"]
        RP["retirement_pension.R<br/>compute_pension()"]
        RU["retirement_update.R"]
    end

    subgraph EXIT["Exit"]
        SX["simulate_exits()"]
        XC["exit_core.R"]
        XU["exit_update.R"]
        XGAP["⚠ no check_exit_inputs() found"]
    end

    subgraph HIRE["Hiring"]
        SHi["simulate_hiring()"]
        HIC["hiring_core.R<br/>compute_flow_demand(), etc."]
        HIU["hiring_update.R"]
    end

    subgraph MOVE["Movement"]
        SM["simulate_promotions_transfers()"]
        MC["movement_core.R"]
        MU["movement_update.R"]
    end

    subgraph SHARED["Shared"]
        UT["utils.R<br/>resolve_policy_table(), roll_snapshot_pairs()"]
        VA["validation.R<br/>check_*_inputs(), validate_*()"]
        SS["salary_scale_utils.R"]
        ZZ["zzz.R — globalVariables()"]
    end

    SH --> SR
    SH --> SX
    SH --> SHi
    SH --> SM
    SH --> EFF --> HC
    SH --> HC

    SR --> RC --> RU
    SR --> RP
    SR --> VA
    RC -.-> UT

    SX --> XC --> XU
    XC -.-> UT
    SX -.-> XGAP

    SHi --> HIC --> HIU
    SHi --> VA
    HIC -.-> SS
    HIU -.-> SS

    SM --> MC --> MU
    SM --> VA
    MC -.-> UT

    UT -.-> ZZ
    VA -.-> ZZ

    style XGAP fill:#fff3cd,stroke:#856404
```

**Legend:** solid arrows are confirmed function calls; dashed arrows are shared
dependencies (a module using a shared file's helpers without a direct
function-to-function call being the point). The amber-flagged `⚠ no
check_exit_inputs() found` node marks a place where the code doesn't match
the pattern the other three modules follow — see the note in the text above.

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
