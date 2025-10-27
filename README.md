# 📊 Amazon Sales Exploratory Data Analysis (EDA)

This project focuses on analyzing Amazon sales data to discover key business insights.  
Through data cleaning, visualization, and statistical exploration, the analysis reveals patterns in revenue, profit, and product performance that can guide data-driven decisions.

---

##  Objective
To perform comprehensive exploratory data analysis on the Amazon Sales dataset in order to:
- Understand overall sales performance  
- Identify top-performing categories and regions  
- Explore customer purchasing trends  
- Detect seasonal or monthly sales patterns  
- Highlight areas of high profit or loss  

---

##  Data Cleaning and Preparation
The following preprocessing steps were applied:
- Removed missing and duplicate records  
- Converted columns to correct data types (especially date and numeric columns)  
- Extracted month and year from date fields for trend analysis  
- Handled outliers using boxplots and summary statistics  
- Standardized categorical labels (e.g., region, category)

---

##  EDA and Visualizations
Various plots and summaries were generated using **Matplotlib** and **Seaborn**:
- **Distribution plots & histograms** – for sales, profit, and quantity  
- **Boxplots** – to detect outliers and compare category performance  
- **Bar charts** – showing top-selling products and categories  
- **Line charts** – for monthly and yearly sales trends  
- **Heatmaps** – for correlation analysis  
- **Pie charts / Count plots** – for regional and category proportions  

---

##  Key Insights
- **Electronics** and **Apparel** were the most profitable product categories.  
- Sales peaked during **festive months (November–December)**.  
- The **Western Region** showed the highest sales volume.  
- Some categories had high sales but low profit margins, indicating discount-heavy segments.  
- Profit distribution was skewed, suggesting a few high-value transactions drive most revenue.  

---

##  Tools & Libraries Used
- **Python 3.x**
- **Pandas** – data manipulation  
- **NumPy** – numerical operations  
- **Matplotlib** & **Seaborn** – data visualization  
- **Jupyter Notebook** – analysis environment  
