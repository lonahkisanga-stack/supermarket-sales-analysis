# Supermarket Sales Analysis (Excel)

An Excel analysis of 1,000 supermarket transactions across three cities in Myanmar (Yangon, Mandalay and Naypyitaw) between January and March 2019. The workbook cleans the raw data, calculates KPIs, tracks product-line sales against targets, and presents the results in an interactive dashboard with business insights and recommendations.

**Tool:** WPS Office Spreadsheets (Excel-compatible .xlsx)
**Techniques:** Data cleaning, calculated columns, pivot tables, pivot charts, slicers, XLOOKUP, KPI formulas and target tracking.

---

## Business Questions

1. Which product lines generate the highest sales?
2. Which city generates the highest sales?
3. Which customer type contributes more to sales?
4. Which payment method generates the highest sales?
5. During which months are sales highest?

---

## Workbook Structure

| Sheet | Purpose |
|---|---|
| Dashboard | Interactive summary with KPI cards, charts and slicers |
| Visualisations | Pivot tables and charts by product line, city, customer type, payment method and month |
| Insights & Recommendations | Answers to the five business questions with recommendations |
| KPI Calculations | Metric and value table covering sales, transactions, ratings and payment mix |
| Targets | Sales target vs actual by product line, using XLOOKUP |
| Cleaned Data | Analysis-ready dataset with added helper columns |
| RawData | Original, untouched dataset |

---

## Data Preparation

The Cleaned Data sheet holds the fields used in the analysis: city, customer type, gender, product line, unit price, quantity, tax (5%), sales, date, time, payment method, cogs, gross margin percentage, gross income and rating.

Columns added during preparation:

- **Month Name** (e.g. January), derived from the date.
- **Day of Week** (e.g. Tuesday), derived from the date.
- **Hour**, derived from the transaction time, used to find the peak sales hour.
- **Calculated Totals** and **Check**: sales recalculated from unit price, quantity and tax, then compared with the recorded Sales value. Every row shows "Match", confirming the figures are consistent.

---

## Dashboard Highlights

| KPI | Value |
|---|---|
| Total Sales | 322,966.75 |
| Transactions | 1,000 |
| Average Sale | 322.97 |
| Gross Income | 15,379.37 |
| Average Customer Rating | 6.97 |
| Highest Rated Product Line | Food and beverages (7.11) |
| Lowest Rated Product Line | Home and lifestyle (6.84) |
| Peak Sales Hour | 19:00 |

Slicers for product line, city, customer type, payment method and month let the dashboard be filtered interactively.

---

## Key Findings

### Sales by product line

| Product line | Sales |
|---|---|
| Food and beverages | 56,144.84 |
| Sports and travel | 55,122.83 |
| Electronic accessories | 54,337.53 |
| Fashion accessories | 54,305.90 |
| Home and lifestyle | 53,861.91 |
| Health and beauty | 49,193.74 |

### Sales by city

| City | Sales | Transactions |
|---|---|---|
| Naypyitaw | 110,568.71 | 328 |
| Yangon | 106,200.37 | 340 |
| Mandalay | 106,197.67 | 332 |

### Sales by customer type

| Customer type | Sales | Transactions | Average sale |
|---|---|---|---|
| Member | 189,694.76 | 565 | 335.74 |
| Normal | 133,271.99 | 435 | 306.37 |

Members contribute about 58.7% of total sales.

### Sales by payment method

| Payment method | Sales | Transactions |
|---|---|---|
| Cash | 112,206.57 | 344 |
| E-wallet | 109,993.11 | 345 |
| Credit card | 100,767.07 | 311 |

### Sales by month

| Month | Sales |
|---|---|
| January | 116,291.87 |
| March | 109,455.51 |
| February | 97,219.37 |

---

## Target Tracking

For this analysis, an illustrative sales target of 55,000 was assigned to each product line. Actual sales were matched against these targets using XLOOKUP.

| Product line | Actual sales | Variance | Achievement |
|---|---|---|---|
| Food and beverages | 56,144.84 | +1,144.84 | 102% |
| Sports and travel | 55,122.83 | +122.83 | 100% |
| Electronic accessories | 54,337.53 | -662.47 | 99% |
| Fashion accessories | 54,305.90 | -694.11 | 99% |
| Home and lifestyle | 53,861.91 | -1,138.09 | 98% |
| Health and beauty | 49,193.74 | -5,806.26 | 89% |

Two of the six product lines met or exceeded their target. Health and beauty recorded the largest shortfall.

---

## Insights and Recommendations

1. **Product lines:** Food and beverages leads in sales, while Health and beauty records the lowest sales. Maintain stock availability for strong-performing product lines and review the pricing, product variety, promotions and customer feedback for Health and beauty to identify possible areas for improvement.

2. **City:** Naypyitaw has the highest sales despite having the fewest transactions. Maintain its performance and look for growth opportunities in Yangon and Mandalay.

3. **Customer type:** Members spend more in total and per transaction. Strengthen the membership programme and use loyalty benefits to encourage normal customers to become members.

4. **Payment method:** Cash and e-wallet are the strongest payment methods by sales. Keep all three methods available, maintain reliable cash and e-wallet services, and explore ways to encourage credit card use.

5. **Months:** January was the strongest month and February the weakest. Review the factors behind January's performance and use the findings to identify opportunities to improve sales in slower months, especially February.

**Overall:** Strengthen performance across product lines, maintain customer loyalty, improve sales in lower-performing areas, and use monthly sales patterns to guide stock management and promotions.

---

## Dataset

Source: [Supermarket Sales Dataset on Kaggle](https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales)
Licence: Apache 2.0

---

## How to Use

1. Download `SuperMarket Sales Analysis.xlsx`.
2. Open it in Excel or WPS Office.
3. Start on the **Dashboard** sheet and use the slicers to filter by product line, city, customer type, payment method or month.
4. Use the other sheets to see the calculations behind each chart and KPI.

---

## Skills Demonstrated

- Cleaning and validating transactional data.
- Creating calculated and date-derived columns.
- Building pivot tables, pivot charts and slicers.
- Writing KPI formulas and tracking performance against targets with XLOOKUP.
- Turning data into business insights and recommendations.
- Designing a dashboard for non-technical readers.

---

## Repository Structure

```
supermarket-sales-analysis/
│
├── README.md
├── SuperMarket Sales Analysis.xlsx
├── data/
│   └── Supermarket Analysis CSV
└── images/
    └── Project screenshots
```

---

## Screenshots

### Dashboard

![Dashboard 1](images/01%20Dashboard%201.png)

![Dashboard 2](images/02%20Dashboard%202.png)

### Visualisations

![Visualisations 1](images/03%20Visualisations%201.png)

![Visualisations 2](images/04%20Visualisations%202.png)

![Visualisations 3](images/05%20Visualisations%203.png)

![Visualisations 4](images/06%20Visualisations%204.png)

### Insights & Recommendations

![Insights and Recommendations 1](images/07%20Insights%20%26%20Recommendations%201.png)

![Insights and Recommendations 2](images/08%20Insights%20%26%20Recommendations%202.png)

![Insights and Recommendations 3](images/09%20Insights%20%26%20Recommendations%203.png)

### KPI Calculations

![KPI Calculations 1](images/10%20KPI%20Calculations%201.png)

![KPI Calculations 2](images/11%20KPI%20Calculations%202.png)

### Targets

![Targets](images/12%20Targets.png)

---

## About the Analyst

I hold a Bachelor of Business Management in Finance and Banking (Second Class Upper Division) from Moi University.

My professional experience includes:

- **Finance Assistant**, Dectors Triple G Security Ltd (December 2024 to present).
- **Direct Sales Representative**, SBM Bank Kenya (August 2023 to October 2024).
- **Customer Service Representative**, Bridging Gaps Microfinance (June 2020 to July 2023).

My background in finance and banking has shaped my interest in using data to understand business performance, assess financial risk, and support better decisions. I am developing my skills in Excel, Power BI, Python and SQL as I work towards becoming a business analyst.

Connect with me: [LinkedIn](https://www.linkedin.com/in/lonah-kishia/)

Other portfolio project: [Loan and Credit Risk Analysis (Power BI)](https://github.com/lonahkisanga-stack/credit-risk-analysis)
