# Road Accident Analysis Dashboard (Tableau)

## Project Overview
An interactive Tableau dashboard analyzing road accidents, casualties, vehicles involved, and key risk factors—including severity, weather, lighting, road type, surface conditions, speed limits, time patterns, and geographic distribution across **307,973 recorded accidents (2021–2022)**.

## Dashboard Preview
![Road Accident Analysis Dashboard](road-accident-dashboard.png)

## Key Performance Indicators (KPIs)

| Metric | Value |
| --- | --- |
| **Total Accidents** | 307,973 |
| **Total Casualties** | 417,883 |
| **Total Vehicles** | 563,302 |
| **Fatal Accidents** | 3,953 (1.28%) |
| **Serious Accidents** | 40,740 (13.23%) |
| **Slight Accidents** | 263,280 (85.49%) |
| **Avg. Casualties per Accident** | 1.36 |
| **Avg. Vehicles per Accident** | 1.83 |

## Year-over-Year Breakdown
* **2021:** 163,554 accidents (53.11%)
* **2022:** 144,419 accidents (46.89%)

## Key Insights
* **Severity Breakdown:** Slight accidents make up the vast majority (85.49%), while serious (13.23%) and fatal (1.28%) crashes account for the remaining 14.51%.
* **Urban vs. Rural:** Urban areas account for 64.46% of accidents (198,532) compared to 35.54% in rural areas (109,441).
* **Monthly Trend:** Accidents dip to their lowest point in February (21,885) and peak in November (29,095), ending December at 23,334.
* **Road Type:** Nearly three-quarters of incidents occur on single carriageways (74.88%, 230,612), followed by dual carriageways (14.76%, 45,467) and roundabouts (6.80%, 20,929).
* **Weather & Surface Conditions:** Most accidents happen in fine weather without high winds (80.98%, 244,496) and on dry roads (67.92%, 208,967). Wet or damp surfaces account for 26.48% (81,479), and rain without high winds accounts for 11.55% (34,877).
* **Lighting Conditions:** Daylight accounts for 73.80% (227,286) of incidents, while lit darkness accounts for 19.51% (60,093) and unlit roads account for 5.37% (16,528).
* **Speed Limit:** The highest concentration of accidents occurs at the 30 speed limit (over 100K incidents).

## Interactive Features
* **Global Filters:** Filter the dashboard dynamically by **Month**, **Road Type**, and **Urban/Rural Area**.
* **Visualizations Included:** KPI summary cards, monthly trend line chart, severity and urban/rural donut charts, horizontal bar charts (weather, road type, surface area, light conditions), day-and-hour heatmap, speed limit vs. accidents scatter plot, and a geospatial location map.

## Dataset Overview (23 Columns)
* **Incident & Severity:** `Accident_Index`, `Accident_Severity`, `Number_of_Casualties`, `Number_of_Vehicles`
* **Time & Location:** `Accident Date`, `Month`, `Day_of_Week`, `Year`, `Time`, `Latitude`, `Longitude`, `Local_Authority_(District)`, `Police_Force`, `Urban_or_Rural_Area`
* **Road & Environment:** `Road_Type`, `Road_Surface_Conditions`, `Speed_limit`, `Light_Conditions`, `Weather_Conditions`, `Junction_Control`, `Junction_Detail`, `Carriageway_Hazards`
* **Vehicle Details:** `Vehicle_Type`

## Repository Contents
* `README.md` — Project overview, KPIs, insights, and documentation
* `Road-Accident-Tableau.twb` — Tableau workbook file
* `road-accident-dashboard.png` — Full dashboard preview image

## Tools Used
* **Tableau Desktop** (Data Visualization, Calculated Fields, Interactive Filtering, Geospatial Mapping)

## Data Source & Workbook Note
* **Data Source:** Road Accident dataset from **Kaggle** (`Road Accident Data.xlsx`, 307,973 records across 23 columns covering **2021–2022**).
* **Why the Raw File Isn't Uploaded:** The Excel workbook is 36.65 MB, which exceeds GitHub's 25 MB browser upload limit.
* **Opening the Workbook:** Because `Road-Accident-Tableau.twb` does not embed the underlying data, Tableau Desktop will prompt you to reconnect to the Kaggle dataset if you open it locally. You can explore the full dashboard layout and insights in the preview image above.
