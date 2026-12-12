# Vacancy Rates and Fair Market Rent Across U.S. Counties

Author: Mathew Scaria

This project asks how vacancy rates relate to 2-bedroom Fair Market Rent (FMR) across U.S. counties. Python pulls rent data from the HUD API and merges it with Census data. R then runs OLS regressions on the result.

## Research question and hypothesis

**Question:** How do vacancy rates affect Fair Market Rent? Vacancy and rent are tied to housing affordability, so the answer matters to policymakers, landlords, and renters.

**Hypothesis:** Low vacancy rates lead to higher rent, and high vacancy rates lead to lower rent.

## Variables

| Variable | Description | Source |
|---|---|---|
| `fmr_2bed` (dependent) | 2-bedroom Fair Market Rent, 2023 | HUD API |
| `vacancy_rate` (main variable) | Vacant housing units as a percent of all housing units | Census ACS 5-Year 2023 |
| `total_housing_units` | Total housing units in the county | Census ACS table B25002 |
| `median_income` | Median household income, in dollars | Census ACS table B19013 |
| `households_with_children` | Families with children under 18 | Census ACS table B11003 |

## Part 1: Data collection and cleaning (Python)

- Called the HUD `listStates` endpoint, then looped over every state to pull county-level 2-bedroom FMR for 2023, pausing 0.5 seconds between requests.
- Loaded four Census ACS CSVs, pulled the 5-digit county FIPS code out of each `geo_id`, and removed missing-data placeholders.
- Calculated `vacancy_rate = total_vacant / total_housing_units * 100`.
- Merged everything on FIPS code and dropped duplicate counties.
- Result: **3,211 counties across 51 states** (including DC) in `FinalProjectdataset.csv`.
- Made two histograms: median household income and Fair Market Rent.

Libraries: `requests`, `pandas`, `time`, `matplotlib`, `seaborn`.

## Part 2: Regressions (R)

Three OLS models using `lm()`, shown side by side with `stargazer`:

1. **Full sample** (n = 3,211): rent on vacancy rate, total housing units, median income, and households with children.
2. **High-income counties** (n = 248): the same model for counties with median income above $90,000.
3. **Preferred model** (n = 3,211): log rent on vacancy rate, total housing units, log median income, and households with children. Income is logged because an extra dollar of income likely matters more at lower income levels.

## Results

| | Full sample | High-income counties | Preferred (logs) |
|---|---|---|---|
| Vacancy rate | 1.323*** | 4.872** | 0.001* |
| Adjusted R-squared | 0.612 | 0.365 | 0.616 |
| Observations | 3,211 | 248 | 3,211 |

Significance: *** p<0.01, ** p<0.05, * p<0.1.

- **The hypothesis was not supported.** In the full sample, a 1 percentage point higher vacancy rate goes with about $1.32 higher 2-bedroom rent, holding the other variables fixed. That is the opposite direction from the hypothesis.
- The vacancy coefficient is larger in high-income counties (about $4.87), but that sample is much smaller.
- In the preferred model, a 1 percentage point higher vacancy rate goes with about 0.05% higher rent, and it is only significant at the 10% level.
- Income is the strongest predictor. In the preferred model, a 10% higher median income goes with about 6% higher rent (log income coefficient 0.597).
- The models explain about 61% of the variation in rent across counties in the full sample.

## Limitations

- These are associations, not causal effects. Omitted factors such as location and local regulation could drive both rent and vacancy.
- The positive vacancy coefficient may be because the vacancy measure counts all vacant units, including seasonal and vacation homes, not just units available for rent. I did not test this.
- `total_housing_units` counts all housing units, not only rental units.
- Data covers one year (2023) because the Census files used end at 2023.
- The high-income model uses only 248 counties, so its estimates are less precise.

## Files

| File | Purpose |
|---|---|
| `Python API Data Extraction.ipynb` | Pulls HUD data, cleans Census data, builds the final dataset, makes histograms |
| `FinalProjectdataset.csv` | Final merged county-level dataset |
| `OLS Regressions.Rmd` | R code for the three regressions and the results table |
| `RStudio OLS Regressions.html` | Rendered R output |
| `ACSDT5Y2023.B19013-Data.csv` | Census median household income |
| `ACSDT5Y2023.B25002-Data.csv` | Census total housing units |
| `Vacany.csv` | Census vacant housing units |
| `Householdswithchildren.csv` | Census families with children |

## How to reproduce

1. Get a free API token from HUD USER (huduser.gov) and put it in the `API_Key` variable in the notebook. Do not commit the key.
2. Keep the Census CSVs in the same folder as the notebook.
3. Run the notebook to create `FinalProjectdataset.csv`.
4. Open `OLS Regressions.Rmd` in RStudio and knit it to reproduce the regressions.

## Data sources

- HUD USER Fair Market Rent API
- U.S. Census Bureau, American Community Survey 5-Year Estimates, 2023