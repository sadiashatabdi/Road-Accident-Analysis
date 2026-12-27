# Road Accident Analysis Dashboard

A Power BI dashboard project for analyzing road accident trends, casualty counts, and the factors associated with accidents.

## Project Overview

This project turns road accident data into an interactive Power BI report focused on:

- Accident and casualty trends
- Year-over-year changes
- Monthly casualty patterns
- Urban and rural accident distribution
- Lighting and road surface conditions
- Casualties by road type and vehicle type
- Accident locations on a map

The repository contains a Power BI template file (`.pbit`) that includes the report layout, data model, and DAX measures.

## Dashboard Features

### Key Performance Indicators

- Current-year casualties
- Current-year accidents
- Year-over-year casualty change
- Year-over-year accident change

### Visual Analysis

- **Area chart:** Casualties by month
- **Donut chart:** Casualties by urban or rural area
- **Donut chart:** Casualties by light conditions
- **Bar chart:** Casualties by road type
- **Map:** Accident locations using latitude and longitude
- **Additional cards:** Vehicle type and accident-related summaries

## DAX Measures

The report includes the following calculated measures:

- `CY Casualties` - Casualties in the selected current year
- `PY Casualties` - Casualties in the previous year
- `YOY Casualties` - Percentage change in casualties compared with the previous year
- `CY Accident` - Accidents in the selected current year
- `PY Accident` - Accidents in the previous year
- `YOY Accident` - Percentage change in accidents compared with the previous year

A calendar table is used with date-based DAX calculations for year-to-date and same-period-last-year analysis.

## Data Fields

The main data table contains fields such as:

- Accident index and accident date
- Accident severity
- Number of casualties and vehicles
- Day of week
- Junction control and junction detail
- Road type and speed limit
- Road surface and carriageway hazards
- Light and weather conditions
- Urban or rural area
- Police force and local authority district
- Vehicle type
- Latitude and longitude

## Getting Started

1. Download `Road Accident Analysis.pbit` from this repository.
2. Open the file in **Microsoft Power BI Desktop**.
3. When prompted, provide or update the source Excel data file.
4. If the original local file path is unavailable, update the Power Query source for `Sheet1`.
5. Select **Close & Apply**, then refresh the report.

The template was configured to read an Excel workbook from `C:\Users\User\Desktop\Road Accident Data.xlsx`. Update this path in Power Query to match the location of your data.

## Tools and Technologies

- Microsoft Power BI
- Power Query (M)
- DAX
- Excel data source

## Repository Files

- `Road Accident Analysis.pbit` - Power BI report template
- `README.md` - Project documentation

## Use Cases

This dashboard can support:

- Identifying high-risk road and environmental conditions
- Comparing accident and casualty trends over time
- Evaluating urban versus rural accident patterns
- Reviewing the relationship between vehicle type and casualties
- Supporting road-safety planning and decision-making

## Future Improvements

- Add a source data workbook or data dictionary
- Include dashboard screenshots
- Add severity-level trend analysis
- Publish the report to Power BI Service
- Add drill-through pages for accident details
- Create an automated data refresh process
