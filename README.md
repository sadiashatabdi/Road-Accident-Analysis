# Road Accident Analysis Dashboard

![Road Accident Analysis Dashboard](dashboard-preview.png)

An interactive **Microsoft Power BI** dashboard for exploring road accident casualties and identifying patterns across vehicle type, road type, location, urban/rural area, and light conditions.

## Live Data Source

The project data is maintained in [Google Sheets](https://docs.google.com/spreadsheets/d/1EnNW5zwl9m-Axt43HEASU863K30LUQZelXb--ERkSNU/edit?usp=sharing).

## Dashboard Overview

The dashboard provides a clear summary of current-year accident performance and year-over-year change:

| KPI | Dashboard value | Year-over-year change |
|---|---:|---:|
| Total casualties | 195.7K | -11.9% |
| Total accidents | 144.419K | -11.7% |
| Fatal casualties | 2.9K | -33.3% |
| Serious casualties | 27.0K | -16.2% |
| Slight casualties | 165.8K | -10.6% |

## Visualizations

- **Monthly trend:** Compares casualties for 2021 and 2022 by month.
- **Urban/rural analysis:** 61.95% of casualties occurred in urban areas and 38.05% in rural areas.
- **Light conditions:** 73.84% occurred in daylight and 26.16% in dark conditions.
- **Road type:** Highlights casualty levels across single carriageway, dual carriageway, roundabout, one-way street, slip road, and blank road types.
- **Vehicle type:** Agricultural vehicles (399), bikes (15.6K), buses (6.6K), and cars (155.8K).
- **Location map:** Displays accident locations across the United Kingdom using latitude and longitude.

## DAX Measures

The report includes calculated measures for current-year and previous-year comparison:

- `CY Casualties`
- `PY Casualties`
- `YOY Casualties`
- `CY Accident`
- `PY Accident`
- `YOY Accident`

A calendar table supports date filtering and year-over-year analysis.

## Data Fields

The source dataset includes:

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
2. Open the template in **Microsoft Power BI Desktop**.
3. Connect the report to the [Google Sheet](https://docs.google.com/spreadsheets/d/1EnNW5zwl9m-Axt43HEASU863K30LUQZelXb--ERkSNU/edit?usp=sharing), or update the existing Power Query source.
4. Select **Close & Apply** to refresh the data model.
5. Use the dashboard filters and visual interactions to explore accident patterns.

The original template was configured for a local Excel workbook. Update the `Sheet1` Power Query source if the data source path is no longer available.

## Tools and Technologies

- Microsoft Power BI
- Power Query (M)
- DAX
- Google Sheets
- Excel-compatible data

## Repository Files

- `Road Accident Analysis.pbit` - Power BI report template
- `dashboard-preview.png` - Dashboard screenshot
- `README.md` - Project documentation

## Project Use Cases

- Compare casualty and accident trends over time
- Identify high-risk road and environmental conditions
- Analyze urban and rural accident patterns
- Compare casualty distribution by vehicle and road type
- Support road safety planning and reporting

## Future Improvements

- Publish the report to Power BI Service
- Add automatic Google Sheets refresh
- Add accident severity trend analysis
- Create drill-through pages for accident-level details
- Add regional and local-authority comparisons
