# Road Accident Analysis Dashboard (Tableau)

## Project Overview
An interactive Tableau dashboard analyzing road accidents, casualties, vehicles involved, and key risk factors—including severity, weather, lighting, road type, surface conditions, speed limits, time patterns, and geographic distribution across 3,07,973 recorded accidents.

## Dashboard Preview
![Road Accident Analysis Dashboard](road-accident-dashboard.png)

## Key Performance Indicators (KPIs)
* **Total Accidents:** 3,07,973
* **Total Casualties:** 4,17,883
* **Total Vehicles:** 5,63,302
* **Fatal Accidents:** 3,953 (1.28%)
* **Serious Accidents:** 40,740 (13.23%)
* **Slight Accidents:** 2,63,280 (85.49%)

## Key Insights
* **Severity Breakdown:** Slight accidents make up the vast majority (85.49%), while serious (13.23%) and fatal (1.28%) crashes account for the remaining 14.51%.
* **Urban vs. Rural:** Urban areas account for 64.46% of accidents (1,98,532) compared to 35.54% in rural areas (1,09,441).
* **Monthly Trend:** Accidents dip to their lowest point in February (21,885) and peak in November (29,095), ending December at 23,334.
* **Road Type:** Nearly three-quarters of incidents occur on single carriageways (74.88%, 2,30,612), followed by dual carriageways (14.76%, 45,467) and roundabouts (6.80%, 20,929).
* **Weather & Surface Conditions:** Most accidents happen in fine weather without high winds (80.98%, 2,44,496) and on dry roads (67.92%, 2,08,967). Wet or damp surfaces account for 26.48% (81,479), and rain without high winds accounts for 11.55% (34,877).
* **Lighting Conditions:** Daylight accounts for 73.80% (2,27,286) of incidents, while lit darkness accounts for 19.51% (60,093) and unlit roads account for 5.37% (16,528).
* **Speed Limit:** The highest concentration of accidents occurs at the 30 speed limit (over 100K incidents).

## Interactive Features
* **Global Filters:** Filter the dashboard dynamically by Month, Road Type, and Urban/Rural Area.
* **Visualizations Included:** KPI summary cards, monthly trend line chart, severity and urban/rural donut charts, weather/road/surface/lighting horizontal bar charts, day-and-hour heatmap, speed limit vs. accidents scatter plot, and a geospatial location map.

## Tools Used
* **Tableau Desktop** (Data Visualization, Calculated Fields, Interactive Filtering, Geospatial Mapping)

  ## Data Source & Workbook Note
* **Data Source:** Road Accident dataset from **Kaggle** (`Road Accident Data.xlsx`, 307,973 records across 23 columns covering **2021–2022**).
* **Why the Raw File Isn't Uploaded:** The Excel workbook is 36.65 MB, which exceeds GitHub's 25 MB browser upload limit.
* **Opening the Workbook:** Because `Road-Accident-Tableau.twb` does not embed the underlying data, Tableau Desktop will prompt you to reconnect to the Kaggle dataset if you open it locally. You can explore the full dashboard layout and insights in the preview image above.
