# sales-report-analysis
Sales report analysis for Nova Electronics (2024–2025, EGP) using Excel with dynamic filters and KPIs.
# Nova Electronics — Sales Report Analysis

An Excel-based sales analysis project built around **`8 Sales Report.xlsx`** (practice dataset for **Nova Electronics**, amounts in **EGP**), covering order transactions, date-filtered reporting, and lookup lists.

## Dataset Overview

* **Source File:** `8 Sales Report.xlsx`
* **Sheets:** `Tasks`, `Report`, `Orders`, `Lists`
* **Orders Scope:** 2,000 orders (`ORD-10001` to `ORD-12000`) from **2024-01-01** to **2025-12-31**
* **Total Units Sold (`Qty`):** 2,842
* **Total Net Sales:** 34,132,900.00 EGP
* **Average / Median Order Net Sales:** 17,066.45 EGP / 15,725.00 EGP
* **Coverage:** 17 products across 5 categories, 12 sales reps, 12 cities (5 regions), and 4 channels

## Key Breakdowns (from `Orders`)

| Dimension | Top Segments (Net Sales in EGP) |
| :--- | :--- |
| **Category** | Home Appliances (10,537,025) · Mobiles (8,326,361) · Laptops (7,527,851) · TVs (5,950,495) · Accessories (1,791,168) |
| **Channel** | Website (11,417,017) · Showroom (9,510,503) · Mobile App (9,004,899) · Phone (4,200,481) |
| **Region** | Greater Cairo (16,333,073) · Upper Egypt (6,284,817) · Delta (5,796,772) · Alexandria & Coast (3,207,282) · Canal (2,510,956) |
| **Payment Mix** | Installments (37.7%) · Card (37.6%) · Cash (24.7%) |

## Schema Highlights (`Orders`)

`Order ID`, `Order Date`, `Customer Name`, `City`, `Region`, `Channel`, `Sales Rep`, `Category`, `Product`, `Unit Price`, `Qty`, `Discount`, `Net Sales`, `Payment`

## How to Use

1. Download or open **`8 Sales Report.xlsx`** in Microsoft Excel or LibreOffice Calc.
2. Review the `Tasks` sheet for the practice requirements and `Lists` for dropdown/filter values.
3. Update the date parameters and yellow input cells in `Report` to inspect filtered results.

## Planned Improvements

* Add a `charts/` or `images/` folder with exported visuals (revenue by category, channel, region, and monthly trend).
* Document exact formulas, pivot tables, or Power Query / Python cleaning steps used on `Report`.
