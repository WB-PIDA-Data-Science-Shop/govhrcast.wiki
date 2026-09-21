# Developer Manual for the govhrcast engine

This wiki is **developer-facing documentation for contributors** to
govhrcast. It covers how the package is built and how to extend it safely.

> Looking for how to *use* govhrcast to run a simulation? That's covered by
> the pkgdown vignette site instead, not this wiki.

## Pages

1. [Simulation Process](Simulation-Process) — what actually happens when a
   simulation runs, in plain language, before any code.
2. [Architecture Overview](Architecture-Overview) — the six-module
   lifecycle, the `*_core.R`/`*_update.R` split, `simulate_horizon()` and
   the `horizon` class.
3. [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) — `group_cols` /
   `policy_table` / `defaults`, and `resolve_policy_table()`.
4. [Validation Conventions](Validation-Conventions) — the shared
   `validate_*()` library and per-module `check_*_inputs()` gate-keepers.
5. [Data Conventions](Data-Conventions) — `contract_dt`/`personnel_dt`
   columns, dataset naming, and the `zzz.R` globalVariables step.
6. [Types of Contributions](Types-of-Contributions) — start here if you
   know what change you want to make but not how to structure it.
7. [Testing and Contribution Workflow](Testing-and-Contribution-Workflow) —
   test file organization, fixture conventions, and what a PR needs before
   review.

## Quick orientation

- The exported surface is expected to keep growing — adding new exported
  functions is a normal, expected contribution (see
  [Types of Contributions §5e](Types-of-Contributions)).
- Every module explicitly documents which sibling module it "mirrors" —
  read that sibling before writing something new in the same shape.
- Depends on the companion package `govhr`
  (`WB-PIDA-Data-Science-Shop/govhr` on GitHub).

