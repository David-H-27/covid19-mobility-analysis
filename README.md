
# COVID-19 & Population Mobility Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-336791?style=for-the-badge)

## Project Overview

This project explores the evolution of the COVID-19 pandemic and changes in population mobility patterns through interactive dashboards developed in Microsoft Power BI.

The analysis combines epidemiological indicators, vaccination data and population mobility metrics to identify temporal trends, geographical differences and relationships between the two datasets.

The project was developed as part of my Data Analyst training programme at Tokio School.

**Analysis period:** January 1, 2020 – October 15, 2022

**Mobility coverage:** 135 countries

---

## Project Objectives

- Integrate data from multiple public sources.
- Perform data cleaning and transformation using Power Query.
- Develop a dimensional data model based on a star schema.
- Create analytical measures and KPIs using DAX.
- Build interactive dashboards for temporal and geographical analysis.
- Identify patterns in COVID-19 trends and population mobility.

---

## Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and data visualisation |
| Power Query | Data extraction, cleaning and transformation |
| DAX | Analytical measures and KPIs |
| CSV | Source data format |
| Star Schema | Dimensional data modelling |
| ETL | Data integration and preparation |

---

## Data Sources

### Our World in Data

Public COVID-19 dataset containing epidemiological indicators, including cases, deaths, vaccinations and demographic information.

- Format: CSV
- Import method: Power BI Web Connector
- [Dataset source](https://ourworldindata.org/coronavirus)
- [CSV file](https://catalog.ourworldindata.org/garden/covid/latest/compact/compact.csv)

### Google Community Mobility Reports

Public dataset containing percentage changes in population mobility relative to Google's reference period.

The analysis focuses on workplace mobility and retail and recreation mobility.

- Format: CSV
- Import method: Local file
- [Dataset source](https://www.google.com/covid19/mobility/)

---

## Data Preparation & ETL

The datasets were extracted from their original sources and processed using Power Query.

The main transformation steps included:

- Importing data from web and local CSV sources.
- Creating working copies of the original datasets.
- Removing unnecessary columns.
- Correcting and validating data types.
- Handling missing and inconsistent values.
- Standardising country names.
- Filtering regional and continental aggregates.
- Preparing analytical fact and dimension tables.
- Aligning the analysis period across both datasets.

### Power Query Editor

![Power Query transformations](screenshots/power-query.png)

---

## Data Modelling

A dimensional model based on a star schema approach was developed to support consistent temporal and geographical analysis.

The analytical model consists of two fact tables and two shared dimension tables.


### Fact Tables

| Table | Description |
|---|---|
| `covid 19- tab facto` | COVID-19 cases, deaths and vaccination indicators |
| `Mobilidade-tab facto` | Workplace and retail and recreation mobility indicators |


### Dimension Tables

| Table | Description |
|---|---|
| Dim_Data | Calendar dimension supporting temporal analysis |
| Dim_Pais | Country dimension supporting geographical analysis |

One-to-many relationships were established between the dimension and fact tables, allowing filters to propagate across the analytical model.

The model also includes the original source tables and a dedicated measures table.

### Data Model

![Power BI data model](screenshots/data-model.png) 

---

## DAX Measures & KPIs

DAX measures were developed to calculate analytical indicators and support interactive dashboard functionality.

### COVID-19 Indicators

- Total COVID-19 cases
- Total deaths
- Total vaccinations
- Average daily cases
- Mortality rate
- New cases and deaths over time

### Mobility Indicators

- Average workplace mobility
- Average retail and recreation mobility
- Number of countries analysed
- Mobility variation relative to the reference period

### Cross-Dataset Integration

One of the main technical challenges was the difference in country coverage between the COVID-19 and mobility datasets.

The DAX functions `CALCULATE` and `TREATAS` were used to apply virtual filters and restrict COVID-19 case analysis to countries represented in the mobility dataset.

This approach improved the consistency of comparisons between epidemiological and mobility indicators.

---

## Interactive Dashboards

### 1. COVID-19 Dashboard

The first dashboard focuses on the evolution of the pandemic through epidemiological and vaccination indicators.

Key features:

- KPI cards for cases, deaths and vaccinations.
- Time-series analysis of new cases and deaths.
- Vaccination trends over time.
- Geographical visualisation of mortality rates.
- Interactive country and date filters.

![COVID-19 Dashboard](screenshots/covid19-dashboard.png)

### 2. Population Mobility Dashboard

The second dashboard explores changes in workplace and retail and recreation mobility throughout the pandemic.

Key features:

- Average mobility indicators.
- Number of countries analysed.
- Comparison between COVID-19 cases and workplace mobility.
- Temporal comparison of workplace and leisure mobility.
- Interactive country and date filters.

![Population Mobility Dashboard](screenshots/mobility-dashboard.png)

---

## Key Findings

### COVID-19 Trends

- The highest monthly number of deaths was observed in January 2021.
- The highest monthly number of new cases was recorded in January 2022.
- The increase in cases during 2022 was not accompanied by a proportional increase in deaths.
- Vaccination activity intensified during 2021.
- Significant geographical differences in mortality rates were observed.

### Population Mobility

The initial stages of the pandemic were characterised by a sharp decline in population mobility.

| Indicator | Lowest observed variation | Period |
|---|---:|---|
| Workplace mobility | -41.7% | April 2020 |
| Retail and recreation mobility | -54.5% | April 2020 |

Retail and recreation mobility recovered faster than workplace mobility.

Workplace mobility remained below the reference level for a longer period, exceeding it only after February 2022.

These differences may reflect changes in working arrangements, including the adoption of remote and hybrid working models.

### COVID-19 and Mobility Relationship

The combined visual analysis did not reveal a clear direct linear relationship between workplace mobility and COVID-19 cases.

Although some temporal patterns coincided, the relationship appears complex and may be influenced by multiple external factors, including vaccination, public health measures and behavioural changes.

---

## Limitations

- Differences in country coverage between the original datasets.
- Analysis restricted to the common available time period.
- Potential differences in data reporting practices across countries.
- Mobility indicators represent changes relative to Google's reference period rather than absolute movement volumes.
- The analysis is descriptive and does not establish causal relationships.
- Dashboard labels are presented in Portuguese.

---


## Download Power BI Project

The complete Power BI project is available for download.


[![Download Power BI Project](https://img.shields.io/badge/Download-Power%20BI%20Project-F2C811?style=for-the-badge)](https://github.com/David-H-27/covid19-mobility-analysis/releases/latest)

### Instructions

1. Download the `.pbix` file from the Releases section.
2. Open the file using Microsoft Power BI Desktop.
3. Explore the interactive dashboards and data model.

Microsoft Power BI Desktop is required to open the project.


The project can be explored using the existing imported data. Refreshing the datasets may require updating local file paths and accessing the original data sources.


---


## Project Documentation

The following reports provide additional technical and analytical details about the project.

Both reports are written in Portuguese.

- [Technical Report](documentation/technical-report.pdf)
- [Analytical Report](documentation/analytical-report.pdf)

---


## Repository Structure

    covid19-mobility-analysis/
    |
    |-- screenshots/
    |   |-- covid19-dashboard.png
    |   |-- mobility-dashboard.png
    |   |-- data-model.png
    |   |-- power-query.png
    |
    |-- documentation/
    |   |-- technical-report.pdf
    |   |-- analytical-report.pdf
    |
    |-- README.md

### Release Assets

The complete Power BI project is hosted separately in GitHub Releases due to its file size.

- [covid19-mobility-analysis.pbix](../../releases/latest/download/covid19-mobility-analysis.pbix) (~146 MB)

---

---

## Skills Demonstrated

- Data Extraction and Integration
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Data Quality
- Dimensional Data Modelling
- DAX Measures
- Business Intelligence
- KPI Development
- Interactive Dashboard Design
- Data Visualisation
- Analytical Interpretation
- Technical Documentation

---

## Conclusion

This project demonstrates an end-to-end Business Intelligence workflow, from data extraction and preparation to dimensional modelling, dashboard development and analytical interpretation.

By combining multiple public datasets, the project provides a structured approach to exploring complex epidemiological and population mobility trends.

It highlights the importance of data quality, consistent data modelling and critical interpretation when transforming raw data into meaningful insights.

---

## Author

**David Hering Ferreira**

Junior Data Analyst | Management Graduate

Python | SQL | Power BI

[LinkedIn](https://www.linkedin.com/in/david-ferreira-a2aa37380/) | [GitHub Profile](https://github.com/David-H-27)
