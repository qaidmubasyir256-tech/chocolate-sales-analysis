

# Chocolate Sales Data Analysis Project

**Course:** CPC152 Foundations and Programming for Data Analytics\
**University:** School of Computer Sciences, Universiti Sains Malaysia (USM)\
**Author:** Muhammad Qaid Mubasyir bin Yahya (Matric No: 22306886)\
**Tools Used:** Python, Pandas, Matplotlib, Jupyter Notebook

---

## Quick Overview

This project is an exploratory data analysis (EDA) of a global chocolate sales dataset (`Chocolate_Sales.csv`). Using Python, Pandas, and Matplotlib, I walked through over 1,000 sales transactions across six countries to see who our top salespeople are, which chocolates sell best, and where customer demand is highest.

The goal was simple: take raw sales data, clean it up, ask practical business questions, and turn the numbers into clear visual charts and takeaways that anyone on a sales or operations team could easily understand.

---

## Questions Explored in This Project

To get real insights from the raw transaction logs, I focused on answering these questions:

1. **Dataset overview:** How big is the dataset, what information is included, and are there any data issues?

2. **Sales in India:** Exactly which chocolate products were sold to customers in India?

3. **Top earners:** Who brought in the highest total sales revenue?

4. **Active markets:** Which countries and store regions are we actively selling in?

5. **Most active salespeople:** Who closed the highest number of individual sales deals?

6. **Best-selling products:** Which chocolates shipped the most boxes overall?

7. **Monthly trends:** How did sales revenue fluctuate month-by-month across different countries from January to August?

---

## About the Dataset

The file `Chocolate_Sales.csv` contains **1,094 individual sales records** across six international markets: Australia, Canada, India, New Zealand, the United Kingdom, and the United States.

| Column | Type | What It Means | 
 | ----- | ----- | ----- | 
| `Sales Person` | Text | Name of the sales representative who handled the order | 
| `Country` | Text | Destination country where the chocolate was delivered | 
| `Product` | Text | The specific chocolate item ordered | 
| `Date` | Date/Text | Date of purchase (formatted as `DD-MMM-YY`) | 
| `Amount` | Number (USD) | Total order value in US Dollars | 
| `Boxes Shipped` | Whole Number | Total number of chocolate boxes sent out | 

---

## Data Cleaning & Preparation

Before analyzing the data, I ran a few standard data cleaning checks in Python:

1. **Checked for duplicate rows:** Ran `df.duplicated().sum()` to make sure no transactions were recorded twice. Result: **0 duplicates**.

2. **Checked for missing values:** Ran `df.isnull().sum()` across all columns. Every single cell had data, with **0 missing entries**.

3. **Fixed the sales numbers:** The `Amount` column was initially stored as text because it included dollar signs (`$`) and commas (`,`). I stripped these symbols out and converted the column into regular floating-point numbers so math operations could run smoothly:

   ```
   df['Amount'] = df['Amount'].astype(str).str.replace(r'[$,]', '', regex=True).astype(float)
   
   ```

4. **Organized dates by month:** Converted transaction dates into proper datetime format, extracted the month names, and sorted them chronologically from January through August.

---

## Key Findings & Numbers

### 1. Where Does Most Chocolate Go?

Sales took place in six countries: **Australia, Canada, India, New Zealand, the UK, and the USA**.

The top three shipping destinations by total boxes were:

| Rank | Country | Total Boxes Shipped | 
 | ----- | ----- | ----- | 
| 1 | **Australia** | 32,647 | 
| 2 | **Canada** | 31,221 | 
| 3 | **United Kingdom** | 30,265 | 

Together, these three countries make up the bulk of all physical orders.

### 2. Product Variety in India

When filtering transactions for India, the data showed that **all 22 chocolate varieties** in the company catalog have been sold there, including:

* *85% Dark Bars, Peanut Butter Cubes, Smooth Silky Salty, Fruit & Nut Bars, Manuka Honey Choco, Spicy Special Slims, Eclairs, Almond Choco, 99% Dark & Pure, 50% Dark Bites, Organic Choco Syrup, Raspberry Choco, Orange Choco, Caramel Stuffed Bars, Baker's Choco Chips, After Nines, Drinking Coco, 70% Dark Bites, Milk Bars, Mint Chip Choco, Choco Coated Almonds, and White Choc.*

### 3. Top 10 Sales Representatives by Revenue

Looking at total revenue across all 25 reps, the top 10 salespeople brought in nearly $3 million combined:

| Rank | Salesperson | Total Revenue (USD) | 
 | ----- | ----- | ----- | 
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

### 4. Top 10 Sales Representatives by Closed Deals

Looking at who closed the most individual transactions gives a slightly different picture:

| Rank | Salesperson | Transactions Closed | 
 | ----- | ----- | ----- | 
| 1 | **Kelci Walkden** | 54 | 
| 2 | **Brien Boise** | 53 | 
| 3 | **Van Tuxwell** | 51 | 
| 4 | **Beverie Moffet** | 50 | 
| 5 | **Dennison Crosswaite** | 49 | 
| 6 | **Oby Sorrel** | 49 | 
| 7 | **Ches Bonnell** | 48 | 
| 8 | **Karlen McCaffrey** | 47 | 
| 9 | **Gigi Bohling** | 47 | 
| 10 | **Curtice Advani** | 46 | 

**Interesting Takeaway:** **Kelci Walkden** handled the most deals (54 transactions), but **Ches Bonnell** made the most money overall ($320,901 across 48 deals). This shows that Ches was likely closing larger, bulk-sized orders on average.

### 5. Top 10 Products by Total Boxes Shipped

By grouping all orders by product, we see which items move the fastest off warehouse shelves:

| Rank | Chocolate Product | Total Boxes Shipped | 
 | ----- | ----- | ----- | 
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

**50% Dark Bites** came out as the clear crowd favorite, leading the runner-up by nearly 1,000 boxes.

---

## Visualizations Built

Using Matplotlib, I created four key charts to help explain the numbers visually:

1. **Top 3 Countries by Boxes Shipped:** A clean bar chart showing how Australia, Canada, and the UK lead international demand.

2. **Monthly Sales by Country:** A grouped bar chart tracking sales month-by-month from January to August across all markets.

3. **Number of Transactions per Salesperson:** A bar chart displaying deal counts to highlight our most active team members.

4. **Top 10 Products with the Most Boxes Shipped:** A horizontal bar chart ranking the top 10 best-selling chocolates.

---

## Practical Business Takeaways

* **Prioritize Inventory for Top Markets:** Over 94,000 boxes went to Australia, Canada and the UK alone. Warehouses and distribution hubs serving these three regions should get top priority for restocks.

* **Keep Dark Chocolate & Popular Bites Stocked:** Bite-sized formats and flavored bars (like *50% Dark Bites*, *Smooth Silky Salty*, and *Eclairs*) drive the highest shipment numbers. Factory production lines should plan their schedules around these core items.

* **Share Sales Techniques Across the Team:** Comparing Ches Bonnell (highest revenue) and Kelci Walkden (most transactions) shows that closing lots of deals is great, but landing higher-value orders moves the needle even more. Pairing these reps up for peer coaching could help everyone raise their average deal size.

---

## Project Folder Structure

```
chocolate-sales-analysis/
│
├── data/
│   └── Chocolate_Sales.csv          # Raw sales dataset (1,094 rows)
│
├── notebooks/
│   └── chocolate_sales_eda.ipynb    # Main Jupyter notebook with cleaning, code & plots
│
├── images/
│   ├── top_countries_shipped.png     # Chart: Top 3 Shipping Countries
│   ├── monthly_sales_country.png     # Chart: Monthly Sales by Country
│   ├── transactions_salesperson.png  # Chart: Transactions per Salesperson
│   └── top_products_shipped.png      # Chart: Top 10 Products Shipped
│
├── requirements.txt                 # Required Python packages
├── .gitignore                       # Standard files to ignore in Git
└── README.md                        # Project documentation

```

---

## How to Run This Project Locally

To run this notebook on your own computer:

1. **Clone this repository:**

   ```
   git clone https://github.com/YOUR_USERNAME/chocolate-sales-analysis.git
   cd chocolate-sales-analysis
   
   ```

2. **Create and activate a virtual environment:**

   ```
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   
   ```

3. **Install the required libraries:**

   ```
   pip install -r requirements.txt
   
   ```

4. **Launch Jupyter Notebook:**

   ```
   jupyter notebook notebooks/chocolate_sales_eda.ipynb
   
   ```

---

## References

1. [Pandas Documentation](https://pandas.pydata.org/docs/).

2. M. A. Kabir, F. Ahmed, M. M. Islam, and M. R. Ahmed, "Python For Data Analytics: A Systematic Literature Review Of Tools, Techniques, And Applications," [ResearchGate](https://www.researchgate.net/publication/385805476_Python_For_Data_Analytics_A_Systematic_Literature_Review_Of_Tools_Techniques_And_Applications/citation/download), 2024.

3. J. Singh, J. Singh, G. Singh, and N. Kaur, "Exploratory Data Analysis for Interpreting Model Prediction using Python," *2022 International Conference on Smart Generation Computing, Communication and Networking (SMART GENCON)*, Bangalore, India, 2022, pp. 1-6, doi: 10.1109/SMARTGENCON56628.2022.10083533.
