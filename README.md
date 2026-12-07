# European Meat Production Analysis | Power BI

## Project Overview

This project analyzes historical European meat production and animal slaughter data using Power BI. The interactive dashboard provides insights into production volumes, country-level performance, meat categories, annual growth, and seasonal production patterns.

## Business Objectives

- Analyze historical meat production trends across European countries.
- Identify leading meat-producing countries.
- Compare production across different meat categories.
- Analyze monthly, quarterly, and annual production patterns.
- Calculate year-over-year production growth.
- Improve reporting accuracy by identifying overlapping meat categories.

## Dataset Overview

| Attribute | Details |
|---|---|
| Original records | 464,962 |
| Original columns | 15 |
| Historical period | 1964–2026 |
| Data frequency | Monthly |
| Geographical coverage | European countries and country groups |
| Measurement units | Thousand tonnes and thousand heads |

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Business Intelligence
- Exploratory Data Analysis
- Data Visualization

## Data Cleaning and Transformation

- Inspected dataset structure and data types.
- Checked missing values and duplicate records.
- Validated business-key uniqueness.
- Examined country groups to prevent geographical double counting.
- Classified main meat categories and subcategories.
- Converted measurement values into actual tonnes and animal counts.
- Created calculated measures for business reporting.
- Investigated overlapping meat categories to reduce double counting.

## Data Modeling

Implemented a star schema data model consisting of:

**Fact Table**
- Fact_Meat_Production

**Dimension Tables**
- Dim_Country
- Dim_Date
- Dim_Meat
- Dim_Measure

The model supports interactive filtering, aggregation, and time intelligence calculations.

## Key Performance Indicators

- Total Meat Production (Tonnes)
- Total Animals Slaughtered
- Total Countries
- Total Meat Categories
- Previous Year Production
- Year-over-Year Growth (%)
- Monthly Production
- Quarterly Production

## Dashboard Preview

### 1. Executive Overview

Provides an overview of key performance indicators, leading countries, meat categories, and production performance.

![Executive Overview](Executive_Overview.png.png)

### 2. Production Trend Analysis

Analyzes annual production, previous-year comparisons, year-over-year growth, monthly trends, and quarterly performance.

![Production Trend Analysis](Production_Trend_Analysis.png.png)

### 3. Data Validation

Compares production calculations and investigates overlapping meat categories to improve analytical accuracy.

![Data Validation](Data_Validation.png.png)

## Key Business Insights

Based on the dashboard's 2025 reporting selection:

- Reported meat production was approximately 29.70 million tonnes.
- Spain and Germany were among the leading meat-producing countries.
- Pigmeat was the dominant reported meat category.
- Reported production increased by approximately 1.7% compared with the previous year.
- Monthly and quarterly production patterns indicate variation throughout the year.
- Overlapping meat categories can significantly affect production totals if aggregated incorrectly.

## Business Recommendations

- Monitor major producing countries to understand supply concentration.
- Use monthly and quarterly trends to support production and inventory planning.
- Monitor year-over-year changes to identify emerging production patterns.
- Apply consistent category aggregation rules to improve reporting accuracy.
- Review data coverage before comparing historical periods.

## Data Limitations

- The 2026 reporting period is incomplete.
- Historical data coverage may vary across countries and meat categories.
- Some observations are estimated or provisional.
- Reported totals depend on category definitions, available records, and selected filters.

## How to Use This Project

1. Download the Power BI file from this repository.
2. Open the file using Microsoft Power BI Desktop.
3. Navigate between the three dashboard pages.
4. Use the available slicers to explore production performance.

[Download Power BI Dashboard](Europe_Meat_Production_Dashboard%202.pbix)

## Skills Demonstrated

Data Cleaning | Power Query | DAX | Star Schema | Data Modeling | KPI Development | Time Intelligence | Data Validation | Dashboard Design | Business Intelligence

## Conclusion

This project demonstrates an end-to-end Power BI analytical workflow, from raw data inspection and transformation to data modeling, business reporting, and interactive dashboard development.

It highlights the importance of data quality, accurate aggregation, and meaningful visualization in supporting data-driven decision-making.
