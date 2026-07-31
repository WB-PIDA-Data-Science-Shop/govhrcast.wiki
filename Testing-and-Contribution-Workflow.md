# Testing and Contribution Workflow

> **Status: stub.** This page needs to be filled in once the `tests/`
> directory is available. What's confirmed from `DESCRIPTION` so far:

- Testing framework: **testthat, edition 3** (`Config/testthat/edition: 3`
  in `DESCRIPTION`).
- `Suggests` includes `testthat (>= 3.0.0)`, `future`, `future.apply`,
  `govhr`, `bslib`, `bsicons`, `DT`, `plotly`, `pkgload` — some of these
  (`bslib`, `bsicons`, `DT`, `plotly`) suggest a Shiny-app-adjacent test or
  example surface beyond pure unit tests.
- The package depends on a companion package, `govhr`, installed from
  GitHub (`Remotes: WB-PIDA-Data-Science-Shop/govhr`) — contributors will
  need this installed (e.g. via `pak::pak()` or `remotes::install_github()`)
  before tests will run, since several functions call `govhr::` directly
  (e.g. `govhr::detect_personnel_event()` in `exit_core.R`).

## To do once test files are shared

- [ ] Document the actual test file organization (one file per module? per
      function?) and naming convention.
- [ ] Document any test fixtures/synthetic data used, vs. reliance on the
      bundled `bra_hrmis_*` datasets.
- [ ] Document what a PR is expected to include before review (passing
      `R CMD check`, new tests for new functions, roxygen regenerated).
- [ ] Note any coverage expectations or CI configuration if one exists.
