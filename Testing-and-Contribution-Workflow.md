# Testing and Contribution Workflow

Testing framework: **testthat, edition 3** (`Config/testthat/edition: 3` in
`DESCRIPTION`). Run the full suite with `devtools::test()` or
`testthat::test_dir("tests/testthat")`; run one file with
`devtools::test_active_file()` or `testthat::test_file()`.

The package depends on a companion package, `govhr`, installed from GitHub
(`Remotes: WB-PIDA-Data-Science-Shop/govhr`) — contributors need this
installed (e.g. via `pak::pak()` or `remotes::install_github()`) before
tests will run, since several functions call `govhr::` directly (e.g.
`govhr::detect_personnel_event()` in `exit_core.R`).

## Test file organization

One file per source file, following the same `*_core.R`/`*_update.R`/
`simulate_*.R` split as the source itself:

```
test-retirement_core.R      test-hiring_core.R      test-movement_core.R      test-allowance_core.R
test-retirement_update.R    test-hiring_update.R    test-movement_update.R    test-allowance_update.R
test-retirement_pension.R
test-simulate_retirement.R  test-simulate_hiring.R  test-simulate_promotions_transfers.R  test-simulate_allowances.R
```

Plus cross-cutting files that aren't tied to one module:
`test-utils.R`, `test-validation.R`, `test-salary_scale_utils.R`,
`test-simulate_horizon.R` (the `simulate_scenario()`/`simulate_horizon()`
integration tests, organized into lettered "Block A/B/C…" sections as the
file has grown).

**Exit is the exception, again.** There is no `test-exit_core.R` or
`test-exit_update.R` — only `test-simulate_exits.R`, an integration-only
test file. This matches the same gap already noted in
[Architecture Overview](Architecture-Overview) (no `check_exit_inputs()`)
and [Validation Conventions](Validation-Conventions) — exit consistently
gets less dedicated scaffolding than the other modules. If you're adding
exit tests, matching the other modules' file split would close two gaps at
once, not just add coverage.

## Fixtures: synthetic data, not the bundled datasets

Unit tests build small, hand-constructed `data.table`s via a `make_*()`
helper function defined near the top of the test file (e.g. `make_scale()`
in `test-salary_scale_utils.R`, `make_horizon_state()` in
`test-simulate_horizon.R`, `make_resolve_contract_dt()` in
`test-allowance_core.R`) — small enough that the expected result can be
computed by hand and asserted exactly, rather than approximately.

The bundled `bra_hrmis_*` datasets are **not** used inside the automated
test suite. They're for roxygen `@examples` (wrapped in `\dontrun{}`, since
they depend on lazy-loaded data and are meant to be read/run manually) and
for interactive verification scripts in `spielplatz/functiontesting/` (one
file per module, e.g. `allowances_horizon_wiring.R`) — useful for exploring
a function's behavior against real data or reproducing a bug, but not
something `devtools::test()` runs. If you're verifying a fix against real
data, that's the right place for the script, not a new automated test.

## What a PR is expected to include

Before opening a PR (or asking for review), per the required workflow order
in `CLAUDE.md`:

- [ ] `devtools::test()` passes: **0 errors, 0 warnings, 0 skipped** — not
      just "no failures." A warning or a skip is treated as a blocker, not
      noise to leave for later.
- [ ] `devtools::check()` passes clean: 0 errors, 0 warnings. Notes get
      reviewed on a case-by-case basis (e.g. a note about a hidden `.claude`
      directory being picked up is a packaging hygiene issue, not a code
      problem) rather than being an automatic blocker, but don't assume a
      note is fine without checking what it's actually flagging.
- [ ] `devtools::document()` has been run and `man/`/`NAMESPACE` are
      regenerated — never hand-edit either, they're both roxygen-generated.
- [ ] New tests for new functions, and updated tests for any changed
      function whose existing tests encoded the old behavior (a test
      failure from an intentional interface change needs the test updated
      to match, not the change reverted).
- [ ] Roxygen only added/updated *after* tests are clean (see the
      Propose→Implement→Test→Document→Wiki order in `CLAUDE.md`) — it
      should never describe behavior that hasn't been verified by a
      passing test.

## CI

`.github/workflows/R-CMD-check.yaml` runs `rcmdcheck` across macOS,
Windows, and Ubuntu (release, devel, oldrel-1). `test-coverage.yaml` runs
`covr` and uploads to Codecov. Both run on the same triggers as any other
GitHub Actions workflow in the repo — check the workflow files directly for
the exact trigger conditions rather than assuming push-vs-PR behavior.
