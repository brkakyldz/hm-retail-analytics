# H&M Customer Segmentation & Sales Pattern Analysis

An end-to-end exploratory data science project built on the [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) dataset from Kaggle. The project combines exploratory data analysis, unsupervised customer segmentation (RFM + K-Means), and time series analysis to turn raw transaction logs into actionable business insights.

## Project Overview

H&M's dataset contains ~31 million transactions from over 1.3 million customers across a two-year window (Sept 2018 – Sept 2020), along with a catalog of ~105,000 products. This project explores that data to answer three core questions:

1. **What does the data look like?** — Catalog structure, customer demographics, and purchasing trends ([`01_EDA.ipynb`](./notebooks/01_EDA.ipynb))
2. **Who are H&M's customers, and how should they be treated differently?** — Customer segmentation using RFM analysis and K-Means clustering ([`02_RFM_model.ipynb`](./notebooks/02_RFM_model.ipynb))
3. **When do customers buy, and is it predictable?** — Seasonality and trend analysis of transaction volume ([`03_Time_Series_Analysis.ipynb`](./notebooks/03_Time_Series_Analysis.ipynb))


## Notebooks

### 1. Exploratory Data Analysis (`01_EDA.ipynb`)
Explores the three core tables — `articles.csv`, `customers.csv`, and `transactions_train.csv` — individually and in combination. Covers catalog composition, customer demographics, sales channel trends (in-store vs. online), best-selling categories, weekly seasonality, and spending patterns by age group and top customers.

### 2. RFM Customer Segmentation (`02_RFM_model.ipynb`)
Builds an RFM (Recency, Frequency, Monetary) profile for every customer, scales the features, and applies K-Means clustering (with the Elbow Method to select k) to split the customer base into four actionable segments:

| Segment | Description |
|---|---|
| **Champions** | Most engaged, highest-value, recently active customers |
| **Loyal Customers** | Regular shoppers with strong purchase history |
| **At Risk** | Previously active customers who have gone quiet — strong win-back candidates |
| **Lost** | Long-inactive, low-value customers |

Includes PCA visualization of the clusters and a comparison of channel preference (in-store vs. online) across segments.

### 3. Time Series Analysis (`03_Time_Series_Analysis.ipynb`)
Goes deeper into the temporal patterns first observed in the EDA notebook: month/quarter plots across years, seasonal decomposition (trend / seasonality / residual), category-level seasonality for top-selling product groups, and weekly purchase patterns.

## Key Insights

- Transaction volume follows a clear, repeating seasonal cycle (with a visible disruption around the COVID-19 period in 2020), separate from genuine long-term trend.
- Online vs. in-store transaction share shifts meaningfully over the two-year window.
- Four customer segments emerge naturally from RFM data — Champions and At Risk customers represent the highest-leverage targets for retention and win-back campaigns, respectively.
- Spending patterns vary by age group and differ between the highest-spending customers and the general population.
- Not all top-selling product categories peak in the same season, which has direct implications for category-specific campaign timing.

## Tech Stack

- **Data manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine learning:** `scikit-learn` (`StandardScaler`, `KMeans`, `PCA`)
- **Time series:** `statsmodels` (`seasonal_decompose`, `month_plot`, `quarter_plot`)

## Acknowledgements

Dataset provided by H&M Group via the [Kaggle competition](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations).
