# The Three-Slot Policy Pattern

Retirement, exit, and movement all take their parameters in the same
canonical shape — a `policy_params` list with exactly three slots:

```r
policy_params <- list(
  group_cols   = NULL,   # character vector, or NULL for scalar dispatch
  policy_table = NULL,   # data.table keyed by group_cols, or NULL
  defaults     = list()  # named list of scalar fallback values
)
```

**Hiring does not use this shape.** See the note below for what it does
instead — read that before assuming hiring follows anything on this page.

**Allowance uses a close variant** — the same underlying `dispatch_param()`
primitive, called twice with two *different* `group_cols`, rather than one
`resolve_policy_table()` call resolving several parameters against one
shared `group_cols`. See the allowance-specific note further down before
assuming its `policy_params` shape is identical to retirement/exit/movement's.

If you're writing anything that takes a policy parameter in retirement,
exit, or movement, it should go through this pattern rather than inventing
a new argument shape — the whole point is that those modules resolve
parameters the same way.

## `resolve_policy_table()`: the single dispatch point

`resolve_policy_table()` (in `utils.R`) is the function that turns a
`policy_params` list plus a working data.table into per-row resolved
values, for the modules that use the three-slot shape. Retirement, exit,
and movement call into it rather than reimplementing lookup logic; hiring
does not (see below).

Signature:

```r
resolve_policy_table(policy_params, working_dt, param_names)
# returns a named list of vectors, each length nrow(working_dt)
```

### What it does, step by step

1. **Seed every requested parameter from `defaults`.** Each parameter in
   `param_names` starts as `rep(defaults[[p]], nrow(working_dt))`.
2. **If `policy_table` and `group_cols` are both non-NULL, override by
   group.** It left-joins `policy_table` onto `working_dt` by `group_cols`,
   then overwrites the default-filled vector wherever the join matched.
3. **Type coercion guard.** Join keys are coerced to match `working_dt`'s
   type before joining, because a silent factor/character mismatch in
   data.table joins produces all-`NA` matches with no warning. If coercion
   fails, you get an explicit warning rather than silent data loss.
4. **Unmatched groups fall back to `defaults`.** If a row's group doesn't
   appear in `policy_table`, it uses the default — *unless there is no
   default*, in which case `resolve_policy_table()` throws:
   > `'<param>' has unmatched groups and no default. Add a default or make
   > policy_table exhaustive.`
5. **Parameters absent from both `defaults` and `policy_table` are silently
   dropped from the result** — not an error, just omitted.

### Two dispatch modes in practice

**Scalar-only** (no grouping — same value for every row):
```r
policy_params <- list(
  group_cols   = NULL,
  policy_table = NULL,
  defaults     = list(min_age = 60, pension_type = "db")
)
```

**Group-level** (e.g. per-paygrade minimum retirement age):
```r
pt <- data.table(paygrade = c("A", "B"), min_age = c(60, 55))
policy_params <- list(
  group_cols   = "paygrade",
  policy_table = pt,
  defaults     = list(min_age = 58, pension_type = "db")  # covers ungrouped params + fallback
)
```

Retirement, exit, and movement support both modes for free, because both go
through the same function — that's the entire value of the pattern for
those three.

> **Hiring does not use the three-slot pattern at all.** There is no
> `defaults`/`policy_table` pair anywhere in `hiring_core.R`, and
> `resolve_policy_table()` is never called. Each hiring function reads its
> own bespoke fields straight off `policy_params` instead —
> `compute_flow_demand()` reads `policy_params$group_cols` and
> `policy_params$replacement_rate`, `compute_stock_demand()` reads
> `policy_params$stock_targets`, and so on — with manual `data.table` joins
> and hand-written `stop()` calls standing in for what
> `resolve_policy_table()` would otherwise give it (the type-coercion
> guard, the "unmatched group with no default" error, consistent
> `NULL`-group handling). If you're touching hiring's parameter handling,
> treat it as its own thing rather than an instance of the pattern
> described above — either bring it in line with `resolve_policy_table()`
> as a deliberate refactor, or keep documenting hiring's parameters
> separately so a reader doesn't assume the three-slot rules apply.

> **Allowance (`resolve_allowance_amounts()` in `allowance_core.R`) uses
> `dispatch_param()` directly, twice, instead of one `resolve_policy_table()`
> call.** The reason is that it has two conceptually separate parameters
> that genuinely need *different* `group_cols`:
>
> - `amount` is resolved against `policy_params$group_cols` — typically
>   including `allowance_type`, since the amount legitimately varies by
>   type (and optionally by establishment, paygrade, etc.).
> - `total_allowance_multiplier` is resolved against a *separate*
>   `policy_params$multiplier_group_cols`, which must **not** include
>   `allowance_type` — it scales a contract's total allowance uniformly
>   across all its types, not per type.
>
> `resolve_policy_table()` resolves every parameter in `param_names` against
> one shared `group_cols`, so it can't express "these two parameters vary by
> different things" in one call — hence two direct `dispatch_param()` calls
> instead. This is a legitimate extension of the pattern for a case with two
> genuinely different dispatch dimensions, not a deviation like hiring's —
> if you're adding a parameter to allowance and it should vary by the *same*
> dimension as `amount`, add it to `group_cols`/`policy_table` as usual; if
> it needs a different dimension, it needs its own `dispatch_param()` call
> the way `total_allowance_multiplier` does.

## Where this shows up

- `identify_eligibility()` (retirement_core.R) resolves `min_age`,
  `eligibility_type` per row this way.
- `select_exits()`-style functions resolve `exit_rate`, `exit_multiplier`,
  `exit_strategy`, `active_types` from `policy_params`.
- Movement resolves its rate/multiplier parameters identically.
- `resolve_allowance_amounts()` (allowance_core.R) resolves `amount` and
  `total_allowance_multiplier` this way, but via two direct
  `dispatch_param()` calls rather than one `resolve_policy_table()` call —
  see the callout above. Hiring is the one exception that doesn't appear in
  this list at all — see below.

## Extending the pattern: adding a new parameter

If you're adding a new policy-tunable parameter to retirement, exit, or
movement (see [Types of Contributions §5c](Types-of-Contributions)), you
generally don't touch `resolve_policy_table()` at all — you just:

1. Add the new parameter's fallback to the relevant `defaults` list
   documentation for that module's `simulate_*()` function.
2. Add the parameter name to the `param_names` vector passed into that
   module's `resolve_policy_table()` call.
3. Optionally allow it to appear as a column in `policy_table` for
   group-level overrides — no extra code needed, since `resolve_policy_table()`
   automatically picks up any `param_names` entry present in `policy_table`'s
   columns.

Because unresolved parameters are silently dropped rather than erroring,
it's easy to typo a parameter name and have it quietly vanish. If a new
parameter doesn't seem to be taking effect, check the exact string match
between `param_names`, `defaults`, and `policy_table` column names first.

See [Validation Conventions](Validation-Conventions) for how
`validate_policy_table()` catches malformed `policy_params` before they
reach `resolve_policy_table()`.
