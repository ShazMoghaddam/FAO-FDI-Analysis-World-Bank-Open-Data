# Changelog

All notable changes to this project are listed here. Versions are dated by month, like `v2026.11`.

## Unreleased

- bezel-charts is now pinned to exactly 1.12.0 instead of a minimum version. The checks redraw every chart
  and compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests.
  Future upgrades come as a Dependabot pull request, with the charts redrawn on that branch before merging
- Charts redrawn with Bezel Charts 1.12.0. The numbers are unchanged; only small drawing details differ
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts 1.12.1, so a fix there reaches every project
- Dependabot now gives bezel-charts a pull request of its own, checked monthly, and groups the other packages
  and the GitHub Actions
- The checks can be run by hand from the Actions tab
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before

## v2026.11 · November 2026

A full rebuild, from a single notebook into a tested, reproducible analysis.

### Fixed

- The first version summed current-dollar and constant-2015 rows together, so every total was roughly double. All
  money now uses constant 2015 prices, and a test stops the two being combined again
- Comparing all reporting countries made changes in coverage look like changes in investment. The trend now follows
  only countries that reported every year from 2005 to 2021
- The France model trained on mixed units with a random split. It is replaced by a test that predicts each year from
  earlier years only

### Added

- A findings report with seven findings, every number worked out from the data
- Eight charts and three headline tiles, all drawn with [bezel-charts](https://pypi.org/project/bezel-charts/)
- Tidy data, a continent lookup and a record of sources in `data/`
- Tests, an automatic check on every pull request, Dependabot and a security policy
- Social preview image in `assets/social-preview.png`

### Changed

- New folder structure: `data/`, `findings/`, `notebooks/`, `charts/` and `tests/`
- README rewritten around the findings
- Notebook rewritten and moved to `notebooks/fdi_analysis.ipynb`

## January 2026

- First version: one notebook and the raw CSV
