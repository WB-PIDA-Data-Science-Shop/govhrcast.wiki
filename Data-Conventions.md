# Data Conventions

## Dataset naming

Bundled example datasets follow a `{country_code}_hrmis_{table}` (or
similar `{country_code}_{table}`) naming convention — e.g. the bundled
Brazil (Alagoas) example data is `bra_hrmis_contract`,
`bra_hrmis_personnel`, `bra_hrmis_allowance`. Other country datasets follow
the same country-code prefix pattern (e.g. `bwa_*` for Botswana). If you're
adding a new example/country dataset, match this prefix convention and
document it in `data.R` with a full `@format` roxygen block (see
`bra_hrmis_contract` for the template — it documents all 21 columns
individually).

## The two core working tables

Almost every function in the package operates on one or both of:

- **`contract_dt`** — one row per contract per reference-date snapshot.
  Core columns referenced across modules: `contract_id`, `personnel_id`,
  `ref_date`, `start_date`, `end_date`, `contract_type` (harmonized),
  `status`, plus salary columns (`base_salary_lcu`, `allowance_lcu`,
  `gross_salary_lcu`, `net_salary_lcu`) and job columns (`paygrade`,
  `seniority`, `occupation_*`).
- **`personnel_dt`** — one row per person per snapshot (or per person,
  depending on context), carrying person-level attributes like
  `birth_date` and status.

Different functions default to different subsets of these columns via
named arguments (`personnel_id_col`, `contract_type_col`, `status_col`,
etc.) rather than hardcoding column names — **always add a `*_col`
parameter with a sensible default instead of hardcoding a new column
name inside a function body.** This is what lets the package work across
country datasets with different raw column names after harmonization.

## `end_date` semantics

Worth internalizing early: a missing (`NA`) `end_date` means the contract
was still active as of `ref_date` — this convention is relied on
throughout `*_update.R` files, which typically set `end_date` to `ref_date`
as part of marking a contract ended (exit, retirement, non-renewal).

## The `zzz.R` `globalVariables()` step

`zzz.R` declares every bare column-name symbol used in data.table
non-standard evaluation (NSE) — e.g. `dt[, .(total = sum(salary))]` — via
`utils::globalVariables(c(...))`, organized into commented sections
(personnel/contract columns, hiring, movement/promotions/transfers,
retirement/pension, plotting, scenario/horizon, allowances).

**If you write new data.table code that references a column name as a bare
symbol** (in `j`, in `by=`, inside `:=`, etc.) **and that name isn't
already declared, `R CMD check` will emit a NOTE** ("no visible binding for
global variable"). The fix is always the same: add the new column name to
the appropriate section of `zzz.R`'s `globalVariables()` call — don't
suppress the NOTE any other way, and don't skip this step even though it
has no functional effect, since a clean `R CMD check` is expected for CI.

Some modules also declare their own smaller, function-scoped
`globalVariables()` block near the top of the file (e.g.
`retirement_core.R`, `salary_scale_utils.R`) with inline comments
explaining which function each variable belongs to — prefer this
file-local pattern when a new variable is genuinely specific to one file's
internals, and the shared `zzz.R` block when it's a general personnel/
contract-level column.

## Adding a new required or optional column

If a change means a module now depends on a new column existing in
`contract_dt` or `personnel_dt`:

1. Add it to the relevant `validate_columns_exist()` call inside that
   module's `check_*_inputs()` gate-keeper (see
   [Validation Conventions](Validation-Conventions)) if it's required.
2. Add any bare NSE references to it to `zzz.R` (see above).
3. If it's part of a bundled dataset, update that dataset's `@format`
   roxygen block in `data.R`.
4. Check whether the column needs a `*_col` parameter (with a default
   matching the harmonized name) rather than being hardcoded — see above.
