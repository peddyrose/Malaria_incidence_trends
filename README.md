# Malaria Incidence Trends: Nigeria

**Author:** Babatunde Fathia Oyindamola
**Portfolio:** [datascienceportfol.io/bfathia333](https://www.datascienceportfol.io/bfathia333)

## Project Overview

This project analyzes malaria incidence trends in Nigeria using data preparation, statistical analysis and interactive visualization. The aim is to identify patterns and trends in malaria incidence, mortality, prevalence, prevention measures, seasonality and demographic groups.

The work uses two datasets: a cleaned real-data workbook built from three public sources, and a synthetic LGA-level dataset generated for dashboarding and analysis practice. Both are described below.

## Project Deliverables

| # | Deliverable | File | Description |
|---|-------------|------|-------------|
| 1 | Malaria Incidence Dataset | `1. Malaria Incidence Dataset.xlsx` | Cleaned and prepared data used for the analysis and dashboard. |
| 2 | One-Page Insight | `2. Malaria Incidence One Page Insight.docx` | Summary of key findings, observations, limitations and recommendations. |
| 3 | Interactive Dashboard | `3. Malaria Incidence Dashboard Link.docx` | Link to the Power BI dashboard with interactive charts, KPIs and filters. |

**Dashboard link:** _add your published Power BI URL here_

## Tools Used

- **Microsoft Excel** for data cleaning and preparation
- **Power BI** for analysis and the interactive dashboard
- **DAX** for measures and KPI calculations

## How to Navigate

1. Start with the One-Page Insight for a quick overview of the findings.
2. Review the dataset for the underlying data.
3. Use the dashboard link to explore the analysis interactively.

---

## Data

### Dataset A: Real data (cleaned and joined workbook)

**Sources:** World Bank / Africa Malaria, WHO Global Health Observatory (GHO), and Malaria Atlas Project (MAP).

| Sheet | Contents |
|-------|----------|
| `Master_Joined` | The single cleaned table, one row per year (2000-2024), with all three sources joined on Year. |
| `Clean_WorldBank` | World Bank / Africa Malaria data (2007-2017): case counts and intervention indicators. |
| `Clean_WHO` | WHO GHO modeled incidence with confidence intervals (2000-2023). |
| `Clean_MAP_Incidence` | MAP incidence, infection prevalence and mortality (2000-2024), reshaped from long to wide format. |
| `Clean_MAP_BedNet` | MAP bed net access, use and use-rate (2000-2024), reshaped from long to wide format. |

**Cleaning steps**

1. Removed title and source rows above each header, and promoted the real header row on each sheet.
2. Recoded World Bank "Malaria cases reported" values of 0 as missing for 2007, 2011, 2012 and 2013. In those years the incidence rate was 280-420 per 1,000, so a true zero is not plausible. Recoding avoids distorting trend charts and averages. Other source rows are unchanged.
3. Pivoted the MAP incidence and bed net tables from long format (one metric per row) to wide format (one row per year) so they join cleanly with the other sources.
4. Removed duplicate Year/Metric combinations before pivoting, so the pivot cannot fail silently on collisions.
5. Rounded WHO and MAP values to 2 decimal places. The raw extracts carried 7-10 decimal places of spurious precision.
6. Standardized column names with a source prefix (`WB_`, `WHO_`, `MAP_`, `BedNet_`) so every figure stays traceable after merging.
7. Built `Master_Joined` with an outer join on Year so no year is dropped. A blank cell means the source did not cover that year. It does not mean zero.

**Known gaps**

- World Bank case counts and intervention percentages (ITN use, antimalarial treatment, IPT) cover only 2007-2017 and are patchy within that range. Several years remain genuinely missing, beyond the recoded zeros.
- Rural/urban population percentage is only present for 2007-2017, tied to the World Bank sheet's coverage.
- 2024 has MAP figures but no WHO or World Bank figures, because those had not been published at extraction time.

### Dataset B: Synthetic data

**File:** `nigeria_malaria_synthetic_v2.csv`, a single table of 200,000 rows covering January 2019 to December 2024. Each row is a simulated LGA, period and indicator record.

**Basis:** generated for portfolio use and calibrated against two public sources: the WHO / World Bank Global Health Observatory incidence indicator (`SH.MLR.INCD.P3`, via Our World in Data) and the WHO World Malaria Report death estimates. Geography comes from a real Nigeria State/LGA reference list (774 LGAs across 36 states plus the FCT).

**Columns**

| Column | Description |
|--------|-------------|
| `Age` | Whole number, 1 to 60. |
| `Gender` | Male or Female. |
| `Date` | `yyyy-mm-dd`, a random day within the assigned year. |
| `Value_of_Incidence` | Whole-number count for the row's indicator, scaled by year, season, setting and age. It is not a per-person value. |
| `Setting` | Urban or Rural. |
| `Season` | Rainy (April to October) or Dry (November to March), derived from the Date's month. |
| `Indicator` | One of 9 categories covering the fever, tested, confirmed and severe funnel, plus LLIN distribution and pregnant-women cases. |
| `State` | One of Nigeria's 36 states or the FCT. |
| `Local_Government` | One of 774 real LGAs, always matched to its correct State. |

**Generation steps**

1. Checked the real reference data first: 2019-2024 incidence per 1,000 against the Nigeria malaria incidence workbook, WHO death estimates against the WHO summary, and State/LGA pairs against the 774-row LGA reference list.
2. Weighted rows by year, so years with a higher WHO / World Bank incidence rate contribute proportionally more rows (for example, 2020 at a rate of 304.37 is slightly over-represented versus 2019 at 293.00).
3. Built `Value_of_Incidence` from an indicator-specific base range, then applied a year factor, a season factor (Rainy about 1.25-1.6x Dry) and a setting factor (Rural about 1.1-1.35x Urban). Malaria deaths and Severe Malaria cases also get an under-5 age multiplier, consistent with WHO's finding that under-5s account for most malaria deaths.
4. Gave the Malaria deaths indicator its own year multiplier taken from the WHO death-estimate table (for example, 2020 is about 1.73x 2019), so its year-on-year jump is sharper than the other indicators.
5. Derived Season from Date, so the two can never disagree.
6. Sampled State and Local_Government together as a matched pair, so no LGA appears under the wrong State.
7. Sampled the 9 indicator categories close to evenly (about 22,000 rows each).
8. Used a fixed random seed (42), so the file is reproducible from the generation script.

**Validation checks passed**

- Exactly 200,000 rows and no missing values in any column.
- Age within 1-60 for every row.
- Gender limited to Male/Female, Setting to Urban/Rural, Season to Rainy/Dry.
- All 9 indicator categories present.
- Date range from 2019-01-01 to 2024-12-31.

## Limitations

- The synthetic dataset is built for portfolio, dashboarding and analysis practice. It is not suitable for public health decision-making or for publication as real surveillance data.
- Only the year-level incidence trend, the death-estimate trend, the seasonal pattern and the State/LGA list are grounded in verifiable public sources. Individual row values are not drawn from any real patient or facility record.
- Row values are scaled to a plausible LGA-level reporting magnitude. They are not designed to sum to Nigeria's real national case or death totals.
- Indicator categories are evenly distributed by design. A real surveillance system would not necessarily report every indicator with equal frequency.
- The under-5 adjustment raises values within under-5 rows for Malaria deaths and Severe Malaria cases, but it does not increase how many rows are tagged under-5. The under-5 share of total burden, once values are summed, is therefore higher than the row-count share suggests.

---

Thank you for reviewing my project.
