# Methodology: Georgia Rural Education Equity Dashboard

## Overview

This document describes the data sources, processing decisions, index construction, and known limitations of the Georgia Rural Education Equity Dashboard. The dashboard produces a composite equity index for each of Georgia's 180 public school districts, designed to identify where geographic, economic, and infrastructural disadvantages overlap to constrain educational opportunity.

All data, code, and outputs are publicly available in this repository. The analysis is fully reproducible from the raw data files using the notebooks in the notebooks/ directory.

---

## Research Question

Which Georgia school districts face the greatest compounding disadvantage across rural isolation, instructional funding, child poverty, and broadband access — and where are they geographically concentrated?

---

## Data Sources

### 1. NCES CCD Nonfiscal Directory — SY 2024-25
- District identifiers, names, and state codes
- Used as the master list of active Georgia public school districts

### 2. NCES EDGE Geographic Data — SY 2024-25
- Locale codes (12-category urban-centric classification)
- PCT_RURAL41, PCT_RURAL42, PCT_RURAL43 (rural area percentages)
- LAT/LON coordinates for each district

### 3. NCES F-33 Finance Survey — SY 2021-22
- E13: instructional expenditure
- MEMBERSCH: student enrollment
- Per-pupil instructional spending calculated as E13 / MEMBERSCH
- Note: Fiscal data lags nonfiscal by 2-3 years due to federal reporting requirements

### 4. Census ACS 5-Year Estimates — 2018-2022
- Table B17001: poverty status (child poverty rate)
- Table B28002: internet subscriptions (broadband access rate)
- Geography: unified school districts, Georgia (FIPS 13)

### 5. Census TIGER/Line Shapefiles — 2022
- Unified school district polygons for Georgia
- Used for choropleth map rendering

---

## Data Processing

### District Filtering

The following were excluded from the analysis:
- Rows with MEMBERSCH coded as -1, -2, or -3 (NCES not-applicable codes)
- Rows with E13 coded as -2
- Districts with names containing Specialty, Charter, RESA, Correction, or Juvenile

After filtering: 180 regular Georgia school districts remain.

### Dataset Joining

All datasets joined on LEAID (7-digit district identifier) using inner joins. Census district ID reconstructed as state FIPS (2 digits) + district ID (5 digits) to match NCES format.

---

## Composite Equity Index

Higher score = more disadvantaged. All components normalized to 0-1 using Min-Max scaling.

### Component 1: Rural Isolation Score — 30% weight

rural_pct = PCT_RURAL41 + PCT_RURAL42 + PCT_RURAL43

Normalized and flipped so higher value = more rural = more disadvantaged.

Rationale: Rural isolation drives teacher shortages, distance from resources, and limited tax base. Continuous rural percentage captures heterogeneity within the rural classification better than a binary flag.

### Component 2: Funding Disadvantage Score — 30% weight

per_pupil_instr = E13 / MEMBERSCH

Normalized and flipped so lower funding = higher score = more disadvantaged.

Rationale: Instructional expenditure measures money reaching classrooms directly. Total per-pupil spending was avoided because small rural districts have artificially high totals due to fixed administrative costs spread across few students.

### Component 3: Child Poverty Score — 25% weight

poverty_rate = B17001_002E / B17001_001E

Normalized so higher poverty = higher score = more disadvantaged.

Rationale: Poverty affects learning through food insecurity, housing instability, and reduced access to enrichment. It also correlates with local tax base, compounding the funding inequity in Component 2.

### Component 4: Broadband Access Score — 15% weight

broadband_rate = B28002_004E / B28002_001E

Normalized and flipped so lower access = higher score = more disadvantaged.

Rationale: Broadband is essential for homework, college applications, and digital learning. Weighted lowest because it partially overlaps with rural isolation. Census ACS data used instead of FCC data due to known FCC over-reporting issues.

### Final Formula

equity_index = (rural_score x 0.30) + (funding_score x 0.30) + (poverty_score x 0.25) + (broadband_score x 0.15)
equity_index = equity_index x 100

---

## Known Limitations

- Fiscal data is from 2021-22; nonfiscal from 2024-25 due to reporting lag
- All scores normalized within Georgia — not comparable to national benchmarks
- Component weights reflect analytical judgment, not empirical optimization
- Charter schools, RESAs, and specialty programs excluded
- ACS broadband data is survey-based and carries margin of error for small districts

---

## Reproducibility

Run notebooks in this order:
1. 01_explore_ccd.ipynb
2. 02_merge_datasets.ipynb
3. 03_build_equity_index.ipynb
4. 04_generate_map.ipynb

---

## Citation

Rwandashi, E. (2026). Georgia Rural Education Equity Dashboard. GitHub. https://rwandashi.github.io/Rural-Education-Equity/
