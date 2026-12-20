# 🛒 BlueMart Retail & E-Commerce Sales Analytics

## 📌 Project Overview

This project analyzes retail and e-commerce sales data from **BlueMart**, a multi-channel retailer with 50 stores across Dubai, Abu Dhabi and Sharjah, to uncover insights into overall business performance, product and category profitability, store and city performance, sales channel contribution, and monthly and seasonal sales patterns.

The dataset is available on Kaggle, with about **642,000 transactions (Jan 2021 – Oct 2025)** across 5 sales channels. Using Python, Pandas, NumPy and Matplotlib for data inspection and cleaning, and Power BI for data modeling, DAX measures and an interactive 2-page dashboard, the project turns raw transactional data into meaningful business insights that can support data-driven decision-making.


## 🎯 Project Objectives

- Clean and validate a multi-table retail dataset (sales, products, stores, inventory).
- Build a Power BI data model and calculate key business metrics: Gross Sales, Gross Profit, Gross Margin % and Units Sold.
- Understand how sales and profit change over time.
- Identify the most profitable categories, subcategories and products.
- Compare store and city performance.
- Understand how much each sales channel contributes.
- Present the findings in an interactive dashboard with filters.


## 🛠️ Tools and Technologies

- **Python**: Data analysis and programming
- **Pandas**: Data loading, inspection, quality checks, cleaning (duplicates, data types, column renaming) and exporting cleaned files
- **NumPy**: Numerical operations supporting the analysis
- **Matplotlib**: Imported for visualization during exploration
- **Power BI**: Data modeling, DAX measures (Gross Sales, Gross Profit, Gross Margin %, Total Units Sold, Net Revenue), date table, slicers and the interactive dashboard
- **Google Colab**: Notebook development and execution
- **Kaggle**: Source of the public dataset
- **GitHub**: Project documentation and version control

## 📂 Dataset Description and Kaggle Source

- **Source:** [Synthetic Retail Dataset (1.2M Transactions) on Kaggle](https://www.kaggle.com/datasets/amirkhanh/synthetic-retail-dataset-1-2m-transactions)
- **Time period in the data:** 1 January 2021 – 31 October 2025
- **Cities:** Dubai (28 stores), Abu Dhabi (14 stores), Sharjah (8 stores)
- **Sales channels:** Store, Website, MobileApp, Amazon.ae, Noon

The project uses four tables:

### 1. Sales Table (`sales_df`)

| Column | Description |
|---|---|
| date | Date of the transaction (Jan 2021 – Oct 2025) |
| store_id | Store where the sale happened  |
| sku_id | Product sold (links to the SKUs table) |
| customer_id | Customer identifier  |
| quantity | Number of units sold per transaction  |
| selling_price *(renamed from `unit_price`)* | Price per unit at which the item was sold |
| total_price *(renamed from `total_value`)* | Total value of the transaction (quantity × selling price) |
| channel | Sales channel: Store, Website, MobileApp, Amazon.ae or Noon |
| discount_pct | Discount applied: 0%, 10%, 15%, 20%, 25%, 30% or 35% |

### 2. Products Table (`skus_df`)

| Column | Description |
|---|---|
| sku_id | Unique product (SKU) identifier |
| sku_name | Product name (e.g. Electronics_Batteries_1035) |
| category | Product category: Electronics, Household, Personal Care, Grocery, Snacks, Dairy, Beverages |
| subcategory | Product subcategory (e.g. Batteries, Cables, Chargers) |
| mrp_price *(renamed from `unit_price`)* | Maximum retail price per unit |
| cost_price | Cost of the product per unit (used to calculate profit) |
| brand | Brand type: BlueMart, Budget, International, Local or Premium |

### 3. Stores Table (`stores_df`)

| Column | Description |
|---|---|
| store_id | Unique store identifier |
| store_name | Store name (e.g. BlueMart Store 09) |
| city | City where the store is located: Dubai, Abu Dhabi or Sharjah |
| store_type | Type of store: Mall, High Street or Community |
| opening_date | Date the store opened |

### 4. Inventory Table (`inv_df`)

| Column | Description |
|---|---|
| store_id | Store holding the stock |
| sku_id | Product in stock |
| stock_on_hand | Units currently available in the store |
| reorder_point | Stock level at which the product should be reordered |
| safety_stock | Extra buffer stock kept to avoid stockouts |
| last_restock_date | Date the product was last restocked |
| snapshot_date | Date of the inventory record (31 Oct 2025) |


## ❓ Business Questions

These are the questions that our analysis answers

| # | Business Question | Where it is answered |
|---|---|---|
| 1 | How are sales changing over time? 
| 2 | Which categories generate the highest sales and profit? 
| 3 | Which products are the most profitable? 
| 4 | Which stores and cities are performing best? 
| 5 | Which sales channel contributes the most revenue? 
| 6 | How do monthly net revenue and gross margin % move together over the full 2021–2025 period? 
| 7 | How do total units sold relate to total profit for each product, by category? 
| 8 | What are the top 8 SKUs by gross profit (with units sold and net revenue)? 



## 🧹 Data Cleaning and Preparation

All cleaning was done in Python (Pandas). Steps performed:

1. **Loaded** the four CSV files and inspected them (`head`, `shape`, `info`, `describe`).
2. **Data quality assessment**
   - Checked missing values and duplicates in all four tables.
   - Ran a **referential integrity check**: every `store_id` and `sku_id` in sales exists in the stores and SKU tables.
3. **Removed duplicates:** found **45 duplicate rows** in the sales table and dropped them (641,843 → 641,798 rows). The other three tables had no duplicates or missing values.
4. **Missing customer IDs:** about **159,777 sales rows (~25%)** have no `customer_id`. I kept these rows because they still hold valid sales data, so customer-level analysis was not done.
5. **Fixed data types:** converted date columns to datetime and text columns to string type.
6. **Consistency checks:** checked text columns for extra spaces and inconsistent casing. No fixes were needed.
7. **Renamed columns** for clarity:
   - SKU table: `unit_price` → `mrp_price`
   - Sales table: `unit_price` → `selling_price`, `total_value` → `total_price`
8. **Exported** four cleaned files to `data/cleaned/`.


---

## 🔍 Exploratory Data Analysis

- **In Python:** data understanding and quality checks (structure, data types, summary statistics, missing values, duplicates, referential integrity).
- **In Power BI:** the business analysis, using KPI cards, slicers and visuals:

| Analysis | Visual used |
|---|---|
| Overall performance | KPI cards: Gross Sales, Gross Profit, Gross Margin %, Total Units Sold |
| Sales over time | Monthly trend (area/line chart) |
| Category performance | Clustered column chart: Gross Sales vs Gross Profit |
| Product profitability | Top 10 subcategories by Gross Profit (column chart) |
| Store & city performance | Top 10 stores by Gross Sales, grouped by city (bar chart) |
| Revenue vs margin trend | Combo chart: Net Revenue (columns) + Gross Margin % (line) |
| Units vs profit by product | Scatter chart, coloured by category |
| Product performance | Table: top 8 SKUs by Gross Profit |

---

## 💡 Key Findings and Insights

**Overall performance**

**1. Sales over time: stable, with clear seasonality**
- Yearly sales are broadly flat (about $14.6M–$15.3M per year for 2021–2024; 2025 covers only Jan–Oct).
- Sales peak in **January–February** each year and are weakest in **September–November**. January 2024 was the highest month ($2.19M).

**2. Electronics drives the business**
- Electronics generates **$40.8M (about 56%) of sales and $11.8M (about 56%) of profit**.
- Personal Care has the **lowest margin (25.9%)** even though it is the 3rd largest category by sales. Snacks has the highest margin (30.1%).

**3. The most profitable products are all Electronics**
- The top 4 subcategories by profit are **Batteries ($3.96M), Cables ($3.39M), Chargers ($2.31M) and Mobile Accessories ($2.18M)**.
- The single most profitable SKU is **Electronics_Batteries_1035** ($768K profit).

**4. Dubai leads because it has more stores**
- Sales: Dubai $41.0M, Abu Dhabi $20.5M, Sharjah $11.7M.
- Per store, the three cities are almost identical (about $1.46M each), so Dubai's lead comes from having 28 of the 50 stores.
- By store type: Mall $32.3M, High Street $26.3M, Community $14.6M.

**5. Stores are the largest sales channel**

| Channel | Share of Sales | Margin |
|---|---|---|
| Store | 41.3% | 29.5% |
| Website | 27.7% | 28.4% |
| MobileApp | 17.9% | 28.3% |
| Amazon.ae | 8.8% | 28.3% |
| Noon | 4.3% | 28.1% |

Online channels (Website, MobileApp, Amazon.ae, Noon) together contribute about 59% of sales.


## ✅ Business Recommendations

These suggestions are based only on the findings above.

- **Protect and grow Electronics.** It produces more than half of sales and profit, so stock availability for batteries, cables, chargers and mobile accessories matters most.
- **Review Personal Care pricing and costs.** Its margin is the lowest of all categories, so there may be room to improve it.
- **Plan for seasonality.** Prepare stock and staffing for the January–February peak, and consider promotions to lift the weak September–November period.
- **Judge stores by sales per store, not city totals.** Store performance is very similar across cities, so differences in total sales mostly reflect store counts.
- **Strengthen the online channels.** Online channels contribute about 59% of sales, and their margins are only slightly below the Store channel.

---

## 📊 Dashboard Preview

The Power BI dashboard has two pages. **Page 1** is an overview with KPI cards and slicers for Store Type, Channel, Category and City. **Page 2** is a detailed view with the revenue vs margin trend, a units vs profit scatter chart and a product performance table.

**Page 1: Sales Performance & Store Overview**

![Dashboard Page 1](https://github.com/devTech-codes/Bluemart-Data-Analysis/blob/main/screenshots/Screenshot%20(2407).png)

**Page 2: Detailed Trends & Product Performance**

![Dashboard Page 2](https://github.com/devTech-codes/Bluemart-Data-Analysis/blob/main/screenshots/Screenshot%20(2408).png)

📁 Power BI file: [`powerBI/retail dashboard.pbix`](https://github.com/devTech-codes/Bluemart-Data-Analysis/blob/main/powerBI/retail%20dashboard.pbix)

---

## 📁 Project Folder Structure

```
Bluemart-Data-Analysis/
│
├── data/
│   ├── raw/
│   │   ├── sales_df.csv
│   │   ├── skus_df.csv
│   │   ├── stores_df.csv
│   │   └── inv_df.csv
│   └── cleaned/
│       ├── sales_df_cleaned.csv
│       ├── skus_df_cleaned.csv
│       ├── stores_df_cleaned.csv
│       └── inv_df_cleaned.csv
│
├── python/
│   ├── Retail_Analytics.ipynb      
│   └── retail_analytics.py       
│
├── powerBI/
│   └── retail dashboard.pbix       
│
├── screenshots/                    
│
└── README.md
```

---

## ▶️ How to Run the Project

### Python cleaning

1. **Clone the repository**
   ```bash
   git clone https://github.com/devTech-codes/Bluemart-Data-Analysis.git
   cd Bluemart-Data-Analysis
   ```
2. **Install the libraries**
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. **Open the notebook**
   ```bash
   jupyter notebook python/Retail_Analytics.ipynb
   ```
4. **Update the file paths.** The notebook was written in Google Colab and reads from Google Drive. Remove the `drive.mount(...)` line and change the paths, for example:
   ```python
   sales_df = pd.read_csv('../data/raw/sales_df.csv')
   ```
   Do the same for the other three files, and change the export paths at the end to `../data/cleaned/`.
5. Run all cells from top to bottom.

### Power BI dashboard

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `powerBI/retail dashboard.pbix`.
3. If Power BI shows a data source error, go to **Transform data → Data source settings** and point each table to its file in `data/cleaned/`.


## 🏁 Conclusion

In this project I cleaned a four-table retail dataset (removing 45 duplicate rows, validating relationships between tables and standardizing data types and column names). I then built a two-page Power BI dashboard with DAX measures, a date table and interactive filters to answer five core business questions and extend the analysis with margin trends, product-level profit and SKU performance views.

The main takeaways are that **Electronics drives the business** (about 56% of sales and profit), **sales peak in January–February and dip in September–November**, **Dubai leads only because it has more stores**, and **physical stores remain the largest channel (41%)** with online channels together contributing about 59%.

**Skills demonstrated:** data cleaning and validation, working with multiple related tables, data modeling, DAX measures, dashboard design, and turning data into business insights.


## 🙋 About Me

**[Your Name]**: Fresher Data Analyst  
📧 [ektaade407@gmail.com](mailto:ektaade407@gmail.com) | 💼 [LinkedIn](https://www.linkedin.com/in/ektaade27/) | 🐙 [GitHub](https://github.com/devTech-codes/)

⭐ If you found this project useful, feel free to star the repository!
