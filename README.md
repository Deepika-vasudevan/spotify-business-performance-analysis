# STREAMSCOPE 360 - Spotify Global Music Intelligence

An end-to-end data analytics and business intelligence project that
explores Spotify's business performance using **MySQL** and **Microsoft
Power BI**. The project brings together revenue and monetization,
financial health, audience and subscriber intelligence, and Spotify
chart performance in a five-page interactive dashboard.

------------------------------------------------------------------------

## Project Information

  Field                       Details
  --------------------------- -------------------------------------------------
  **Project Name**            STREAMSCOPE 360 - Spotify Global Music Intelligence
  **Student Code**            AF05361670
  **Student Name**            Deepika V.
  **Training Organization**   Anudip Foundation
  **Course**                  Data Business Analysis with AI
  **Tools**                   MySQL, Microsoft Power BI, Power Query, DAX
  **Project Type**            Data Analytics / Business Intelligence

------------------------------------------------------------------------

## Project Overview

The objective of this project is to analyse Spotify-related business and
music-chart data and present meaningful insights through an interactive
Power BI report.

The dashboard is designed to help explore questions such as:

-   How much revenue is generated, and how is it split between premium
    subscriptions and advertising?
-   What do profit margins, operating income and cash-flow indicators
    reveal about financial performance?
-   How large are the monthly active user and premium subscriber
    audiences?
-   How does premium subscriber penetration change across reporting
    periods?
-   Which artists and tracks perform strongly in the chart data?
-   How do revenue and chart metrics vary across the available periods
    and regions?

The project follows a data workflow that starts with raw datasets and
SQL inspection, continues through Power Query transformation and data
modelling, and ends with DAX calculations and report development.

------------------------------------------------------------------------

## Technologies Used

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  **MySQL**                           Database setup, SQL queries and
                                      initial data inspection

  **Microsoft Power BI**              Data modelling, calculations,
                                      visualisation and dashboard
                                      reporting

  **Power Query Editor**              Data cleaning, transformation,
                                      appending and unpivoting

  **DAX (Data Analysis Expressions)** KPI calculations, ratios,
                                      aggregations and analytical
                                      measures

  **Spotify Charts website**          Source of music-chart data used in
                                      the project

  **ChatGPT**                         Assistance in preparing/structuring
                                      raw practice datasets and project
                                      development
  -----------------------------------------------------------------------

> **Data note:** This is an analytical project based on the datasets
> collected and prepared for the project. Dashboard figures should not
> be interpreted as official, audited Spotify financial disclosures
> unless independently verified against official reporting.

------------------------------------------------------------------------

## Data Sources

The project uses raw datasets obtained and prepared with assistance
from:

1.  **Spotify Charts website** --- music chart information such as
    tracks, artists, streams and rankings.
2.  **ChatGPT-assisted datasets** --- supporting business-performance
    data used for dashboard analysis and practice.

The datasets were initially handled in MySQL and then imported into
Power BI for further preparation and analysis.

For reproducibility, add the exact source URLs, dataset names,
extraction dates and any licensing details to this section if they are
available.

------------------------------------------------------------------------

## Project Workflow

### 1. MySQL Database Setup and Data Inspection

-   Created and used the project database in MySQL.
-   Added/imported the raw project datasets into the database.
-   Used SQL queries to inspect the available tables and data.
-   Exported the data for use in Power BI.

### 2. Importing Data into Power BI

-   Opened Power BI Desktop.
-   Connected to the MySQL data source / imported the exported SQL data.
-   Loaded the required raw tables into Power BI.

### 3. Data Cleaning with Power Query

-   Opened **Power Query Editor**.
-   Reviewed column names, data types and table structures.
-   Cleaned and prepared the imported data for analysis.
-   Applied transformations required for consistent reporting.

### 4. Appending Queries

-   Used **Append Queries** to combine selected tables with compatible
    structures.
-   Checked the resulting appended tables and their columns.

### 5. Unpivoting Columns

-   Used **Unpivot Only Selected Columns** to reshape selected fields.
-   Converted selected column-based data into an analysis-friendly row
    structure.
-   Reviewed the transformed output before loading it into the model.

### 6. DAX Measure Development

-   Created a dedicated measures area/table to organise DAX
    calculations.
-   Developed measures for revenue, profitability, cash flow, users,
    subscribers, geography and music-chart performance.
-   Used measures in KPI cards, charts, tables and key-insight sections.

### 7. Data Modelling

-   Reviewed the relationships in **Model View**.
-   Created a **DimPeriod** table to provide a shared period dimension.
-   Connected applicable tables through the period field.
-   Kept the Spotify chart and profit-and-loss subject areas independent
    where no suitable relationship was required or available.
-   Reviewed the model to ensure that relationships and filter paths
    were appropriate for the report.

### 8. Dashboard Development

-   Switched to **Report View**.
-   Created five report pages.
-   Added KPI cards, charts, tables, slicers, filters and key-insight
    text.
-   Reviewed page layout and visual interactions.

------------------------------------------------------------------------

## Dashboard Pages

The Power BI report contains five pages.

### Page 1 --- Executive Overview

Provides a high-level summary of the main business KPIs.

<img width="1201" height="675" alt="page1" src="https://github.com/user-attachments/assets/7fb9ff20-b557-4874-9733-52c06b1d79ef" />

**Highlights shown in the supplied dashboard:**

-   Total revenue: **44.12bn**
-   Premium subscribers: **877M**
-   Net income: **5.03bn**
-   Total streams: **32bn**
-   Monthly active users: **2.25bn**
-   Free cash flow: **7.27bn**
-   Revenue mix between premium and advertising

### Page 2 --- Revenue & Monetization

Explores the revenue streams and their contribution to the business.

<img width="1205" height="676" alt="page2" src="https://github.com/user-attachments/assets/062c198f-d165-4703-9dc5-a632e46894b2" />

**Highlights shown in the supplied dashboard:**

-   Total premium revenue: **39.69bn**
-   Total advertising revenue: **4.43bn**
-   Premium gross profit margin: **0.34**
-   Advertising profit margin: **0.17**
-   Country revenue breakdown
-   Revenue, cost and gross-profit comparisons
-   Margin comparison trends

### Page 3 --- Financial Health

Focuses on profitability, cash flow, operating expenses and
balance-sheet indicators.

<img width="1197" height="674" alt="page3" src="https://github.com/user-attachments/assets/8a0ee8c9-1531-4003-93ba-a2007a8faba8" />

**Highlights shown in the supplied dashboard:**

-   Gross profit margin: **0.32 (32%)**
-   Operating profit margin: **0.13 (13%)**
-   Net profit margin: **0.11 (11%)**
-   Operating cash flow: **7.40bn**
-   Free cash flow: **7.27bn**
-   Gross profit: **14.22bn**
-   Total expenses: **8.49bn**
-   Assets-versus-liabilities comparison

### Page 4 --- Users & Subscriber Intelligence

Analyses audience scale and the split between premium and ad-supported
users.

<img width="1194" height="667" alt="page4" src="https://github.com/user-attachments/assets/11442f9a-f682-4436-bd55-0bfe83666e57" />

**Highlights shown in the supplied dashboard:**

-   Monthly active users: **2.25bn**
-   Ad-supported MAUs: **1.24bn**
-   Premium subscribers: **877M**
-   Premium subscriber penetration: **0.39 (approximately 39%)**
-   User growth over time
-   Users-versus-revenue comparison
-   Global revenue footprint

### Page 5 --- Spotify Charts & Music Intelligence

Explores music-chart activity, track performance, artist streams and
rankings.

<img width="1193" height="672" alt="page5" src="https://github.com/user-attachments/assets/b26627d7-453e-4ecc-bb47-8c22f394635a" />

**Highlights shown in the supplied dashboard:**

-   Total streams KPI: **28bn**
-   Total chart entries: **7K**
-   Unique tracks: **889**
-   New entries: **745**
-   Best rank: **1**
-   Average rank: **100.50**
-   Top artists by streams
-   Top tracks by streams
-   Track performance explorer

------------------------------------------------------------------------

## DAX Measures and KPI Categories

DAX measures were created to support the dashboard's calculations and
visualisations. The measures cover the following analytical areas:

  -----------------------------------------------------------------------
  Measure Category                    Example Measures / KPIs
  ----------------------------------- -----------------------------------
  **Revenue & Monetization**          Total Revenue, Total Premium
                                      Revenue, Total Advertising Revenue,
                                      Premium Gross Profit, Advertising
                                      Gross Profit

  **Profitability**                   Gross Profit Margin, Operating
                                      Profit Margin, Net Profit Margin,
                                      Premium Gross Profit Margin,
                                      Advertising Profit Margin

  **Cash Flow & Balance Sheet**       Operating Cash Flow, Free Cash
                                      Flow, Total Assets, Total
                                      Liabilities

  **Audience & Subscribers**          Monthly Active Users, Ad-Supported
                                      MAUs, Premium Subscribers, Premium
                                      Subscriber Penetration %

  **Music Charts**                    Total_Streams, Total_Chart_Entries,
                                      Unique Tracks, best Rank,
                                      Average_Rank, New_Entries

  **Geography**                       Leading Regional Market, Total
                                      Country Revenue, US Revenue,
                                      Luxembourg Revenue
  -----------------------------------------------------------------------

### Example DAX Pattern

The `DIVIDE` function safely handles division by zero:

``` dax
Gross Profit Margin =
DIVIDE(
    [Gross Profit],
    [Total Revenue],
    0
)
```

> The example above illustrates a common DAX pattern. Refer to the
> project's Power BI file or supplied DAX measure list for the exact
> formulas used in the report.

------------------------------------------------------------------------

## Key Business Insights

Based on the values displayed in the supplied dashboard screenshots:

1.  **Premium revenue is the larger revenue stream.** Premium revenue is
    displayed as 39.69bn, compared with advertising revenue of 4.43bn.
2.  **Premium subscriber penetration is approximately 39%.** The
    dashboard displays a penetration measure of 0.39.
3.  **Cash-flow indicators are prominent.** Operating cash flow is
    displayed as 7.40bn and free cash flow as 7.27bn.
4.  **The regional view highlights Other Countries.** The country
    revenue visual identifies Other Countries as the largest displayed
    category.
5.  **The chart page supports track and artist comparisons.** It
    provides views of streams, rankings, chart entries and leading
    tracks or artists.

These are observations from the project's prepared dataset and report,
not claims about Spotify's official current financial performance.

------------------------------------------------------------------------

## Data Validation and Known Checks

The dashboard review identified a few items that should be reconciled
before the report is treated as a final business-performance statement:

-   **Total streams:** the Executive Overview displays 32bn, while the
    Spotify Charts page KPI displays 28bn. Confirm whether this is
    caused by different source tables, filters or aggregation logic.
-   **Chart entries:** the chart page KPI displays 7K, while its
    key-insight text refers to 8K. Align the narrative with the
    underlying measure.
-   **Country revenue:** the Revenue & Monetization table appears to
    repeat a large value across multiple country rows. Validate the
    source data, country field, relationships and filter context.
-   **Units and currency:** clearly document the currency and scale used
    for financial values (for example, whether values are in EUR and
    whether "bn" is the intended scale).
-   **Period filtering:** test slicers and relationships across all
    pages to confirm that visuals respond as intended.
-   **Percentage formatting:** format ratio measures as percentages
    where appropriate and verify that values such as 0.39 are
    interpreted as 39%.

These checks are included to improve data quality and transparency. Some
differences may be expected if visuals use different filters or
aggregation scopes.

------------------------------------------------------------------------

## Project Structure

A suggested GitHub repository structure is:

``` text
spotify-business-performance-analysis/
│
├── README.md
│
├── dashboard/
│   └── Spotify_Business_Performance_Analysis.pbix
│
├── screenshots/
│   ├── executive-overview.png
│   ├── revenue-monetization.png
│   ├── financial-health.png
│   ├── users-subscriber-intelligence.png
│   └── spotify-charts-music-intelligence.png
│
├── sql/
│   └── spotify_dashboard.sql
│
├── dax/
│   └── all_measures.txt
│
└── documentation/
    └── project-documentation.docx
```

This is a recommended structure. Add the files to the repository using
the names and folders that match the actual files you choose to publish.

------------------------------------------------------------------------

## How to Explore the Project

1.  Clone or download this repository.
2.  Open the `.pbix` file in **Power BI Desktop**.
3.  If the report uses an external MySQL connection, configure the
    appropriate data-source credentials and connection settings.
4.  Refresh the data if the source database and required datasets are
    available.
5.  Navigate through the five report pages.
6.  Use the available slicers and filters to explore periods, revenue,
    financial indicators, subscribers and chart performance.

**Note:** Do not upload database passwords, access tokens or other
credentials to GitHub. If the PBIX file depends on a local database,
document the required connection setup without publishing secrets.

------------------------------------------------------------------------

## Skills Demonstrated

-   SQL and relational database fundamentals
-   Data importing and preparation
-   Data cleaning and transformation using Power Query
-   Append Queries and Unpivot transformations
-   Data modelling and relationship management
-   Date/period dimension design
-   DAX measure creation
-   KPI development and financial analysis
-   Interactive dashboard design
-   Data storytelling and insight communication
-   Data validation and quality checking

------------------------------------------------------------------------

## Author

**Deepika V.**\
**Student Code:** AF05361670\
**Training Organization:** Anudip Foundation\
**Course:** Data Business Analysis with AI\
**Project:** STREAMSCOPE 360 - Spotify Global Music Intelligence

------------------------------------------------------------------------

## Acknowledgement

This project was completed as part of the **Data Business Analysis with
AI** course at **Anudip Foundation**. The project provided practical
experience in using MySQL and Power BI to prepare, model, analyse and
communicate data through an interactive business intelligence dashboard.

------------------------------------------------------------------------

*Thank you for visiting this project repository.*
