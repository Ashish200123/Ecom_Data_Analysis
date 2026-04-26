ECOM_DATA_ANALYSIS_PROJECT/
│
├── data/                  # Raw and cleaned datasets
│   ├── Ecommerce_dataset_raw.csv
│   └── Ecommerce_dataset_cleaned.csv
│
├── notebooks/             # Jupyter notebooks for workflow
│   ├── 01_data_cleaning.ipynb
│   ├── 02_data_analysis.ipynb
│   └── 03_visualization.ipynb
│
├── visuals/               # Saved charts and plots
│   ├── revenue_by_city.png
│   ├── monthly_revenue_trend.png
│   ├── discount_impact.png
│   ├── revenue_by_Product_Catg_and_City.png
│   ├── age_group.png
│   ├── payment_method.png
│   └── revenue_distribution.png
│
└── docs/                  # Documentation (README.md lives here)


---------------------------------- Workflow -------------------------

----Data Cleaning

> Handle duplicates, nulls, and inconsistent formats

> Normalize categorical values (e.g., product categories, location names)

> Convert dates into usable features (Year, Month, Weekday)

-----Descriptive Analysis

> Revenue by city and product category

> Average spend by age group

-----Diagnostic Analysis

> Discount impact on spending

> Payment method preferences

> Monthly revenue trends with rolling forecasts

-----Prescriptive Analysis

> Best discount strategies by product category

> Exploratory Analysis

> Correlation heatmaps

> Customer segmentation by age group and spend

----Visualizations
>Revenue by City (Bar Chart)

>Monthly Revenue Trends (Line Plot)

>Discount Impact (Boxplot)

>Revenue by Product Category and City (Heatmap)

>Age Group Contribution (Bar Plot)

>Payment Method Preference (Count Plot)

>Revenue Distribution (Histogram)

-----Tech Stack
> Python: Pandas, NumPy, Matplotlib, Seaborn

> Jupyter Notebook for analysis workflow

CSV datasets for raw and cleaned data