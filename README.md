# Global Demographics, Public Health & Energy Dashboard (Tableau)

An interactive Tableau workbook and story exploring country-level demographic, public health, economic, and energy indicators from `Country Data Comparison.csv`.

## Overview
The workbook is organized into two dashboards and a guided story to compare global patterns across countries:

- **Demographics & Public Health**
  - **Global Map**: Geographic map view colored by average birth rate with country-level tooltips.
  - **KPIs**: Summary metrics for total population, average global life expectancy, average GDP per capita, and average birth rate.
  - **GDP vs. Life Expectancy**: Comparison view plotting GDP per capita against life expectancy at birth by country, with country filtering.
  - **Top Infant Mortality**: Ranking view of countries by infant mortality rate, controlled by a dynamic `Top Infant Mortality` parameter (default: `5`).

- **Energy and Resources**
  - **Energy KPIs**: Summary metrics covering total electricity volume, total hydrocarbon consumption, and electricity self-sufficiency.
  - **Energy Histogram**: Distribution of electricity consumption across binned intervals.
  - **Top 5 Electricity Producers Share**: Share breakdown of the top 5 electricity-producing countries.
  - **Top 5 Energy Consumers**: Bar chart comparing the top 5 electricity-consuming countries.

- **Story (`Story 1`)**
  - Sequential narrative linking the demographic/public health dashboard with the energy and resources dashboard.

## Key Calculated Fields & Parameters
- **Parameter**: `Top Infant Mortality` (integer parameter controlling how many top countries are shown in the infant mortality view).
- **Energy Metrics**:
  - `Total Electricity Volume`: `[Electricity - consumption(kWh)] + [Electricity - production(kWh)]`
  - `Total Hydrocarbon Consumption`: `[Oil - consumption(bbl/day)] + [Natural gas - consumption(cu m)]`
  - `Electricity Self-Sufficiency`: `([Electricity - production(kWh)] / [Electricity - consumption(kWh)]) * 100`
- **Demographic & Economic Metrics**: `Total Population`, `Average Global Life Expectancy`, `Average Birth Rate`, and `AVG GDP Per Capita`.

## Interactivity & Design
- **Actions**: Cross-sheet filter actions from the map, highlight (`brush`) interaction on top electricity producers, and navigation actions between views.
- **Visual Design**: Custom color palettes and background/icon visuals tailored to each view.

## Notes
- This workbook uses a `.hyper` extract and references local file/image paths; packaging as a `.twbx` (Packaged Workbook) is recommended when sharing or moving across machines.
