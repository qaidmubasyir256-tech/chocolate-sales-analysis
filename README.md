# Global Chocolate Sales: Exploratory Data Analysis & Business Intelligence

**Tech Stack:** Python 3.9+ | Pandas | Matplotlib | Jupyter Notebook  
**Domain:** Retail Analytics & Supply Chain Performance  

An end-to-end exploratory data analysis (EDA) evaluating international chocolate sales transactions across six global markets. This project examines revenue drivers, regional demand variations, sales representative efficiency, and high-velocity product categories to provide actionable commercial intelligence.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Dataset Architecture](#dataset-architecture)
- [Data Cleaning & Transformation Pipeline](#data-cleaning--transformation-pipeline)
- [Key Business Insights](#key-business-insights)
  - [1. Geographic Distribution & Shipping Leaders](#1-geographic-distribution--shipping-leaders)
  - [2. Sales Representative Performance Analysis](#2-sales-representative-performance-analysis)
  - [3. Product Demand & Volume Leaders](#3-product-demand--volume-leaders)
  - [4. Monthly Seasonality & Sales Dynamics](#4-monthly-seasonality--sales-dynamics)
- [Actionable Recommendations](#actionable-recommendations)
- [Repository Structure](#repository-structure)
- [Local Setup & Reproduction](#local-setup--reproduction)
- [Author & Acknowledgments](#author--acknowledgments)

---

## Executive Summary

This study evaluates **1,094 transactional records** sourced from global chocolate retailers and e-commerce marketplaces across six core countries: **Australia, Canada, India, New Zealand, the United Kingdom, and the United States**.

Using **Python, Pandas, and Matplotlib**, raw sales figures were cleaned, structured, and analyzed to extract strategic business metrics:

- **Top Destination Markets:** Australia (32,647 boxes), Canada (31,221 boxes), and the United Kingdom (30,265 boxes) account for the highest shipping volume.
- **Top Commercial Contributor:** Ches Bonnell led overall revenue generation with **$320,901.00**, while Kelci Walkden recorded the highest transaction frequency (**54 closed deals**).
- **Core Product Driver:** **50% Dark Bites** emerged as the single highest-volume product globally, totaling **9,792 boxes shipped**.

---

## Dataset Architecture

The underlying dataset (`Chocolate_Sales.csv`) comprises six primary fields:

| Field Name | Type | Description |
| :--- | :--- | :--- |
| `Sales Person` | Categorical / String | Name of the assigned sales representative |
| `Country` | Categorical / String | Destination market of the transaction |
| `Product` | Categorical / String | Specific chocolate product line sold |
| `Date` | Datetime / String | Transaction date recorded in `DD-MMM-YY` format |
| `Amount` | Numerical / Float | Gross transaction revenue generated in USD |
| `Boxes Shipped` | Numerical / Integer | Total quantity of cartons/boxes shipped |

---

## Data Cleaning & Transformation Pipeline

Prior to exploratory analysis, a validation and preprocessing pipeline was executed:

1. **Duplicate Detection:** Verified zero duplicated records using `df.duplicated().sum()`.
2. **Missing Value Audit:** Confirmed complete data integrity with zero null or empty cells across all columns via `df.isnull().sum()`.
3. **Currency Conversion:** Removed string currency markers (`$`) and comma separators (`,`) from `Amount`, casting values to floating-point numeric types (`float`).
4. **Temporal Feature Engineering:** Converted date strings into pandas datetime objects, extracted month attributes, and structured them chronologically from January through August.

```python
# Clean Amount column to numeric float
df['Amount'] = df['Amount'].astype(str).str.replace('[$,]', '', regex=True).astype(float)

# Standardize date and establish chronological ordering
df['Date'] = pd.to_datetime(df['Date'], format='%d-%b-%y')
df['Month'] = df['Date'].dt.month_name()
month_order = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August']
df['Month'] = pd.Categorical(df['Month'], categories=month_order, ordered=True)
```

---

## Key Business Insights

### 1. Geographic Distribution & Shipping Leaders

Sales transactions took place across six international regions: Australia, Canada, India, New Zealand, the UK, and the USA.

The top three shipment destinations by total box volume were:
1. **Australia:** 32,647 boxes shipped
2. **Canada:** 31,221 boxes shipped
3. **United Kingdom:** 30,265 boxes shipped

*Market Penetration:* In high-growth emerging territories like India, all 22 distinct catalog items (including 85% Dark Bars, Smooth Silky Salty, Eclairs, and Mint Chip Choco) achieved sales transactions, demonstrating broad product appeal.

---

### 2. Sales Representative Performance Analysis

Representative performance was evaluated across two core dimensions: **Gross Revenue Generated** and **Deal Closing Frequency**.

#### Top 10 Sales Representatives by Total Revenue

| Rank | Sales Representative | Total Revenue ($) |
| :---: | :--- | :---: |
| 1 | **Ches Bonnell** | $320,901.00 |
| 2 | **Oby Sorrel** | $316,645.00 |
| 3 | **Madelene Upcott** | $316,099.00 |
| 4 | **Brien Boise** | $312,816.00 |
| 5 | **Kelci Walkden** | $311,710.00 |
| 6 | **Van Tuxwell** | $303,149.00 |
| 7 | **Dennison Crosswaite** | $291,669.00 |
| 8 | **Beverie Moffet** | $278,922.00 |
| 9 | **Kaine Padly** | $266,490.00 |
| 10 | **Marney O'Breen** | $259,742.00 |

#### Deal Frequency Leaders (Top 5)

| Rank | Sales Representative | Total Deals Closed |
| :---: | :--- | :---: |
| 1 | **Kelci Walkden** | 54 transactions |
| 2 | **Brien Boise** | 53 transactions |
| 3 | **Van Tuxwell** | 51 transactions |
| 4 | **Beverie Moffet** | 50 transactions |
| 5 | **Dennison Crosswaite** / **Oby Sorrel** | 49 transactions each |

*Operational Takeaway:* While Kelci Walkden and Brien Boise closed the highest number of transactions, Ches Bonnell achieved the top revenue position by closing larger average transaction sizes.

---

### 3. Product Demand & Volume Leaders

Consumer preference showed high concentration in dark chocolate lines and specialty flavor formulations.

#### Top 10 Products by Total Boxes Shipped

| Rank | Product Line | Boxes Shipped |
| :---: | :--- | :---: |
| 1 | **50% Dark Bites** | 9,792 |
| 2 | **Smooth Silky Salty** | 8,810 |
| 3 | **Eclairs** | 8,757 |
| 4 | **Caramel Stuffed Bars** | 8,717 |
| 5 | **Spicy Special Slims** | 8,685 |
| 6 | **Drinking Coco** | 8,660 |
| 7 | **Milk Bars** | 8,330 |
| 8 | **Peanut Butter Cubes** | 8,304 |
| 9 | **After Nines** | 8,257 |
| 10 | **White Choc** | 8,240 |

---

### 4. Monthly Seasonality & Sales Dynamics

Analysis across the eight-month period (January through August) demonstrated:
- Consistent order baselines across Q1 and Q2.
- Noticeable mid-year volume spikes in June and July across key Commonwealth markets (Australia, Canada, UK).
- Steady geographic order balance with low variance in total transaction count per month.

---

## Actionable Recommendations

1. **Regional Inventory Optimization:** Maintain primary warehouse safety stock in Australia, Canada, and the UK, focusing particularly on high-velocity items (*50% Dark Bites* and *Smooth Silky Salty*) to prevent supply chain bottlenecks.
2. **Sales Strategy Alignment:** Encourage knowledge transfer between deal-volume leaders (Kelci Walkden) and high-ticket closers (Ches Bonnell) to lift average deal sizes across the sales force.
3. **Targeted SKU Expansion:** Capitalize on the strong demand for dark chocolate bite-sized formats and sweet-savory combinations by expanding complementary seasonal SKUs.

---

## Repository Structure

```
chocolate-sales-analysis/
│
├── data/
│   └── Chocolate_Sales.csv          # Raw transaction dataset
│
├── notebooks/
│   └── chocolate_sales_eda.ipynb    # Clean Jupyter notebook containing code & visual outputs
│
├── images/
│   ├── top_countries_shipped.png     # Visual: Top 3 Shipping Countries
│   ├── monthly_sales_country.png     # Visual: Grouped Monthly Sales by Country
│   ├── transactions_salesperson.png  # Visual: Transactions per Sales Representative
│   └── top_products_shipped.png      # Visual: Top 10 Products by Box Volume
│
├── requirements.txt                 # Project environment dependencies
├── .gitignore                       # Standard Git exclusions
├── LICENSE                          # Project license
└── README.md                        # Project documentation homepage
```

---

## Local Setup & Reproduction

To reproduce this analysis locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/chocolate-sales-analysis.git
   cd chocolate-sales-analysis
   ```

2. **Set up a virtual environment (recommended):**
   ```bash
   python -m venv venv
   # On macOS/Linux:
   source venv/bin/activate
   # On Windows:
   venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/chocolate_sales_eda.ipynb
   ```

---

## Author & Acknowledgments

- **Author:** Muhammad Qaid Mubasyir bin Yahya
- **Academic Context:** CPC152 Foundations and Programming for Data Analytics, School of Computer Sciences, Universiti Sains Malaysia (USM).
- **Core Libraries:** Python, Pandas, Matplotlib, Jupyter.
