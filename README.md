# AutoSales Intelligence 🚗
### Automobile Sales Forecasting and Business Performance Analytics Using Machine Learning and Power BI

## 📌 Project Overview

AutoSales Intelligence is a data analytics and machine learning project focused on analysing historical automobile sales, understanding economic factors influencing the automobile market, and forecasting future sales.

The project combines Python-based exploratory data analysis and machine learning with interactive Power BI dashboards to support data-driven business insights and decision-making.

## 🎯 Project Objectives

- Analyse historical automobile sales trends.
- Explore the relationship between automobile sales and economic indicators.
- Identify sales patterns during recession periods.
- Develop machine learning models for automobile sales forecasting.
- Evaluate model performance using regression metrics.
- Build interactive Power BI dashboards for business analysis.

## 🛠️ Technologies Used

- **Programming:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Machine Learning:** Linear Regression, Random Forest Regression, Gradient Boosting Regression
- **Business Intelligence:** Microsoft Power BI, DAX
- **Development Environment:** Jupyter Notebook, VS Code
- **Version Control:** Git and GitHub

## 📂 Project Structure

```text
AutoSales-Intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── outputs/
│
├── src/
│
├── powerbi/
│   ├── AutoSales_Intelligence.pbix
│   └── screenshots/
│
├── requirements.txt
└── README.md
```

## 📊 Dataset Description

The project uses two datasets:

**1. Historical Automobile Sales Dataset**
- Monthly automobile sales records.
- Includes sales, vehicle price, GDP, consumer confidence, recession indicators and other economic variables.
- Historical period: 1980–2023.

**2. FRED Total Vehicle Sales Dataset**
- External US total vehicle sales data.
- Used to examine broader automobile market trends.
- Analysed separately from the historical dataset.

## ⚙️ Methodology

1. Data Collection and Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Time-Series Feature Engineering
5. Model Development
6. Model Evaluation
7. Sales Forecasting
8. Power BI Dashboard Development

### Machine Learning Models

The following regression algorithms were implemented and evaluated:

- Linear Regression
- Random Forest Regression
- Gradient Boosting Regression

Feature engineering included:
- Monthly sales lag features
- 3-month rolling average
- 6-month rolling average
- 12-month rolling average
- Month-based features

A time-ordered 80:20 train-test split was used to preserve chronological order.

## 📈 Model Evaluation

The tuned Random Forest model produced the following test results:

| Evaluation Metric | Result |
|---|---:|
| MAE | 1211.09 |
| RMSE | 1419.44 |
| R² Score | -0.04 |

**Note:** The negative R² score indicates that the model did not outperform a mean-based prediction benchmark on the test set. The results highlight the challenges of forecasting automobile sales using the available historical features.

## 🔮 Sales Forecasting

A preliminary three-month recursive forecast was generated using the tuned Random Forest model.

| Forecast Month | Predicted Sales |
|---|---:|
| January 2024 | 2840.80 |
| February 2024 | 2521.63 |
| March 2024 | 2554.17 |

These are model-generated predictions, not actual sales figures or current forecasts.

## 📊 Power BI Dashboard

The project includes three interactive dashboard pages.

### 1. Sales Overview
- Total Automobile Sales
- Average Monthly Sales
- Total Records
- Average Vehicle Price
- Monthly Automobile Sales Trend
- Sales by Vehicle Type
- Sales by City

### 2. Market & Economic Analysis
- Recession vs Non-Recession Sales
- GDP vs Automobile Sales
- Consumer Confidence vs Automobile Sales
- US Total Vehicle Sales Market Trend

### 3. Sales Forecast & Insights
- Actual vs Forecasted Automobile Sales
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Dashboard Screenshots

Add your three dashboard screenshots below:

**Sales Overview**

![Sales Overview](powerbi/screenshots/sales-overview.png)

**Market & Economic Analysis**

![Market & Economic Analysis](powerbi/screenshots/market-economic-analysis.png)

**Sales Forecast & Insights**

![Sales Forecast & Insights](powerbi/screenshots/sales-forcast-insights.png)

*Replace the image filenames above with your actual screenshot filenames if they differ.*

## 🔍 Key Insights

- Automobile sales exhibit variations over the historical period.
- Economic indicators provide additional context for understanding automobile market behaviour.
- Recession periods can be analysed against automobile sales patterns.
- Time-series feature engineering helps incorporate historical sales behaviour into forecasting models.
- Model evaluation demonstrates that achieving reliable sales forecasts remains challenging.

## ⚠️ Limitations

- The historical dataset contains one observation per month and does not provide complete vehicle-type or city-wise sales breakdowns.
- The FRED dataset is analysed separately as broader market context.
- The preliminary forecast covers only January–March 2024.
- The negative R² score indicates scope for further model improvement.

## 🚀 Future Scope

- Experiment with additional time-series forecasting algorithms.
- Improve model performance through further feature engineering.
- Incorporate additional economic and market indicators.
- Extend the forecasting horizon using updated data.
- Enhance Power BI dashboards with additional business KPIs.

## 👩‍💻 Author

**Purva Bendke**

BCA (Honours) 

