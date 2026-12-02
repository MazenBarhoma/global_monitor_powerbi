# Global Development Monitor — Power BI Dashboard

An interactive, multi-page **Power BI** dashboard built to monitor global economic, trade, health, and demographic indicators across **229 countries and territories**, using a cross-sectional country dataset (`Country Data Comparison.csv`).

Developed by **Mazen Barhoma** as **Mini-Project 4** in the **Digital Egypt Pioneers Initiative (DEPI) — Data Analysis Track**.

---

## Dashboard Preview

### 1. Executive Overview
Global headline KPIs (**6.45bn** population, **$55.64T** total GDP, **$8,632** population-weighted GDP per capita, **67.9 Yrs** weighted life expectancy), a GDP-per-capita Choropleth Map, Top 10 Economies by Total GDP, and Total GDP by Region.

![Executive Overview](screenshots/01_executive_overview.png)

### 2. Economy & Trade
Expandable **Region → Country** matrix with data bars, conditional formatting (trade surplus vs. deficit, inflation gradient, dynamic `GDP Rank`, `Internet Spreading %`, `GDP % of World`), a log-scale **GDP per Capita vs. Life Expectancy** bubble chart sized by population, and **Trade Balance by Region**.

![Economy & Trade](screenshots/02_economy_and_trade.png)

### 3. Health & Demographics
Health KPIs alongside **Birth Rate vs. Infant Mortality** (with a dashed `High Risk: 40` threshold line), **Countries by Health Risk Level** (`Low <10 | Med 10–40 | High >40`), and a bookmark-driven bottom view switcher toggling between **HIV Outliers** (e.g., Swaziland `38.8%`, Botswana `37.3%`, Lesotho `28.9%`) and **Population Distribution** (`Population View`).

![Health & Demographics](screenshots/03_health_and_demographics.png)

### 4. Country Profile (Hidden Drill-Through Page)
Triggered via right-click drill-through on any country across the report: features an auto-zooming country map, **Exports vs. Imports** comparison (billions), a 7-indicator summary card (including `Average of Data Completeness %`), and a **Back** button in the sidebar.

![Country Profile](screenshots/04_country_profile.png)

---

## Key Insights from the Snapshot
- **Economic Concentration:** The top 3 economic regions—East Asia & Pacific (`$16.01T`), Europe & Central Asia (`$15.03T`), and North America (`$12.78T`)—account for **78.8%** of the `$55.64T` global GDP.
- **Trade Imbalances:** East Asia & Pacific (`+$262bn`) and Europe & Central Asia (`+$178bn`) post the largest regional trade surpluses, whereas North America shows the largest deficit (`-$626bn`), bringing net global trade balance near `$1bn`.
- **Health & Income Gradient:** Lower-income groups cluster heavily above the `40` infant mortality per 1,000 live births threshold (`74` countries / `32%` classified as High Risk), while adult HIV prevalence peaks sharply in Southern Africa (`Swaziland 38.8%`, `Botswana 37.3%`, `Lesotho 28.9%`).

---

## Data Cleaning & Power Query (M)

Source data starts from `Country Data Comparison.csv` (semicolon-delimited, UTF-8, `English (United States)` import locale) and is transformed in Power Query:
- **Aggregate & Incomplete Row Removal:** Filtered out the `#European Union` aggregate row (preventing `$11.65T` of GDP double-counting that inflated global GDP from `$55.64T` to `$67.29T`) and removed 33 uninhabited/incomplete territories missing `Population` or `GDP` (`263 → 229` countries).
- **Schema Standardization:** Applied `Table.RenameColumns` across 16 indicator columns and trimmed `#` prefixes from country names.
- **Custom M Quality Metric (`Data Completeness %`):** Calculated per-row non-null coverage across all indicator fields using `List.NonNullCount` and `Record.FieldCount`.
- **Geographic Enrichment (`RegionMap` & `DimRegion`):** Embedded an M lookup table (`RegionMap`, `Enable load = OFF`) mapping all 229 countries to **7 World Bank regions**, **6 continents**, and Bing-compatible `Map Name` values (e.g., `Burma → Myanmar`), then derived `DimRegion` sorted by country count via `Region Sort`.

---

## Data Model & DAX Highlights

- **Star Schema:** `DimRegion[Region]` (`1`) ───► (`*`) `'Country Data Comparison'[Region]` (single-direction relationship), with `'Country Data Comparison'[Map Name]` categorized as `Country/Region`.
- **Calculated Columns (4):** `Grouping Income` + `Grouping Income Sort` (`Highest`, `Higher Middle`, `Lower Middle`, `Lowest`, `No Data`) and `Health Risk Level` + `Health Risk Sort` (`Low`, `Medium`, `High`, `No Data`).
- **Explicit DAX Measures (`_Measures` table — 17 measures):**
  - **Population-Weighted Metrics:** `Weighted GDP per Capita` (`DIVIDE([Total GDP], [Total Population])`) and `Weighted Life Expectancy` (`SUMX` weighted by population across non-blank countries).
  - **Adjusted Denominator Coverage:** `Internet Spreading %` divides `SUM(Internet Users)` only by the population of countries reporting internet data.
  - **Context & Dynamic Ranking:** `GDP % of World` (`REMOVEFILTERS`), dual-scope `GDP Rank` (`ISINSCOPE` + `RANKX` across both Region and Country levels), and `Life Exp vs Global Avg`.
  - **Dynamic UX & Formatting:** `Trade Balance`, `Trade Status Color` (dynamic `#2E7D32` / `#C62828` hex measure), `Active Filter Subtitle`, plus normalized rate measures (`Avg Inflation Rate`, `Avg Unemployment`, `Avg HIV Rate`, `Avg Infant Mortality`, `Avg Birth Rate`).

---

## Interactive Features

- **Custom Sidebar Navigation:** Vertical `Page Navigator` inside a dark-navy sidebar (`#0F2942`) with hidden and tooltip pages excluded.
- **Synced Cross-Page Slicers & Global Reset:** `Region` and `Grouping Income` dropdown slicers are synced across all 3 main pages (`RegionSync`, `IncomeSync`) and paired with a **Reset** button wired to the `Reset Filter` bookmark.
- **View-Switcher Bookmarks (`Health Views`):** Toggles Page 3's bottom analytical panel between `HIV Outliers` and `Population View` (`Treemap`) with `Data = OFF` so active slicers are preserved.
- **Drill-Through & Custom Tooltip:** Hidden `Country Profile` drill-through page (`Country`) plus a dark-navy `Country Tooltip` report page.

---

## Repository Structure

```text
.
├── PowerBI_Project.pbix            # Standalone Power BI Desktop file (ready to open)
├── PowerBI_Project.pbip            # Power BI Project entry point
├── PowerBI_Project.Report/         # PBIR report definition (pages, visuals, bookmarks)
├── PowerBI_Project.SemanticModel/  # TMDL semantic model (tables, M queries, DAX, relationships)
├── Country Data Comparison.csv     # Source dataset (semicolon-delimited)
└── screenshots/                    # Rendered PNG captures of all dashboard pages
```

### How to Open
1. Clone or download this repository.
2. Open **`PowerBI_Project.pbix`** (or **`PowerBI_Project.pbip`** in Power BI Desktop with PBIP/PBIR preview features enabled).
3. *(Note on Data Refresh)*: All imported data is cached in the `.pbix`/model; if you want to run **Refresh** in Power Query, update the CSV file path in the `Country Data Comparison` Power Query source step to match your local clone directory.

---

## Author

**Mazen Barhoma**  
Software Engineering Student & Data Analyst — DEPI Data Analysis Track (Mini-Project 4)
