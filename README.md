# Supermar![Supermart Grocery Sales Dashboard Banner](assets/banner.svg)

# Supermart Grocery Sales Dashboard

**Live Dashboard:** [https://punith2412.github.io/supermart-grocery-sales-dashboard/](https://punith2412.github.io/supermart-grocery-sales-dashboard/)

**Student:** PUNITH KUMAR PATIL M  
**Tool used:** Microsoft Excel & Interactive Web Showcase

---

## Dashboard Preview

![Supermart Grocery Sales Dashboard Preview](assets/preview.svg)

![Excel Dashboard Screenshot](screenshots/dashboard.png)

---

## 1. Project Overview

This project delivers a clear, management-friendly sales dashboard for Supermart's grocery business.

The dashboard is designed for **Ram** to present to the management team. It consolidates Sales, Profit, Product & Category performance, Discount impact, and Geographic performance into one easy-to-understand view so that leadership can quickly assess business health and take decisions without examining the full dataset.

---

## 2. Dataset

| Attribute | Details |
|-----------|---------|
| Total Orders | 9,994 |
| Columns | 11 |

---

## 3. Live Web Dashboard

Explore the interactive showcase and KPIs live on GitHub Pages:  
👉 **[Launch Supermart Grocery Sales Dashboard](https://punith2412.github.io/supermart-grocery-sales-dashboard/)**t Grocery Sales Dashboard

**Student:** PUNITH KUMAR PATIL M  
**Tool used:** Microsoft Excel

---

## 1. Project Overview

This project delivers a clear, management-friendly sales dashboard for Supermart’s grocery business.  

The dashboard is designed for **Ram** to present to the management team. It consolidates Sales, Profit, Product & Category performance, Discount impact, and Geographic performance into one easy-to-understand view so that leadership can quickly assess business health and take decisions without examining the full dataset.

---

## 2. Dataset

| Attribute              | Details                                      |
|------------------------|----------------------------------------------|
| Total Orders           | 9,994                                        |
| Columns                | 11                                           |
| Date Range             | January 2015 – December 2018                 |
| Categories             | 7 (Snacks, Eggs/Meat/Fish, Fruits & Veggies, Bakery, Beverages, Food Grains, Oil & Masala) |
| Sub-Categories         | 23                                           |
| Regions                | West, East, Central, South (North has 1 order) |
| State                  | Tamil Nadu only                              |
| Cities                 | 24                                           |

The dashboard fully addresses all four objectives in the project brief:
1. Overall Sales Performance  
2. Product Performance  
3. Profit and Discount Relationship  
4. Geographic Performance  

---

## 3. Data Preparation

**Data Quality Checks**
- No missing values in key columns (Sales, Profit, Discount, Category, Region, City)
- Order IDs are unique
- Date formats were mixed (`dd-mm-yyyy` and `mm/dd/yyyy`); parsed carefully into a consistent datetime format
- All monetary values validated as positive

**Derived Fields Created**
- `YearMonth` – for monthly trend analysis
- `Discount_Band` – 10-15%, 16-25%, 26-35% for discount analysis
- `Profit_Margin` – Profit ÷ Sales × 100

---

## 4. KPI Definitions

| KPI                    | Formula / Definition                          |
|------------------------|-----------------------------------------------|
| Total Sales            | Sum of `Sales`                                |
| Total Profit           | Sum of `Profit`                               |
| Total Orders           | Count of Order ID                             |
| Average Order Value    | Total Sales ÷ Total Orders                    |
| Profit Margin %        | (Total Profit ÷ Total Sales) × 100            |
| Average Discount %     | Mean of `Discount` × 100                      |

---

## 5. Dashboard Preview

![Supermart Grocery Sales Dashboard](screenshots/dashboard.png)

> Open `dashboard/Supermart_Grocery_Dashboard.xlsx` → sheet **Dashboard** for the full interactive version with charts and tables.

---

## 6. Key Findings

1. **Healthy overall performance**  
   The business generated **₹1.50 Cr** in sales and **₹0.37 Cr** in profit, delivering a solid **25.1% profit margin** across 9,994 orders (2015–2018). Average Order Value is approximately ₹1,497.

2. **Categories are well balanced**  
   Eggs, Meat & Fish and Snacks lead in sales (≈ ₹22.7 L and ₹22.4 L respectively). All seven categories contribute meaningfully; no single category exceeds ~15% of total sales, indicating healthy diversification.

3. **West Region is the strongest market**  
   West contributes the highest sales (₹47.99 L) and profit, followed by East. South is the smallest of the four main regions. North has only one order and is negligible.

4. **Discount has almost no relationship with Profit**  
   Correlation between Discount and Profit is effectively **zero (r ≈ 0.00)**. Profit margin stays nearly identical (~25%) across the 10-15%, 16-25%, and 26-35% discount bands. Higher discounts are not eroding profitability in this dataset.

5. **City-level concentration**  
   Kanyakumari, Vellore, Bodi, Tirunelveli and Perambalur are the top cities by sales. A few high-sales cities show slightly lower margins and deserve margin monitoring.

---

## 7. Recommendations

1. **Protect margin while using discounts strategically**  
   Since discount level does not currently hurt profit, the business can continue promotional pricing for volume growth. However, monitor high-discount orders on lower-margin sub-categories to prevent future erosion.

2. **Double down on West and East regions**  
   These two regions already deliver the majority of sales and profit. Prioritise inventory, promotions and store support here while running controlled growth experiments in Central and South.

3. **Focus on top cities for operational excellence**  
   Concentrate delivery efficiency, stock availability and local promotions on the top 8–10 cities (Kanyakumari, Vellore, Bodi, etc.) that drive the bulk of revenue.

4. **Review lower-margin sub-categories with high sales**  
   Identify sub-categories that generate strong sales but sit at the lower end of the margin range and explore supplier negotiations or slight price adjustments.

---

## 8. How to Use the Dashboard

1. Open `dashboard/Supermart_Grocery_Dashboard.xlsx`.
2. Go to the **Dashboard** sheet for the complete visual summary (KPIs, trend, category, region, discount analysis and city performance).
3. Supporting sheets:
   - `Raw_Data` – Original dataset
   - `Cleaned_Data` – Dataset with helper columns
   - `Aggregates` – All summary tables (useful for Power BI import later)

---

## 9. Limitations

- All data belongs to a single state (Tamil Nadu); inter-state comparison is not possible.
- No customer demographics, payment method or fulfilment channel data.
- Discount reason and promotion type are not available.
- One region (North) has only a single order and should be treated as an outlier.
- Scatter chart uses a sample of orders for readability; the correlation result is based on the full dataset.

---

### Repository Structure

```
supermart-grocery-sales-dashboard/
├── README.md
├── data/
│   └── Supermart_Grocery_Sales.csv
├── dashboard/
│   └── Supermart_Grocery_Dashboard.xlsx
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
