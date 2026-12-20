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

Generated HTML output will be placed in `docs/`. This output is committed to
this repository so GitHub Pages can serve it directly.

## Automatic publishing

The workflow in `AzyreAnticheat.git` (`.github/workflows/doxygen.yml`) runs on
every push to `main`, generates the docs with this `Doxyfile`, and pushes the
result to this repository's default branch. GitHub Pages is configured to
serve the `/docs` folder of that branch, so the site updates automatically.

## GitHub Pages

Pages is enabled with:

- **Source:** `Deploy from a branch`
- **Branch:** `master`
- **Folder:** `/docs`

No `gh-pages` branch is needed.

## Configuration notes

- `Doxyfile` reads source from `../src` (and also includes `../README.md` and
  `../plugin.yml` as project context).
- Update `PROJECT_NUMBER` in `Doxyfile` (or override it via env/CI) to match the
  commit/tag being documented.
