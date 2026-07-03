# RSC TOP SALES DASHBOARD

**An interactive sales analytics dashboard built in Tableau for Restaurant Support Center (RSC), powered by a single SQL query against the Northwind database.**

The dashboard surfaces top-performing countries, product categories, and customer companies in one view, with cross-filtering that lets business users explore relationships between geography, product mix, and accounts without writing a single query. ![RSC Top Sales Dashboard](./rsc_assets/dashboard_screenshot.png)

---

## Executive Summary

The RSC sales team lacked a fast, self-service way to see who their top performers were across markets, product categories, and customer accounts. Answering routine questions — *"Who are our biggest customers this year?"* or *"Which categories sell best in a given country?"* — required an analyst to manually query the database and assemble ad-hoc reports, consuming an estimated 5–10 hours per week and leaving decision-makers waiting one to two days for answers that were often stale by the time they arrived.

This project delivers a single, interactive **TOP SALES DASHBOARD** that replaces that manual bottleneck. Built on one custom SQL query returning roughly 2,155 rows from the Northwind database, the dashboard presents three "Top 10" charts (Country, Category, Company), a detailed sales table, and a single-select Year filter. Every chart is cross-filtered: clicking any bar instantly narrows every other view, so a user can move from *"USA is our top market"* to *"here are the categories and companies driving that"* in a couple of clicks.

The result is a shift from **reactive to proactive** sales management. Instead of waiting on report requests, the RSC team explores their own data in seconds. The design deliberately keeps a sophisticated data layer (multi-CTE SQL with window functions) hidden behind a clean, approachable interface, so non-technical users adopt it immediately while the underlying logic remains maintainable and performant.

---

## Business Problem

The dashboard was built to address four connected pain points:

1. **Lack of sales visibility.** No single source of truth for top performers; data was scattered and hard to rank quickly across dimensions.
2. **Manual reporting bottleneck.** Analysts spent 5–10 hours per week producing ad-hoc reports, and sales reps waited 1–2 days for answers to simple questions.
3. **Poor decision-making speed.** By the time reports were delivered, opportunities had often passed; decisions leaned on gut feel rather than current data.
4. **Disconnected analysis.** Understanding relationships (for example, "what categories sell best in Germany?") required stitching together multiple separate reports.

---

## Solution Overview

A single interactive Tableau dashboard that is self-service, visual, and cross-filterable:

- **Self-service access** for the entire sales team, refreshed from the Northwind data source.
- **Clear Top 10 rankings** across three key dimensions — Country, Category, and Company.
- **Interactive cross-filtering** — clicking any chart element filters the other two charts and the details table.
- **Contextual detail table** including each company's peak sales month for seasonal insight.
- **Year filter** (single-select) enabling clean year-over-year comparison.

---

## Dashboard Layout

The build evolved past the original spec to include KPI summary cards and a trend line, in addition to the three required Top 10 charts:

```
┌─────────────────────────────────────────────────────────────────────┐
│  [RSC LOGO]            TOP SALES DASHBOARD                   [ℹ]     │  ← Header
├───────────────┬───────────────────┬───────────────────┬─────────────┤
│ Year Filter   │   Total Sales     │  Customer Count    │Product Count│  ← Filters + KPI cards
│ Country Filter│   1,354,459       │        89          │     77      │
├───────────────┴───────────────────┴───────────────────┴─────────────┤
│                       Monthly Sales Trend (line chart)               │  ← Added beyond original spec
├──────────────────┬──────────────────┬────────────────────────────────┤
│  TOP 10 BY       │  TOP 10 BY       │  TOP 10 BY                     │
│  COUNTRY         │  PRODUCT NAME    │  COMPANY                       │  ← 3 cross-filtering charts
│  (bar chart)     │  (bar chart)     │  (bar chart)                   │
├──────────────────┴──────────────────┴────────────────────────────────┤
│  CUSTOMER ORDER DETAILS                                               │
│  Company | City | Country | Category | Product | Month of Highest    │  ← Details table
│  Sales | Sales                                                        │
└─────────────────────────────────────────────────────────────────────┘
```

**Note:** The middle chart ended up ranking Top 10 by **Product Name** rather than Category Name, and a **Country filter** was added alongside Year — both refinements made during the build that go beyond the original requirements.

---

## Data Architecture

### Source
The **Northwind** sample database, which uses a normalized (snowflake-leaning) schema. The dashboard query denormalizes this into a single flat analytical view optimized for Tableau.

### Query design
A single custom SQL query built from three chained CTEs:

1. **`SalesData`** — Joins five tables (`Orders` → `Order Details` → `Products` → `Categories` → `Customers`) and computes sales before discount, sales after discount, and discount amounts, along with time dimensions (year, month, month name).
2. **`CompanyMonthlySales`** — Aggregates the first CTE to monthly totals per company, the building block for finding each company's peak month.
3. **`CompanyPeakMonth`** — Applies `ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY MonthlyTotalSales DESC)` so that rank 1 marks each company's highest-sales month.

The final `SELECT` joins these together, using `SUM() OVER (PARTITION BY CustomerID)` window functions to carry company-level totals alongside order-level detail, and a `LEFT JOIN` to the peak-month CTE so no sales rows are lost if a peak can't be computed.

<details>
<summary><strong>View full SQL query</strong> (click to expand)</summary>

```sql
-- =============================================
-- Custom SQL Query for Tableau Dashboard
-- TOP SALES DASHBOARD - Northwind Database
-- =============================================
-- This query retrieves all necessary data for the dashboard including:
-- - Company (Customer) information
-- - Category and Product details
-- - Sales metrics (before and after discount)
-- - Time dimensions (Year, Month)
-- - Month of highest sales for each company
-- =============================================

WITH SalesData AS (
    -- Main sales data with all dimensions
    SELECT 
        -- Customer Information
        c.CustomerID,
        c.CompanyName,
        c.City,
        c.Country,
        
        -- Product Information
        p.ProductID,
        p.ProductName,
        cat.CategoryID,
        cat.CategoryName,
        
        -- Order Information
        o.OrderID,
        o.OrderDate,
        YEAR(o.OrderDate) AS OrderYear,
        MONTH(o.OrderDate) AS OrderMonth,
        DATENAME(MONTH, o.OrderDate) AS MonthName,
        
        -- Sales Calculations
        od.Quantity,
        od.UnitPrice,
        od.Discount,
        (od.Quantity * od.UnitPrice) AS SalesBeforeDiscount,
        (od.Quantity * od.UnitPrice * (1 - od.Discount)) AS SalesAfterDiscount,
        (od.Quantity * od.UnitPrice * od.Discount) AS DiscountAmount
        
    FROM 
        Orders o
        INNER JOIN [Order Details] od ON o.OrderID = od.OrderID
        INNER JOIN Products p ON od.ProductID = p.ProductID
        INNER JOIN Categories cat ON p.CategoryID = cat.CategoryID
        INNER JOIN Customers c ON o.CustomerID = c.CustomerID
),

CompanyMonthlySales AS (
    -- Calculate monthly sales by company to find peak month
    SELECT 
        CustomerID,
        CompanyName,
        OrderYear,
        OrderMonth,
        MonthName,
        SUM(SalesAfterDiscount) AS MonthlyTotalSales
    FROM 
        SalesData
    GROUP BY 
        CustomerID,
        CompanyName,
        OrderYear,
        OrderMonth,
        MonthName
),

CompanyPeakMonth AS (
    -- Identify the month with highest sales for each company
    SELECT 
        CustomerID,
        CompanyName,
        OrderYear,
        OrderMonth,
        MonthName,
        MonthlyTotalSales,
        ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY MonthlyTotalSales DESC) AS SalesRank
    FROM 
        CompanyMonthlySales
)

-- Final SELECT with all required columns
SELECT 
    -- Customer/Company Information
    sd.CompanyName,
    sd.City,
    sd.Country,
    
    -- Product Information
    sd.CategoryName,
    sd.ProductName,
    
    -- Time Dimensions
    sd.OrderYear,
    sd.OrderMonth,
    sd.MonthName,
    sd.OrderDate,
    
    -- Sales Metrics - Before Discount
    sd.SalesBeforeDiscount,
    
    -- Sales Metrics - After Discount
    sd.SalesAfterDiscount,
    
    -- Discount Information
    sd.DiscountAmount,
    sd.Discount AS DiscountRate,
    
    -- Aggregated Sales by Company
    SUM(sd.SalesBeforeDiscount) OVER (PARTITION BY sd.CustomerID) AS CompanyTotalSalesBeforeDiscount,
    SUM(sd.SalesAfterDiscount) OVER (PARTITION BY sd.CustomerID) AS CompanyTotalSalesAfterDiscount,
    
    -- Peak Month Information for each Company
    pm.MonthName AS MonthOfHighestSales,
    CONCAT(pm.OrderYear, '-', RIGHT('0' + CAST(pm.OrderMonth AS VARCHAR(2)), 2)) AS YearMonthOfHighestSales,
    pm.MonthlyTotalSales AS HighestMonthSalesAmount,
    
    -- Additional Identifiers (useful for drill-down)
    sd.CustomerID,
    sd.ProductID,
    sd.CategoryID,
    sd.OrderID

FROM 
    SalesData sd
    LEFT JOIN CompanyPeakMonth pm ON sd.CustomerID = pm.CustomerID AND pm.SalesRank = 1

ORDER BY 
    sd.OrderDate DESC,
    sd.CompanyName,
    sd.ProductName;
```


### Key design decisions

| Decision | Rationale |
|----------|-----------|
| `INNER JOIN` across fact/dimension tables | Analysis targets complete transactions only; an order with no line items isn't meaningful for sales ranking. |
| `PARTITION BY CustomerID` (not CompanyName) | CustomerID is the primary key — guaranteed unique, faster to partition on, and stable if a company name changes. |
| `LEFT JOIN` to `CompanyPeakMonth` | Preserves all sales rows even in edge cases where the peak-month calculation returns nothing. |
| Denormalized flat output | Tableau aggregates a single wide table faster than navigating five joins at query time, and cross-filtering becomes trivial. |
| Window functions over correlated subqueries | Peak month and company totals compute in a single pass instead of once per row, keeping the query well under a second. |

---

## Key Metrics & Fields

**Primary dimensions:** Country, CategoryName, CompanyName
**Primary measure:** `SalesAfterDiscount` (aggregated as `SUM`)
**Filter:** `OrderYear` (single-select)

**Details table columns:** CompanyName, City, Country, CategoryName, ProductName, TotalSales (`SUM(SalesAfterDiscount)`), MonthOfHighestSales

**Additional available metrics:** SalesBeforeDiscount, DiscountAmount, DiscountRate, YearMonthOfHighestSales, HighestMonthSalesAmount

**Useful calculated fields:**
- Discount Impact % — `(SUM([DiscountAmount]) / SUM([SalesBeforeDiscount])) * 100`
- Number of Orders — `COUNTD([OrderID])`
- Average Order Value — `SUM([SalesAfterDiscount]) / COUNTD([OrderID])`

---

## Interactivity

Three filter actions provide bidirectional cross-filtering:

| Action | Source | Targets | Run on | On clear |
|--------|--------|---------|--------|----------|
| Filter by Country | Top 10 Countries | Categories, Companies, Details | Select | Show all values |
| Filter by Category | Top 10 Categories | Countries, Companies, Details | Select | Show all values |
| Filter by Company | Top 10 Companies | Countries, Categories, Details | Select | Show all values |

Combined with the Year filter (applied to all worksheets using the data source), users can slice the entire dashboard by time and then drill in from any of the three dimensions.

---

## Expected Business Impact

**Time savings**
- Roughly 80% reduction in ad-hoc report requests.
- Answering "who are our top customers?" drops from ~2 hours of manual querying to about 10 minutes.
- An estimated 5–10 analyst hours per week freed up.

**Decision speed**
- Insights available in seconds rather than 1–2 days.
- Data accessible during live customer conversations and pipeline reviews.

**Strategic value**
- Identify at-risk top accounts before they churn.
- Spot seasonal buying patterns via each company's peak sales month.
- Recognize discount-heavy markets that erode margin.
- Surface cross-sell opportunities by seeing what categories an account does and doesn't buy.

> **Note on figures:** The impact numbers above are projections and illustrative estimates developed for this project's business case, not audited production results. Treat them as planning assumptions to validate once the dashboard is live.

---

## Project Files

| File | Purpose |
|------|---------|
| `Tableau_CustomSQL_Query.sql` | The single custom SQL query powering the dashboard (~2,155 rows). |
| `Tableau_Dashboard_Build_Guide.txt` | Full step-by-step build instructions (data connection → publish). |
| `Data_Dictionary.txt` | Definition and usage guidance for every field. |
| `Quick_Reference_Guide.txt` | Fast lookup for fields, formulas, actions, and troubleshooting. |
| `Tableau_Info_Icon_Implementation_Guide.txt` | How to add the Problem/Solution/Impact info icon to the header. |
| `README.md` | This document. |

---

## Possible Enhancements

- KPI cards for total sales, order count, and unique customers.
- A time-series trend line for the selected dimension.
- A geographic map for country-level sales.
- A before/after discount comparison view.
- Year-over-year growth indicators.
- Row-level security so managers and agents see scoped data.

---

## Tech Stack

**Tableau Desktop** (visualization and dashboard actions) · **SQL** (Microsoft SQL Server / PostgreSQL, custom query with CTEs and window functions) · **Northwind** sample database.

