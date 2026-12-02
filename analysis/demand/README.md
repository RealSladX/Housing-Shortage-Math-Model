# Demand data exploration — MATH 636 Housing DDE

**Scope:** One modest, descriptive link between California housing-market data and the team's model. This analysis is **not** an observed housing shortage, a fitted demand curve, or parameter calibration.

## Files

- `notebooks/acs_county_demand_check_2025.ipynb` — reproducible analysis using the local CSV (no internet required).
- `data/acs_2025_ca_29county_excerpt.csv` — the 29 California counties for which source-table rows were located for all three tables. This excerpt is **not** all 58 counties.
- `figures/acs_29county_demand_check.png` — report-ready preview; recreated in `results/` when the notebook runs.
- `tables/acs_29county_results.csv` — main descriptive correlation results.
- `REPORT_SECTION.md` — optional short passage for the final report and slide discussion.

## Variables and result

Using 2025 ACS 1-Year Detailed Tables, define for each county c:

- `young_adult_child_share` = B09021_E012 / B09021_E008: age 18–34 adults **who are a child of the householder**, divided by all age 18–34 people living in households. It does not measure intention to form a new household and misses some people living with parents.
- `market_vacancy_share` = (B25004_E002 + B25004_E004) / B25002_E001: units vacant **for rent or for sale only**, divided by total housing stock. It is not the same as affordable housing availability.

Among the 29 matching county records: Pearson r about **-0.122** (ordinary Pearson p about **0.528**) and Spearman r about **-0.202**. All statistics are descriptive, not ACS-design-adjusted inference and not a model calibration. A weak correlation does **not** invalidate the DDE theory. It shows that these two available indicators are insufficient to identify D(t).

## Data sources and important verification caveat

Original Census 2025 ACS table-based 1-year summary-file tables:

- https://www2.census.gov/programs-surveys/acs/summary_file/2025/table-based-SF/data/1YRData/acsdt1y2025-b09021.dat
- https://www2.census.gov/programs-surveys/acs/summary_file/2025/table-based-SF/data/1YRData/acsdt1y2025-b25002.dat
- https://www2.census.gov/programs-surveys/acs/summary_file/2025/table-based-SF/data/1YRData/acsdt1y2025-b25004.dat
- Definitions: https://api.census.gov/data/2025/acs/acs1/groups/B09021.html and https://api.census.gov/data/2025/acs/acs1/groups/B25004.html

The underlying CSV fields were **manually transcribed** from Census table-based summary-file text rows in an earlier research step. The eight counties that overlap a previously assembled preview were cross-checked field by field, and all 29 rows pass uniqueness and accounting checks. **Independent automated field-by-field verification of all 29 rows against the original Census text has not yet been completed.** The notebook has an optional `RUN_ONLINE_SOURCE_CHECK` cell (off by default) that can perform this verification using internet access before the numbers are published as final.

The full 29 matched counties are not a random sample of the 58 California counties. ACS estimates have sampling error, and simple correlation p-values ignore that sampling design. The two variables are cross-sectional proxies, not a dynamic demand series D(t), so do not merge them numerically into the team's national DDE without a separate model and units reconciliation.

## Running

In the GitHub repository, keep this whole `analysis/demand/` folder together, open `analysis/demand/notebooks/acs_county_demand_check_2025.ipynb` from JupyterLab, then Run All Cells. The notebook locates the CSV by searching upward from Jupyter's working directory, computes the figures/tables in `analysis/demand/results/` (gitignored), and does not modify the team's `model.py`, `stability.py`, `bifurcation.py` or source data.
