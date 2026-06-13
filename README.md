# Ecommerce Data Analytics Project

This project is a simple data analytics and predictive modeling workflow for an e-commerce dataset.

## Project Overview

The main script is `main.py`. It reads the dataset from `Dataset for Data Analytics.xlsx`, performs cleaning and preprocessing, runs exploratory data analysis, generates visualizations, and trains a basic linear regression model to predict order total price.

## Main Steps

1. Load dataset from `Dataset for Data Analytics.xlsx`.
2. Inspect the data with `head()`, `info()`, and `describe()`.
3. Check for missing values and fill missing `CouponCode` entries with `No Coupon`.
4. Convert the `Date` column to datetime.
5. Save a cleaned dataset to `Cleaned_Dataset.xlsx`.
6. Compute summary statistics:
   - Total revenue
   - Average order value
   - Top selling products
   - Payment method distribution
   - Order status distribution
   - Monthly sales trend
7. Create visualizations:
   - Bar chart for top selling products
   - Pie chart for payment method distribution
   - Countplot for order status distribution
   - Line chart for monthly revenue trend
8. Train a linear regression model to predict `TotalPrice` from `Quantity`, `UnitPrice`, and `ItemsInCart`.

## Dependencies

The script uses the following Python packages:

- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `openpyxl` (for reading/writing Excel files)

## How to Run

1. Make sure the dataset file `Dataset for Data Analytics.xlsx` is in the project root.
2. Install dependencies, for example:

```bash
pip install pandas matplotlib seaborn scikit-learn openpyxl
```

3. Run the script:

```bash
python main.py
```

## Output

- The script prints dataset metadata, summary statistics, and model performance metrics.
- It generates several plots using Matplotlib/Seaborn.
- It saves a cleaned dataset as `Cleaned_Dataset.xlsx`.

## Notes

- The predictive model is a simple linear regression and may not be optimal for a real e-commerce pricing model.
- The dataset must contain the columns used in the script: `Date`, `CouponCode`, `Product`, `Quantity`, `UnitPrice`, `ItemsInCart`, `TotalPrice`, `PaymentMethod`, and `OrderStatus`.
