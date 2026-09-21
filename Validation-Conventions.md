# Validation Conventions

All input validation lives in one file, `validation.R`, and falls into two
tiers. If you're adding a new function that takes user-facing arguments,
reuse from this file before writing a new check.

## Tier 1: atomic validators

Small, single-purpose functions that check one thing and `stop()` with a
consistent, informative message on failure:

| Function | Checks |
|---|---|
| `validate_datatable(dt, varname)` | is a data.table |
| `validate_column_exists(dt, colname, varname)` | one column present |
| `validate_columns_exist(dt, colnames, varname)` | multiple columns present |
| `validate_date_format(date, varname)` | parseable as a Date |
| `validate_param_spec(param_spec, param_name)` | — |
| `validate_positive_number(num, varname, allow_zero = FALSE)` | numeric, positive (or ≥0) |
| `validate_number_range(num, varname, min, max)` | numeric within bounds |
| `validate_character_string(str, varname, allow_na = FALSE)` | valid character scalar |
| `validate_choice(choice, valid_choices, varname)` | value in an allowed set |
| `validate_required_params(params, required_params, context)` | required keys present |
| `validate_policy_table(policy_params)` | structural validity of a three-slot `policy_params` object (see below) |

These are the building blocks — reach for one of these first whenever
you're about to write `if (!is.character(x)) stop(...)` by hand.

### `validate_policy_table()` in detail

This is the one every policy-consuming function should call before doing
anything else with `policy_params`. It enforces:

- `policy_params` is a list, with a `defaults` list present.
- `group_cols` and `policy_table` are both `NULL` or both non-`NULL` — you
  can't supply one without the other.
- If `policy_table` is supplied: it's a data.table, non-empty, and contains
  every column named in `group_cols`.

It does **not** check that the specific parameters your module needs
(e.g. `min_age`) are present — that's the job of your module's
`check_*_inputs()` gate-keeper, described next.

## Tier 2: per-module gate-keepers — `check_*_inputs()`

Each module has one `check_*_inputs()` function
(`check_retirement_inputs()`, `check_hiring_inputs()`,
`check_movement_inputs()`, `check_allowance_inputs()`) that is called at
the very start of the module's `simulate_*()` entry point, before any
computation begins. It composes Tier 1 validators plus module-specific
domain rules into one gate.

**Exit is the exception.** There is no `check_exit_inputs()` anywhere in
the codebase — `exit_core.R` relies on `resolve_policy_table()`'s own
internal checks instead of a dedicated upfront gate. (An earlier version of
this page implied exit had "the equivalent" of the other three — it
doesn't; see [Architecture Overview](Architecture-Overview)'s Exit section
for the same gap noted there.) If you're touching exit, this is either a
real gap worth closing or there's an undocumented reason it was left out —
worth confirming before assuming either way.

`check_allowance_inputs()` follows the same shape as the other three:
called first thing in `simulate_allowances()`, and — since `policy_params`
here can also carry `multiplier_group_cols`/`multiplier_policy_table`
alongside the usual `group_cols`/`policy_table` (see
[Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) for why) — it
validates that second pair with the same NULL/NULL consistency rule
`validate_policy_table()` applies to the first, plus that
`multiplier_group_cols` never includes `allowance_type`.

`check_retirement_inputs()` is the fullest example and a good template.
Beyond the generic checks (non-empty tables, valid `ref_date`,
`validate_policy_table()`), it enforces retirement-specific domain rules:

- `defaults` must contain `eligibility_type` (one of `"age_only"`,
  `"tenure_only"`, `"age_and_tenure"`) and `pension_type` (one of `"db"`,
  `"dc"`, `"flat"`, `"hybrid"`) — checked whether they come from `defaults`
  *or* from `policy_table` columns.
- If `eligibility_type` involves age, `min_age` must be resolvable (from
  `defaults` or `policy_table`) **and** `birth_date_col` must exist in
  `personnel_dt` — unless the caller explicitly passes
  `birth_date_col = NULL` to signal age is pre-computed.
- Same pattern for `min_tenure` when `eligibility_type` involves tenure.
- Required contract/personnel columns are checked by name
  (`contract_id_col`, `personnel_id_col`, `start_date_col`, `end_date_col`,
  `contract_type_col`, `status_col`).

Every `check_*_inputs()` function documents its exact error conditions in
an `@section Error Conditions:` roxygen block — read the target module's
before writing a new one, so your new gate-keeper's error messages are
consistent in tone and specificity with the existing ones.

## When to add a new validator vs. reuse

- **Reuse a Tier 1 validator** whenever the check is generic (column
  exists, value in range, valid date). Don't hand-roll `stop()` calls for
  these.
- **Add a new Tier 1 validator** only if the check is generic enough to be
  useful across more than one module — otherwise it belongs inline in the
  module's `check_*_inputs()`.
- **Extend an existing `check_*_inputs()`** when adding a new required
  parameter to that module (see
  [Types of Contributions §5c](Types-of-Contributions)) — add the check,
  and add a corresponding row to that function's `@section Error
  Conditions:` doc block so the two stay in sync.
- **Write a new `check_*_inputs()`** only when adding an entirely new
  module (see [Types of Contributions §5a](Types-of-Contributions)).
