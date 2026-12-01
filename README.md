# Instacart Shopping Analysis

Exploratory data analysis of shopping behavior for the TripleTen Data Science Sprint 3, using Python, pandas, Matplotlib and Jupyter.

[Open the notebook](instacart_analysis.ipynb)

## Findings

- After removing 15 exact duplicates, the sample contained 478,952 orders and over 4.5 million order-item records.
- Sunday had the highest order volume. The peak for distinct customers was 15:00.
- The median basket contained eight items. The median customer-level share of reordered items was 50%.

## Reproduce the analysis

Install pandas, Matplotlib and Jupyter. Place the five semicolon-delimited CSVs from the TripleTen edition of the Instacart dataset in a local `datasets/` folder: `instacart_orders.csv`, `products.csv`, `aisles.csv`, `departments.csv` and `order_products.csv`. Open the notebook and run all cells. The underlying data files are not included in this repository.
