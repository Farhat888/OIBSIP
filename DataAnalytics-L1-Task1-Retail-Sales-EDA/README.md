# Retail Sales Data — Exploratory Data Analysis

## 1. Project Overview

This project explores an Indian e-commerce retail dataset to understand sales performance, customer demographics, product trends, and order distribution.

The workflow includes inspecting and cleaning the raw datasets, performing exploratory data analysis (EDA), visualising key patterns, and translating the findings into practical business recommendations.

## 2. Dataset Information

**Dataset:** [Indian E-Commerce Sales Analytics Dataset](https://www.kaggle.com/datasets/jatinkhandelwal112/indian-e-commerce-sales-analytics-dataset)  
**Source:** Kaggle  
**Creator:** Jatin Khandelwal  
**License:** CC0 1.0 Universal (Public Domain Dedication)  
**Date coverage:** June 2024 – June 2026

The dataset contains three CSV files:

| Dataset | Records | Description |
|---|---:|---|
| Customers | 40,000 | Customer demographics and purchase-related information |
| Products | 2,000 | Product details, pricing, discounts, ratings, and stock information |
| Sales | 250,000 | Transaction details, order values, payment methods, and order status |

The three datasets were analysed together to explore relationships between customers, products, and sales transactions.

## 3. Objectives

- Assess dataset structure, completeness, and data quality.
- Validate identifiers and relationships across the datasets.
- Analyse monthly and quarterly sales patterns.
- Explore customer demographics and purchasing behaviour.
- Identify popular products and compare sales value across categories.
- Examine numerical relationships and order-status distribution.
- Develop recommendations supported by the analysis.

## 4. Tools & Technologies

- **Python** — analysis and data processing
- **Pandas** — data inspection, cleaning, transformation, and aggregation
- **NumPy** — numerical operations
- **Matplotlib** — data visualisation
- **Seaborn** — statistical visualisation
- **Jupyter Notebook** — analysis environment

## 5. Project Workflow

1. Load the raw CSV files and inspect dataset dimensions, columns, and data types.
2. Check missing values, duplicate records, unique identifiers, and key relationships.
3. Validate dates, numerical fields, age values, prices, quantities, ratings, and sales amounts.
4. Investigate unusual values, including negative total amounts.
5. Save the cleaned datasets in the processed-data directory.
6. Perform descriptive statistical analysis.
7. Explore sales trends, customer demographics, product performance, and order statuses.
8. Examine correlations between numerical variables.
9. Summarise findings and develop business recommendations.

## 6. Key Findings

### Sales trends
- March 2026 recorded the highest monthly sales value at approximately **₹24.80 crore**.
- February 2025 recorded the lowest monthly sales value at approximately **₹21.52 crore**.
- Among complete quarters, the quarter ending December 2025 had the highest sales value at approximately **₹72.37 crore**.
- Quarterly sales values were relatively stable, with moderate fluctuations. June 2024 represents only one month of data and is therefore not directly comparable with complete quarters.

### Customer demographics
- The **26–35** age group was the largest customer segment, with 14,059 customers.
- The **65+** age group was the smallest, with 776 customers.
- The customer base was almost evenly split by gender: 20,003 male and 19,997 female customers.

### Product performance
- **Noise Watch V7 (PROD000004)** was the top product by quantity sold, with 333 units.
- **Electronics** had the highest sales value at approximately **₹430.64 crore**, substantially higher than the other product categories.

### Order status
- Approximately **80.06%** of sales records had a Delivered status.
- Cancelled and Returned orders each represented approximately **5%** of records.

### Correlation analysis
- Unit Price and Order Value had a strong positive correlation (approximately **0.884**).
- Order Value and Total Amount had a near-perfect positive correlation (approximately **0.999**). This relationship is expected to be strongly influenced by the dataset's Total Amount calculation.
- Rating had almost no linear correlation with Total Amount (approximately **0.002**).

## 7. Business Recommendations

- **Customer targeting:** Consider testing campaigns for the larger 18–35 customer segment while continuing to monitor the needs of other age groups.
- **Category planning:** Review Electronics category performance when planning promotions, assortment, and inventory allocation.
- **Product monitoring:** Track the availability and sales performance of popular products such as Noise Watch V7.
- **Order experience:** Investigate cancellation and return patterns further to understand potential areas for operational improvement.
- **Sales monitoring:** Continue tracking monthly and quarterly sales values to identify changes in performance over time.

These recommendations are based on the patterns observed in this dataset; further investigation would be needed before drawing conclusions about causes.

## 8. Project Structure

```text
DataAnalytics-L1-Task1-Retail-Sales-EDA/
├── data/
│   ├── raw/
│   │   ├── customers.csv
│   │   ├── products.csv
│   │   └── sales.csv
│   └── processed/
│       ├── customers_cleaned.csv
│       ├── products_cleaned.csv
│       └── sales_cleaned.csv
├── notebooks/
│   └── retail_sales_eda.ipynb
└── README.md
```

## 9. How to Run the Project

1. Clone or download this repository.
2. Open a terminal and move into the project directory:

   ```bash
   cd DataAnalytics-L1-Task1-Retail-Sales-EDA
   ```

3. Install the required libraries if they are not already available:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Move into the `notebooks/` directory and launch Jupyter:

   ```bash
   cd notebooks
   jupyter notebook retail_sales_eda.ipynb
   ```

5. Run the notebook cells in order. Launching Jupyter from the `notebooks/` directory ensures that the notebook's relative data paths resolve to `data/raw/` and `data/processed/` in the project directory.

You can also open the [analysis notebook](notebooks/retail_sales_eda.ipynb) directly on GitHub to review the work without running it.

## 10. Conclusion

This analysis examined retail sales data across customers, products, and transactions. It highlighted patterns in sales performance, customer demographics, product demand, and order statuses. The findings provide a starting point for further investigation and data-informed retail decisions.

## 11. Dataset Attribution

The dataset used in this project was created by **Jatin Khandelwal** and obtained from Kaggle: [Indian E-Commerce Sales Analytics Dataset](https://www.kaggle.com/datasets/jatinkhandelwal112/indian-e-commerce-sales-analytics-dataset).

The dataset is distributed under the **CC0 1.0 Universal (Public Domain Dedication)** license. This attribution identifies the source dataset; the analysis and project implementation are the work presented in this repository.
