# Claude Reference - NEPSroutines

## Project Overview

NEPSroutines is an R package for scaling NEPS (National Educational Panel Study) competence data. It implements IRT (Item Response Theory) routines for 1PL and 2PL models with binary and polytomous responses.

## Key Source Files

| File | Purpose |
|------|---------|
| `R/irt_analyses.R` | Core IRT modeling functions |
| `R/data_preparation.R` | Data validation and preparation |
| `R/dif_analysis.R` | Differential item functioning |
| `R/dimensionality_analysis.R` | Dimensionality testing |
| `R/utils.R` | Utility and validation functions |
| `R/technical_report_*.r` | Quarto report generation |

## Core Functions

- `irt_analysis()` - Main IRT analysis entry point
- `dif_analysis()` - DIF testing
- `dim_analysis()` - Dimensionality analysis
- `mv_item()`, `mv_person()` - Missing value analysis
- `prepare_resp()` - Data preparation
- `create_scores()`, `create_suf()` - Score generation

## Development Conventions

### Documentation
- Uses roxygen2 - edit comments in R files, then run `devtools::document()`
- Never edit `man/*.Rd` files directly
- Markdown is enabled (`Roxygen: list(markdown = TRUE)` in DESCRIPTION):
  - `[fn()]` becomes a link to that function's help; `[pkg::fn()]` links across
    packages (the package must be in Imports/Suggests)
  - Backticks render as `\code{}`; `*`/`-` bullets become `\itemize{}`
  - Legacy Rd macros (`\code{}`, `\itemize{}`, `\describe{}`) still work and are
    passed through unchanged, so both styles can coexist

### User documentation (vignettes)

- All user-facing documentation lives in `vignettes/`; `getting_started.Rmd` is
  the entry point and links to the others (users reach it via `open_guide()`)
- When a change affects users (new/renamed/removed arguments, changed defaults
  or output), update the corresponding vignette in the same PR
- Vignettes are maintained by Jana - keep edits minimal and limited to what the
  code change requires; larger restructuring should be left to her

### Data sets

`data/` holds two separate families. They serve different purposes and are not
interchangeable:

| Files | Purpose | Used by |
|-------|---------|---------|
| `ex1`-`ex3` | Test data | `tests/`, roxygen `@examples` |
| `dat1`-`dat4` | Example data for package users | `vignettes/`, `inst/examples/` |

- Do not rename or change `dat1`-`dat4`, `inst/examples/`, or the vignettes that
  document them without asking Jana first - she maintains them
- `ex1`-`ex3` are coupled to the stored fixtures in `tests/testthat/fixtures/`;
  changing them invalidates saved model objects, not just test expectations
- `data-raw/ex.R` generates `dat1`-`dat4` only (despite its name); there is no
  generation script in the repository for `ex1`-`ex3`

### Testing
- Framework: testthat (edition 3)
- Test fixtures in `tests/testthat/fixtures/`
- Run with `devtools::test()`

### Dependencies
- Core: TAM (IRT), ggplot2, dplyr/tidyr, haven
- R version: >= 4.3.0

## Common Mistakes to Avoid

### R CMD check fixes (2026-02-19)

**MASS package error in examples**: `irt_analysis()` internally uses TAM which uses CDM which requires MASS via `CDM:::CDM_require_namespace("MASS")`. In R CMD check environments, MASS may be unavailable even though it's a recommended package. Fix: wrap examples calling `irt_analysis()`, `dif_analysis()`, or similar slow IRT functions in `\dontrun{}` (not `\donttest{}`, since `--run-donttest` also fails).

**`NEPSroutines:::` calls**: The package uses `NEPSroutines:::fn()` to call its own internal functions. This generates a NOTE in R CMD check. Fix: remove the `NEPSroutines:::` prefix entirely - internal functions are directly accessible within the package namespace.

**`.Rbuildignore` for directories with content**: The pattern `^dirname$` excludes the directory entry but NOT files inside it. Use BOTH `^dirname` AND `^dirname$` patterns (or use `usethis::use_build_ignore("dirname")` which adds `^dirname$` and test that files inside are excluded). Verified by inspecting the tarball with `tar -tzf`.

**Roxygen brace escaping**: In roxygen2 comments, curly braces `{` and `}` must be escaped as `\{` and `\}` to avoid "Lost braces" NOTEs in Rd files. Common cases: `y in {0, 1}` → `y in \{0, 1\}`. Inside a markdown code span the braces need no escaping: `` `{+-}` `` is fine.

**Markdown pitfalls in roxygen** (since markdown was enabled): a markdown list must be closed by a blank `#'` line, otherwise the following paragraphs are absorbed into the last bullet and concatenated without spaces. A `<` or `>` starting a line is read as a blockquote marker and silently dropped, and `<word>` is read as raw HTML and wrapped in `\if{html}{\out{}}` (invisible in PDF/text help). Put such text in backticks. After changing roxygen comments, skim `git diff man/` — mangling shows up there, not in `check()`.

**RoxygenNote version mismatch**: If installed roxygen2 version doesn't match `RoxygenNote` in DESCRIPTION, `devtools::check()` won't re-document. Update `RoxygenNote` in DESCRIPTION to match installed version before running `devtools::document()`.

**WrightMap/sfsmisc in Suggests**: they are reached only through TAM (`TAM::IRT.WrightMap()` in `wright_map()`; `sfsmisc::QUnif()` when `snodes > 0`, the default in `conduct_dim_analysis()`), so they sit in Suggests to avoid the "declared Imports not used" NOTE. Suggests does not guarantee installation: pair any such move with a `requireNamespace()` guard in the calling function, or users get an opaque error from inside TAM. A dependency reached only through another package is still yours to guard if that package merely Suggests it.

### CI test failures (2026-02-20)

**MASS not available in R CMD check tests**: CDM (via TAM) needs MASS without declaring it, so tests calling IRT functions fail in clean environments. Fix: keep `MASS` in Suggests and put `skip_if_not_installed("MASS")` before the affected test blocks.

**IRT fixtures store rounded summary tables**: the `irt_*.rds` fixtures were made with `digits = 2` (now 3), so their `summary` and `steps` tables differ from current output by up to 0.005. Assert regressions against the unrounded model objects (`xsi`, `se.xsi`, `model_fit`), not the rounded tables.

**macOS CI: magick::image_graph() crash (SIGABRT)**: on macOS ARM64 runners, text rendering into `magick::image_graph()` aborts the R process (missing FreeType fonts); `tryCatch` cannot catch it. Fix: `skip_on_os("mac")` for tests calling `Fig()` with a footnote or `FigWrightMap()`.

### Finding polytomous items (2026-11-27)

**`xsi` row names depend on the model type**: in a PCM2 model the step parameters are named `<item>_step<n>`, in a GPCM model `<item>_Cat<n>`. Code that finds polytomous items from `_step` names (as first drafted for #177) silently misses them in a GPCM model. Where the model type is not fixed, take polytomous items from the data instead, e.g. `apply(model$mod$resp, 2, max, na.rm = TRUE) > 1`.

### Editing CONTRIBUTING (2026-11-26)

**Knitting `CONTRIBUTING.Rmd` reformats the whole `CONTRIBUTING.md`** (local Pandoc changes list indents and wrapping). Fix: edit the `.Rmd`, make the same edit in the `.md` by hand (wrapped at 72 columns) and check `git diff --stat`. Re-knit only in a PR meant for the reformat.

### Asserting on IRT results (2026-08-06)

**Aggregate statistics can be blind to the regression that matters**: `wle_rel` is unchanged if WLEs are permuted, shifted or sign-flipped, so it does not guard against abilities being attached to the wrong persons. `irt_model()` filters persons with `only_valid()` before passing `ID_t` as `pid`, so such a misalignment would go unnoticed. Compare the WLEs matched on `pid`, and assert `pid` equals `resp$ID_t[resp[[valid]]]` against the input data, so the check survives regenerating the fixture (see `expect_wle_equal()` in `test-irt_analyses.R`). Before relying on a summary statistic, check which changes leave it invariant.

**Not every value in `$steps` comes from TAM**: the last step of each item is the negative sum of the rounded steps shown (#154), and the cells are formatted strings. Compare the parsed estimates with the fixture and assert that each item's steps sum to zero; do not compare the strings.
