# AzyreAC Doxygen

This repository/folder contains the Doxygen configuration used to generate API
documentation for the main project:

- Source project: https://github.com/AnarchDevelopment/AzyreAnticheat.git

## Purpose

Generate Doxygen documentation for each commit made in `AzyreAnticheat.git`.

## Local generation

1. Install Doxygen (https://www.doxygen.nl/).
2. From this folder, run:

   doxygen Doxyfile

Generated HTML output will be placed in `build/html/`. This output is committed
to this repository so it can be published as a website.

## Publishing with GitHub Pages

You do **not** need a `gh-pages` branch. In this repository go to
**Settings → Pages** and set:

- **Source:** `Deploy from a branch`
- **Branch:** the branch where docs are pushed (e.g. `main` or `master`)
- **Folder:** `/build/html`

Alternatively, if you prefer the classic `gh-pages` workflow, create that
branch and point Pages at it; the workflow can be adjusted to push there
instead.

## Configuration notes

- `Doxyfile` reads source from `../src` (and also includes `../README.md` and
  `../plugin.yml` as project context).
- Update `PROJECT_NUMBER` in `Doxyfile` (or override it via env/CI) to match the
  commit/tag being documented.
