# E-commerce Sales & Profit Analysis

Where does a retail business make and lose money? Analysis of the Superstore sales dataset with Python (Pandas, Plotly).

## Business question
Which categories, sub-categories and customer segments drive sales and profit, and where are margins weak?

## Data
Superstore sample dataset: **9,994 orders x 21 columns** (order and ship dates, ship mode, customer segment, region, category, sub-category, sales, quantity, discount, profit).

## Method
1. Loaded and cleaned the data, converted dates and added date-based columns.
2. Aggregated sales and profit by month, category, sub-category, customer segment and region.
3. Visualised with line, bar and donut charts and a sales-to-profit ratio per segment.

## Key findings
- Total sales **$2.30M**, total profit **$286K**, overall margin **12.5%**.
- **Furniture** has only a **2.5%** margin (sales $742K, profit $18K) versus about **17%** for Technology and Office Supplies.
- Loss-making sub-categories: **Tables** (about -$17.7K), **Bookcases** (about -$3.5K) and **Supplies** (about -$1.2K).
- Segment margins: Home Office 14.0%, Corporate 13.0%, Consumer 11.5%.
- Region margins: West 14.9% (highest), East 13.5%, South 11.9%, **Central 7.9%** (lowest).
- Sales peak in September, November and December and are lowest in January-February.

## Recommendations
- Review discounting and pricing on Tables and Bookcases, the main source of Furniture losses.
- Investigate why the Central region earns about half the margin of the West.
- Plan inventory and marketing around the September and November-December peaks.

## Charts
![Monthly sales](images/monthly_sales.png)

## Repository structure
```
├── data/        # superstore_sales.csv
├── notebooks/   # ecommerce_sales_analysis.ipynb
├── images/      # chart screenshots
├── requirements.txt
└── README.md
```

## How to run
```
pip install -r requirements.txt
jupyter notebook notebooks/ecommerce_sales_analysis.ipynb
```

## Tools
Python, Pandas, Plotly
