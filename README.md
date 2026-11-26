# Marketing insights for an e-commerce company

Analysis of one year (1 Jan 2019 to 31 Dec 2019) of online sales for an e-commerce store. The project covers data preparation, exploratory analysis, customer segmentation with RFM and K-Means, and two classification models: one predicts customer lifetime value (Low / Medium / High) and the other predicts how soon a customer will buy again.

Every technical result in the notebook ends with a recommendation the marketing team can act on.

Adapted from the AnalytixLabs e-commerce case study.

## Objectives

1. Find out what happened in 2019: revenue, orders, customer acquisition, retention, discounts and marketing spend.
2. Group customers into segments, first with rule-based RFM scoring and then with K-Means, and compare the two.
3. Predict which customers will be high value and when repeat customers are likely to return.

## Data

| File | Rows | One row per | Key columns |
|---|---|---|---|
| `Online_Sales.csv` | 52,924 | item in a transaction | CustomerID, Transaction_ID, Transaction_Date, Product_SKU, Product_Description, Product_Category, Quantity, Avg_Price, Delivery_Charges, Coupon_Status |
| `CustomersData.xlsx` | 1,468 | customer | CustomerID, Gender, Location, Tenure_Months |
| `Discount_Coupon.csv` | 204 | month and category | Month, Product_Category, Coupon_Code, Discount_pct |
| `Marketing_Spend.csv` | 365 | day | Date, Offline_Spend, Online_Spend |
| `Tax_amount.xlsx` | 20 | product category | Product_Category, GST |

The sales file has 25,061 unique transactions from 1,468 customers across 20 product categories. It has no missing values and no duplicate rows.

Note that the customer and tax files arrived as `.xlsx`, not `.csv` as the brief says, so they are loaded with `pd.read_excel`.

### How the tables join

| From | To | Key |
|---|---|---|
| Sales | Customers | `CustomerID` |
| Sales | Tax | `Product_Category` |
| Sales | Discount_Coupon | `Month` (from Transaction_Date) + `Product_Category` |
| Sales | Marketing_Spend | `Transaction_Date` to `Date` (daily), or both rolled up to month |

The discount join must use month and category together. Joining on category alone matches each sales row to 12 coupon rows and multiplies revenue by 12 without raising any error.

## Key definitions

- Invoice Value = (Quantity x Avg_Price) x (1 - Discount_pct) x (1 + GST) + Delivery_Charges
- Average Order Value (AOV) = Revenue / number of transactions
- Purchase Frequency = total transactions / total customers
- New customer: a customer in the month of their first purchase. They count as existing in every later month.
- Retention (month on month): share of customers active in one month who are active again the next month
- Repeat rate: percentage of customers with more than one purchase
- RFM: Recency (days since last purchase), Frequency (number of transactions), Monetary (total spend)
- Lifetime value (LTV): approximated here by each customer's total revenue for 2019

## Assumptions and data decisions

These were checked against the data before writing any formulas.

1. Coupon_Status has three values: `Used` (17,904 rows), `Clicked` (26,926) and `Not Used` (8,094). The discount is applied only when the status is `Used`. A click is treated as interest, not a redeemed coupon.
2. `Discount_pct` is stored as a whole number (10, 20, 30), so it is divided by 100 before use.
3. `GST` is already stored as a decimal (0.05, 0.10, 0.12, 0.18) and is used as is.
4. The `Product_Category` header in `Discount_Coupon.csv` has a trailing space (`"Product_Category "`). Column names are stripped before merging.
5. Four sales categories have no coupon at all: Backpacks, Fun, Google and More Bags. After the left join their discount is filled with 0.
6. `Delivery_Charges` is the same on every row of a transaction (checked: no transaction has more than one value). It is a per-transaction charge copied onto each item row, so it is counted once per transaction. Adding it on every row would overcharge orders with many items (the largest order has 35 rows).
7. The reference date for Recency is 1 Jan 2020.

## Project structure

```
.
├── data/
│   ├── Online_Sales.csv
│   ├── CustomersData.xlsx
│   ├── Discount_Coupon.csv
│   ├── Marketing_Spend.csv
│   └── Tax_amount.xlsx
├── Marketing_Insights.ipynb
├── requirements.txt
└── README.md
```

## Notebook outline

1. Title, objective and assumptions
2. Imports and data loading
3. Data cleaning, merging and Invoice Value
4. Exploratory data analysis
5. Customer table, RFM and K-Means
6. LTV classification
7. Next purchase day classification
8. Final summary: key insights, recommendations, limitations

Each code cell has a markdown cell before it saying what it does and why, and one after the output saying what the result means.

## Tasks

### Task 1: Data preparation and Invoice Value

- Load all five files and check shape, dtypes, `head()`, `isna().sum()` and duplicates.
- Convert `Transaction_Date` (stored as an integer like `20190101`) and `Date` to datetime. Add Month, Week and Day of week columns.
- Merge the tables on the keys above.
- Apply the discount only for `Used` coupons, convert units for discount, and calculate `Invoice_Value` for every row with delivery counted once per transaction.

### Task 2: Exploratory data analysis

Every chart has a title, labelled axes and one sentence on what it means for the business.

- Customers and retention: new customers per month, a month-on-month retention table and heatmap, and revenue from new vs existing customers.
- Revenue and KPIs: revenue, orders, AOV, quantity and customers by month, week, day of week and category. Trends by category, location and month.
- Discounts: orders and revenue with and without a coupon, and by discount percentage.
- Marketing and costs by month: revenue, offline spend, online spend, total spend, spend as a percentage of revenue, and tax and delivery as a percentage of revenue. Scatter plots and correlation for online and offline spend separately. Correlation here does not show that spend causes revenue.
- Products: top products by number of transactions vs top products by quantity, and why the two rankings differ.

Output: a "Key insights" section with 5 to 8 findings, each with a recommended action.

### Task 3: Customer segmentation

1. Build one row per customer with Recency, Frequency and Monetary, plus optional features (AOV, tenure, total quantity, number of categories).
2. RFM segmentation: score R, F and M from 1 to 4 with `pd.qcut` (lower recency scores higher), combine into one score, and map to Premium, Gold, Silver and Standard with written rules. Profile each group by size, average revenue and share of total revenue, and give each a strategy.
3. K-Means: log-transform the skewed R, F and M, scale with `StandardScaler`, pick k with the elbow method and silhouette score, then profile and name each cluster.
4. Compare: cross-tab RFM groups against K-Means clusters, note where they agree and disagree, and recommend one approach to the marketing team.

### Task 4: Predicting customer lifetime value

- Target: total revenue per customer split into Low, Medium and High by tertiles. Class balance is checked.
- Leakage: features come from Jan to Aug and the target from Sep to Dec, so no feature is computed from the revenue that defines the label.
- Features: frequency, recency, AOV, number of categories, coupon usage rate, tenure, gender and location (one-hot encoded).
- Stratified train/test split with a fixed `random_state`.
- Models: Logistic Regression and Random Forest.
- Evaluation: accuracy, confusion matrix, and precision, recall and F1 per class. Feature importance and coefficients explain which behaviours point to high-value customers.

### Task 5: Predicting next purchase day

- Repeat customers only (at least two distinct purchase dates). A one-time buyer has no gap between purchases, so there is nothing to average.
- Target: average days between consecutive purchases, binned into 0-30, 30-60, 60-90 and 90+ days.
- Features avoid the purchase gaps that define the target: RFM-style features, AOV, category variety, coupon usage, tenure, location and gender.
- At least two classifiers, with `class_weight='balanced'` if the classes are uneven.
- Evaluation: confusion matrix and per-class precision, recall and F1, then what the result means for when to send reminders to each group.

## How to run

```bash
git clone <your-repo-url>
cd <repo-folder>
pip install -r requirements.txt
jupyter notebook Marketing_Insights.ipynb
```

Put the five data files in `data/` and run all cells from top to bottom.

`requirements.txt`:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
openpyxl
jupyter
```

`openpyxl` is needed to read the two `.xlsx` files.

## Common mistakes this project avoids

- Merging on the wrong key and double counting revenue
- Adding delivery charges on every item row instead of once per transaction
- Applying discounts when the coupon was only clicked or not used
- Running K-Means on unscaled features, or choosing k without evidence
- Using features that reveal the target
- Reporting accuracy alone without looking at class balance and per-class scores
- Showing charts with no business interpretation

## Deliverables

- `Marketing_Insights.ipynb`, which runs top to bottom without errors
- A final summary section (1 to 2 pages) with insights, segment strategies, model results and recommendations
- Optional: a 5-minute presentation of the main findings

## Tools

Python, Jupyter Notebook, pandas, numpy, matplotlib, seaborn, scikit-learn
