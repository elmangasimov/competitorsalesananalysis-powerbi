Competitor Sales Analysis

An interactive Power BI report that benchmarks the sales performance of Sintec against 13 competing manufacturers across products, countries and time. It tracks revenue, year-over-year growth and market share, and includes AI-driven visuals for finding what is behind the numbers.

Business question: How is Sintec performing against its competitors, where is it winning or losing, and what drives the change in revenue?

Table of Contents
Report Overview
Data Model
DAX Measures
Data Sources & Transformations
Getting Started
Tech Stack
Repository Structure
Report Overview

The report has two pages, plus bookmarks for guided navigation.

Page 1: Competitor Sales Analysis
Visual	What it shows
Manufacturer logo slicer	Filter the whole page to one or more competitors
Date slicer	Restrict the analysis to a time window
Gauge	Revenue against the prior-year target (PY Sales)
Card	Sintec Market Share
Pie chart	Revenue split by country
Line chart	Revenue trend with a Year > Quarter > Month > Day drill-down; % Growth in the tooltip
Matrix	Revenue, prior-year sales, % Growth and a share calculation, drilling from Category > Segment > Product
Bookmark navigator	One-click jumps between saved views (below)

Bookmarks

Competitor Sales Analysis (default view)
Year 2021 Revenue MoM Trend
Revenue by category for USA
Sintec Revenue by Country
Page 2: Insights (drillthrough)

A drillthrough page keyed on Country: right-click a country on Page 1 to land here, already filtered.

Visual	What it shows
Manufacturer logo slicer	Filter by competitor
KPI cards	Total Revenue, % Growth, PY Sales
Decomposition tree	Break revenue down by Category, Segment and Product
Key influencers	What drives revenue, using Manufacturer, date levels and product hierarchy as explanatory fields
Data Model

A star schema with one fact table and three dimensions, plus a calendar table.

Manufacturer 1 ──< Products 1 ──< Sales >── 1 Geography
                                    │
                               (Date table, used for time intelligence)
Table	Type	Rows (approx.)	Key columns
Sales	Fact	914K	ProductID, Date, Zip, Country, Units, Revenue
Products	Dimension	2.4K	ProductID, Product, Segment, Category, ManufacturerID, Price Value, Currency
Manufacturer	Dimension	14	ManufacturerID, Manufacturer, Logo
Geography	Dimension	177K	Zip, City, State, Region, District, Country
Date	Calendar	1.8K	Date (2017-01-01 to 2021-12-31)

Relationships (all many-to-one, single direction, active):

Sales[ProductID] to Products[ProductID]
Products[ManufacturerID] to Manufacturer[ManufacturerID]
Sales[ZipCountry] to Geography[ZipCountry]

ZipCountry is a calculated column (Zip & "," & Country) on both Sales and Geography. It is needed because the same ZIP code can exist in more than one country.

The sales data currently covers 2019-2021, with roughly $363M in total revenue.

Dimensions in the data

Countries: USA, Canada, Mexico, Germany, Japan, Nigeria
Categories: Urban, Rural, Mix, Youth
Segments: Regular, Moderation, Extreme, Convenience, Productivity, Select, Youth, All Season
Manufacturers: Atlas, Aquatail, Affinity, Sintec, Fabrean, Lignum, Artisans, Ondex, Diament, Ductal, Inventio, Pneuma, Verilim, Proterra
DAX Measures

All measures live in the Sales table.

DAX
PY Sales =
CALCULATE (
    SUM ( Sales[Revenue] ),
    SAMEPERIODLASTYEAR ( 'Date'[Date] )
)
DAX
% Growth =
DIVIDE (
    SUM ( Sales[Revenue] ) - [PY Sales],
    [PY Sales]
)
DAX
Sintec Revenue =
CALCULATE (
    SUM ( Sales[Revenue] ),
    Manufacturer[ManufacturerID] = 4
)
DAX
Sintec Market Share =
DIVIDE (
    Sales[Sintec Revenue],
    SUM ( Sales[Revenue] ),
    0
)

Sintec is identified by ManufacturerID = 4.

Manufacturer logos are loaded from image URLs on GitHub (raw.githubusercontent.com/deepeshx/CompanyLogo).
Author

Your Name: Elman Gasimov
Linkedin: [Elman Gasimov](https://www.linkedin.com/in/elman-gasimov-56331a124/)
