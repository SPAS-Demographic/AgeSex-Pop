# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**SPAS (Sub-National Population by Age and Sex)** — A public-domain collection of 1,800+ sub-national age-sex distribution datasets spanning the 1970s to present. Compiled from international demographic data programs (DHS, IPUMS-I, IHGIS, NSO, USCB, MICS, WFS, REDATAM). The project is affiliated with CUNY Institute for Demographic Research and collaborators at Stony Brook, CU Boulder, JRC, CIESIN, and Bristol.

Citation: Montgomery et al. (2026), "Subnational Population and Administrative Spatial (SPAS) Data Collection."

## Repository Structure

- **README.md** — Public-facing repo description. The "Data Sources" section is intentionally commented out (HTML comments), pending finalization from `SPAS_Documentation_JRC_V1.docx`.
- **articles/** — Git-ignored. Contains project papers (PDFs), split-PDF reading notes, and `READING_LOG.md` summarizing key papers.
- **local/** — Git-ignored. Contains working documents (`DASHBOARD.md` with project task tracking) and local copies of papers/reports.
- **LICENSE** — Modified BSD (code) + CC-BY 4.0 (data), copyright 2013 AEA.

No code or data files are in the repo yet. GeoPackage (.gpkg) files with vector geometries and age-sex attribute tables will be added when ready.

## Key Context for Editing

- The README Data Sources section (lines ~11-33) is commented out with `<!-- -->` and should stay commented until the documentation reference document is finalized.
- The README has TODO markers for naming conventions, age-group definitions, variable schemas, and example filenames — these are placeholders awaiting the JRC documentation.
- `local/DASHBOARD.md` tracks pending tasks and project status (not version-controlled).
- The `articles/READING_LOG.md` indexes reading notes from split-PDF analysis of three key project papers (PAA 2025 paper, PAA 2025 slides, Interim Technical Report 2024).

## Data Format

Datasets will be GeoPackage (.gpkg) containing vector geometries of sub-national boundaries with population counts/percentages by age group and sex. Boundaries are preserved in original year-specific form (no harmonization). Spatial gridding uses GHSL built-up land rasters (100m², 1975-present).
