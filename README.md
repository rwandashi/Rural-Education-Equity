# Georgia Rural Education Equity Dashboard

An interactive, public-facing dashboard that visualizes educational inequality across Georgia's 180 public school districts using a composite equity index built from four federal datasets.

**[View the Live Dashboard](https://rwandashi.github.io/Rural-Education-Equity/)**

## The Problem

Rural education inequality in Georgia is well-documented but the evidence sits fragmented across federal databases in formats requiring significant technical expertise to access. This dashboard merges four federal datasets into a single composite equity index and places it on an interactive map.

## Equity Index Components

- **Rural Isolation (30%)** — percentage of district area classified as rural by NCES
- **Instructional Funding Gap (30%)** — per-pupil instructional expenditure from NCES F-33
- **Child Poverty Rate (25%)** — household poverty from Census ACS
- **Broadband Access Gap (15%)** — household broadband subscription rate from Census ACS

## Key Findings

- 118 of Georgia's 239 districts (49%) are classified as rural
- The 10 most disadvantaged districts are all in south and southwest Georgia
- A 44 percentage point broadband gap exists between best and worst connected districts
- Per-pupil instructional spending ranges from $2,865 to $14,307

## Tech Stack

Python, pandas, geopandas, scikit-learn, folium — hosted on GitHub Pages

## Data Sources

- NCES CCD Directory 2024-25
- NCES EDGE Geographic Data 2024-25
- NCES F-33 Finance Survey 2021-22
- Census ACS 5-Year Estimates 2018-2022
- Census TIGER/Line Shapefiles 2022

## Methodology

See [docs/methodology.md](docs/methodology.md) for full details on index construction, data processing, and known limitations.

## Author

Rwandashi Eugene — Emory University
