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

Generated HTML output will be placed in `build/html/`.

## Configuration notes

- `Doxyfile` reads source from `../src` (and also includes `../README.md` and
  `../plugin.yml` as project context).
- Update `PROJECT_NUMBER` in `Doxyfile` (or override it via env/CI) to match the
  commit/tag being documented.
