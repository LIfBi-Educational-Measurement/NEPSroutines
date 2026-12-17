# NEPSroutines 1.3.1 (development version)

## Changed default

* `dif_analysis()`, `summarize_dif_analysis()`, `dif_summary()` and
  `print_dif_summary()` now list items as showing problematic DIF from an
  absolute DIF of 0.4 logits on, instead of 0.5 (`dif_threshold = 0.4`). More
  items can be listed than before. Only the printed list changes, not the
  saved results. Set `dif_threshold = 0.5` for the old list (#197).

## Changes to printed output

* `irt_analysis()` now prints a clearer summary (via `print_irt_summary()`):
  it adds a table with summary statistics for item fit, also flags items as
  problematic based on aQ3 and rit, and orders the statistics under bold
  headings and subheadings (#193). It also states that all results come from
  the 1PL/PCM model (#209).
* The IRT summary no longer says "within dichotomous items" for the
  percentage of correct responses. If there are polytomous items, it names
  them and explains that their percentage is the mean item score relative to
  the highest observed score (#196, closes #177).
* `dis_analysis()` now prints a clearer distractor summary (via
  `print_dis_summary()`), with additional headings, bold (sub)headings and
  better spacing (#198). Bold headings print as plain text in knitted
  documents and logs (#205).
* `dif_analysis()` prints bold (sub)headings and explains the direction of
  the main effect (#197).
* `dim_analysis()` prints subheadings in bold and a note on when a
  unidimensional model can be assumed (#201).
* `mv_item()` and `mv_person()` print additional headings and explanations,
  with headings and missing types in bold (#214).

## Bug fixes

* `TblCode()` now prints `irtmodel = "1PL"` instead of `irtmodel = "PCM2"` in
  the appendix syntax for tests with only dichotomous items (Rasch model). The
  estimates were not affected, only the printed model name (#186, closes
  #142).
* The technical report skeleton now passes the number of the item-parameter
  table to `FigWrightMap()` for each domain. Reports for mathematics and
  digital competence previously cited Table 5 instead of Table 4 in the Wright
  map note. Reports created before this fix are not updated: change the
  `FigWrightMap()` call in existing mathematics and digital competence reports
  to `tbl = 4` by hand (#182, closes #131).
* `TblCode()` now uses `TAM::msq.itemfit()` instead of `TAM::tam.fit()` in
  the appendix syntax. The syntax now reproduces the item fit reported by the
  package; `tam.fit()` is simulation-based and gave different values in each
  run (#192, closes #152).
* `TblCode()` printed scoring rules with numbers of 10 or more wrongly in the
  appendix syntax (e.g. `10=9` as a recode of 10 to 19). `TblDif()` left
  cells empty for estimates of 10 or more, and a whole column empty if one
  estimate was -10 or less (#190, closes #189).
* `steps_analysis()` printed the constrained last step of an item in
  scientific notation when the other steps summed to almost zero, and
  `TblSteps()` then showed it as e.g. 5.55 instead of 0.00. The value is now
  rounded, and the printed steps of an item sum to exactly zero (#187,
  closes #154).
* The `descriptives` table of `dis_summary()` (saved by `dis_analysis()` as
  `distractors_summary.xlsx`) could show a wrong SD, median or mean for the
  correct responses, sometimes with a warning. The printed summary was not
  affected. In the example data the SD changes in the third decimal
  (#219, closes #212).
* `citation("NEPSroutines")` now lists all five authors, in the order of
  `DESCRIPTION`, and prints the year again (#203).
* The report bibliography (`survey_paper.bib`) was corrected against DOIs,
  publisher pages and the NEPS Survey Paper list. Five citation keys changed:
  `Adams2023` to `Adams2022`, `Gnambs2024a`/`b` to `Gnambs2025a`/`b`,
  `Lockl2026` to `Lockl2027` and `Senkbeil2026` to `Senkbeil2027`. Existing
  reports keep their own copy of the file; update the keys only if you
  replace it with the new version (#217, closes #129).

## Documentation

* Added example scripts for data preparation (`dat1` to `dat4`) as R Markdown
  files with rendered HTML output (#184).
* The example scaling scripts explain each step and refer to the vignettes
  (#204).
* The README now describes only the installation option that builds the
  vignettes (#171).
* Fixed argument, column and help-page names in the vignettes (#223).
* The `dimensionality_analyses` vignette now says that the integration uses
  quasi-Monte Carlo nodes, which are deterministic (#192).
* Added this `NEWS.md` (#202).

## Internal

* Updated CONTRIBUTING with the release step that builds a package with
  vignettes (#172), the release process (#180) and rules for using AI (#233,
  closes #224).
* Rearranged the DESCRIPTION file (#170).
* Changed the author order.
* Added the 2027 roadmap, the release checklist and changes to the agent
  workflow (#175, #183, #191), and updated the roadmap (#200, #215, #216,
  #226, #229, #230, #232).
* Added a guideline for short documentation (#221) and cleaned up `dev/`
  (#222).
* Removed a `TblPars()` footnote that never printed (#218, closes #195).

# NEPSroutines 1.3.0

## License

* Changed the license from GPL-2 to MIT.
* Added a LICENSE file.

## Documentation

* Added a README file.
* Added package documentation (`?NEPSroutines`).
* Added vignettes that guide users through the scaling process.
* Added example data and scripts.

## Functionality

* Added a function to score highlighting items.
* Response categories can now be collapsed with user-supplied rules.
* The percentage correct is now also calculated for polytomous items.
* Fixed a bug in the steps analysis of polytomous IRT analyses (the SE was
  reported slightly wrong).
* Improved error and warning messages.
* Improved the printed output of functions.
* Changed the default color palette in the missing value functions.
* Fixed bugs in and improved the output of the technical report functions.
* Removed unnecessary package dependencies (WrightMap, sfsmisc, colormap,
  tibble, Hmisc, psych, rlang, tidyr).

## Internal

* Added a CONTRIBUTING file.
* Cleaned the repository (e.g., removed stale files and moved other files in
  line with package best practices).
* Added simulated data to improve automatic testing.
* Added comprehensive unit tests.
* Added internal helper functions.
* Deprecated `NEPSroutines:::` calls throughout the package.
* Removed stale linking code.
* Incorporated Claude and Copilot in the development process.
* New package author: Matthias Kloft.
* New contributor: Rachael Kyalo.

# NEPSroutines 1.2.1

* Implemented imputation for missing subitems in `pc_scoring()`.
* Improved the Wright map in the IRT analysis.
* Fixed bugs in the technical report scripts and in the distractor analysis.

# NEPSroutines 1.2.0

* Renamed the package from "scaling" to "NEPSroutines".
* Extended the package to also accommodate multistage tests.
* Added Quarto scripts for creating technical reports with the package.
* Minor bug fixes and improvements.

# NEPSroutines 1.1.1

Minor bug fixes and changes to:

* function arguments in `grouped_irt_analysis()`,
* output in `mvi_analysis()` and `collapse_response_categories()`,
* fixed IRT parameters in `irt_analysis()` and `create_scores()` and the
  corresponding function arguments.

# NEPSroutines 1.1.0

* Minor bug fixes and some improvements in data preparation, missing value
  plots, IRT analysis, DIF analysis, and score and SUF creation.
* Added a color argument to the missing value plots.
* Adjusted the correction for position effects in score creation.
* Minor changes to the output of the IRT and DIF analyses.

# NEPSroutines 1.0.1

* Small bug fixes and improvements in data preparation, descriptives, missing
  value analysis, and IRT analysis.

# NEPSroutines 1.0.0

* First version of the NEPSroutines package for users.
