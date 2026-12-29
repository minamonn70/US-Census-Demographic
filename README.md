# US Census Demographic Insights

This project explores demographic and socioeconomic trends across U.S. counties using the 2015 American Community Survey county dataset. Tableau dashboards present the data as visual answers to questions about income, poverty, child poverty, commuting, and transportation.

The repository includes the source CSV, exported PDF visualizations, and links to the interactive Tableau dashboards.

## Project Contents

| File | Description |
| --- | --- |
| `acs2015-county-data.csv` | County-level census data used for the analysis |
| `US Census Demographic insights.pdf` | Overview of the demographic insights |
| `Income and Poverty.pdf` | Export of the income and poverty analysis |
| `Child Poverty.pdf` | Export of the child-poverty analysis |
| `Best Transportation.pdf` | Export of the transportation analysis |

## Topics Covered

- **Income and poverty:** Compare median income and poverty rates across counties and states.
- **Child poverty:** Explore the relationship between county-level poverty and child poverty.
- **Transportation:** Compare commuting methods, including driving, carpooling, public transit, walking, and working from home.
- **Demographics:** Examine population, race and ethnicity, employment, occupation, and commute-time measures.

The dataset contains one row per county and includes population counts, income measures, poverty rates, employment and occupation percentages, and transportation percentages.

## View the Results

### Interactive Tableau dashboards

- [Income and Poverty](https://public.tableau.com/app/profile/mina.maher3580/viz/IncomeandPoverty_16675887851640/IncomeandPoverty)
- [Child Poverty](https://public.tableau.com/app/profile/mina.maher3580/viz/ChildPoverty_16676461091540/ChildPoverty)
- [Best Transportation](https://public.tableau.com/app/profile/mina.maher3580/viz/BestTransportation_16675829818750/BestTransportation)

### PDF exports

Open any PDF file from the repository to view a static copy of the dashboards. PDF exports are useful when Tableau Public or an internet connection is unavailable.

## Run the Project Locally

This repository does not contain executable application source code or a Tableau workbook. There is no local server or build process to start.

To reproduce or explore the analysis:

1. Install **Tableau Desktop** or use a web-based Tableau workspace.
2. Clone or download this repository:

   ```bash
   git clone https://github.com/minamonn70/US-Census-Demographic.git
   cd US-Census-Demographic
   ```

3. Open Tableau.
4. Choose **Text File** as the data source.
5. Select `acs2015-county-data.csv`.
6. Build worksheets and dashboards using fields such as `State`, `County`, `Income`, `Poverty`, `ChildPoverty`, and the transportation columns.

CSV files can also be opened in Excel, Google Sheets, or a spreadsheet-compatible application for basic filtering and calculations.

## Example Data Exploration

Useful starting questions include:

- Which counties have the highest or lowest median income?
- How does child poverty vary across states?
- Is higher income associated with lower poverty or child poverty?
- Which transportation method is most common in each state or county?
- How does unemployment relate to income and poverty?
