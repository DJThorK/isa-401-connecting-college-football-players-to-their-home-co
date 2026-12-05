# Connecting College Football Players to Their Home Communities

## Summary
We are Dalton Kane, Peter Franz, and Jacob Farmer, and we completed this project for ISA 401. We combined FBS roster information, CollegeFootballData statistics, and Census community characteristics to explore football, geography, economic conditions, and performance. Our R workflow covers acquisition, cleaning, player and hometown matching, and validation. Tableau workbooks contain our visual exploration and presentation. The documented scope is 2026 rosters from 139 schools across 11 conferences, linked where possible to ACS 2024 five-year estimates. The code ships verbatim; this README does not imply that it has been changed or independently rerun.

## Repository layout

### code
- `code/01_acquire.Rmd`: roster acquisition code, including parsers for different school website layouts.
- `code/02_clean.Rmd`: source cleaning, category standardization, and statistical unit labels.
- `code/03_merge.Rmd`: player matching, Census hometown matching, and merged-data checks.
- `code/04_validate.Rmd`: validation rules and checks.

### report
- `report/data_dictionary.md`: field definitions, units, sources, and missing-value meanings.
- `report/README.md`: supplied dataset documentation.
- `report/01_acquire.html`, `report/02_clean.html`, and `report/03_merge.html`: rendered workflow reports.
- `report/04_validate_before_fixes.html` and `report/04_validate_after_fixes.html`: saved validation reports for comparison. Their names alone do not establish that every issue was resolved.

### other
- `other/Final_Presentation.twbx`: final presentation workbook.
- `other/Final_Figures.twbx`: final figures workbook.
- Additional Tableau workbooks cover transfer comparisons and community characteristics.

## How to run or review
1. For a read-only review, open the HTML reports in a browser. No R execution is needed.
2. Open `other/Final_Presentation.twbx` in a compatible Tableau application to review the presentation. Check workbook data connections if prompted.
3. To execute the R workflow, use R with R Markdown support. Install the packages referenced by the notebooks, including readr, dplyr, tidyr, tidyselect, stringr, stringi, purrr, tibble, rvest, xml2, knitr, tidycensus, and countrycode. Browser-based acquisition also needs Chrome and its supporting R tooling.
4. Configure the expected CFBD_API_KEY and CENSUS_API_KEY environment variables without committing credentials.
5. Review the notebooks' input locations and working-directory assumptions before execution. They expect local raw and processed data locations that are not included among the published paths. The published bundle alone should not be assumed to reproduce the complete workflow.
6. Run acquisition, cleaning, merging, and validation in that order, preserving the within-notebook chunk order. Live roster pages can change between runs.

## Interpretation notes
We retain missing statistics and unmatched geographies as missing values. Hometown attributes may describe a place, county subdivision, or county, as recorded by the match-level field. Community-level characteristics should not be interpreted as an individual player's household circumstances.

## Suggested improvements
- Aggregate performance measures and develop comparable scales for different statistics.
- Review similar-name player matches and ambiguous hometown assignments.
- Publish match coverage and validation outcomes with each analysis.
- Verify that per-capita comparisons include communities with zero players.