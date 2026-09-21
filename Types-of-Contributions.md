# Types of Contributions

Not every change to govhrcast is the same shape. This page splits
contributions into six categories, roughly ordered from biggest lift to
smallest, so you can jump to the section that matches what you're actually
doing. Each links back to the conventions pages for detail.

---

## 5a. Adding a new policy module

The biggest lift: a whole new lifecycle stage alongside retirement, exit,
hiring, and movement (e.g. something like a demotion module, or a
leave-of-absence module).

**Checklist**, using exit or retirement as your template (read
[Architecture Overview](Architecture-Overview) first):

1. `{module}_core.R` — estimation functions (historical rate estimation
   from panel data, mirroring `estimate_historical_exit_rates()`) and
   selection functions (who is affected this period). Pure — no mutation.
2. `{module}_update.R` — state mutation functions that update
   `contract_dt`/`personnel_dt` by reference, mirroring the sibling module
   you're basing this on. Say explicitly in the doc-block which existing
   module you're mirroring.
3. `check_{module}_inputs()` in `validation.R` — the gate-keeper, called
   first thing inside your `simulate_{module}()` function. See
   [Validation Conventions](Validation-Conventions).
4. `simulate_{module}()` — the public entry point that composes core +
   update. This is what gets exported.
5. A `compute_{module}_effect()` function in `simulate_horizon.R`, so the
   module's wage-bill impact shows up in horizon-level reporting.
6. NAMESPACE: add `export(simulate_{module})` (roxygen `@export` +
   `devtools::document()`).
7. `zzz.R`: add any new bare column-name symbols used in your data.table
   NSE code. See [Data Conventions](Data-Conventions).
8. Hook it into `simulate_horizon()`'s per-period loop and into
   `make_status_quo_policies()` if it should participate in status-quo
   projections.

---

## 5b. Extending an existing module

Adding a new function inside an existing module's `*_core.R`/`*_update.R`
pair — e.g. a new selection strategy for who exits, or a new transition
logic helper alongside `.compute_transition_pair()` in `movement_core.R`.

Lighter than 5a: no new files, no NAMESPACE export necessarily needed if
the new function is internal. What still applies:

- Keep new functions in the correct file (`*_core.R` for pure logic,
  `*_update.R` for mutation) — don't blur the split for convenience.
- If the new function takes policy parameters, resolve them via
  `resolve_policy_table()` rather than reading `policy_params` fields
  directly. See [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern).
- Add roxygen with `@keywords internal` unless it's meant to be
  user-facing (see 5e below).
- New internal helper functions that need to be private/unexported
  conventionally get a leading `.` in their name (e.g.
  `.compute_transition_pair()`, `.validate_group_cols()`-style helpers) —
  follow this convention so internal-vs-exported status is visible from
  the function name alone.

---

## 5c. Adding a new policy parameter to the three-slot pattern

Extending an existing module's tunable parameters — e.g. adding a new
typed parameter to a `policy_table`/`defaults` pair. The allowance module
is a completed example of the *flat*-amount version of this: `amount` in
`resolve_allowance_amounts()`'s `policy_table`/`defaults` is a flat LCU
figure per `group_cols × allowance_type`. A `pct_of_salary` variant
(allowance as a fraction of the contract's own salary, so it grows
automatically with COLA the way a flat scale wouldn't without its own
`allowance_growth_rate`) was discussed during allowance development and
deliberately deferred — a genuine follow-on for whoever picks this up
next, not yet started. See [Allowance](Architecture-Overview#allowance)
for the module this would extend.

1. Decide the parameter's default value and document it in the relevant
   `defaults` argument of the module's `simulate_*()` roxygen.
2. Add the parameter name to the `param_names` vector passed into that
   module's `resolve_policy_table()` call.
3. If the module has a `check_*_inputs()` gate-keeper that validates
   specific required defaults (like `check_retirement_inputs()` does for
   `eligibility_type`/`pension_type`), add validation for the new
   parameter there, and update its `@section Error Conditions:` doc block.
4. No changes needed to `resolve_policy_table()` itself — it already
   handles arbitrary parameter names generically. See
   [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) for exactly how
   dispatch works and the silent-drop pitfall to watch for.

---

## 5d. Adding or extending a validation helper

- **Reuse first.** Check the Tier 1 validator list in
  [Validation Conventions](Validation-Conventions) before writing a new
  `stop()` call by hand.
- **New Tier 1 validator**: only if the check is generic enough to be
  useful across more than one module. Goes in `validation.R` alongside the
  existing `validate_*()` functions, with `@keywords internal` roxygen.
- **Extending a `check_*_inputs()`**: when 5c or 5b introduces a new
  required input, add the check inline in the relevant module's
  gate-keeper and update its documented error conditions.

---

## 5e. Adding a new public API function

The exported surface is expected to keep growing as the package matures —
adding a new public function is a normal, expected kind of contribution,
not an exception.

1. Write the function with full roxygen (`@param` for every argument,
   `@return`, `@examples`, and ideally a `@description` that states what
   it does in relation to the existing exported functions).
2. Tag it `@export` (not `@keywords internal`).
3. Run `devtools::document()` (or your roxygen workflow) to regenerate
   NAMESPACE — don't hand-edit `NAMESPACE`, it's roxygen-generated
   ("Generated by roxygen2: do not edit by hand").
4. Put it in the file that matches its domain — a new retirement-facing
   function belongs near `simulate_retirement()`'s file, not in `utils.R`.
   `utils.R` and `validation.R` are for genuinely cross-module helpers,
   not a catch-all.
5. If it wraps or depends on three-slot policy parameters, follow
   [Three-Slot Policy Pattern](Three-Slot-Policy-Pattern) rather than
   introducing a new parameter shape for the sake of a "simpler" public
   signature.

---

## 5f. Data or column changes

Adding a new required or optional column to `contract_dt`/`personnel_dt`,
or a new bundled example dataset.

See [Data Conventions](Data-Conventions) for the full checklist:
`validate_columns_exist()` updates, `zzz.R` globalVariables entries,
`data.R` `@format` documentation, and the `*_col` parameter convention for
avoiding hardcoded column names.

---

## Not sure which category you're in?

A rough rule of thumb: if you're touching more than one `*_core.R`/
`*_update.R` pair, or adding a file, you're probably in 5a. If you're
adding a function to one existing pair, you're in 5b. If you're only
touching `defaults`/`policy_table` shape for something that already
exists, you're in 5c. When in doubt, open an issue describing the change
before starting — the module-mirroring convention in
[Architecture Overview](Architecture-Overview) means the "right" file
layout for a bigger change is often not obvious from a single module
alone.
