# Banking-Credit-Risk-Loan-Analytics
An End-to-End Data Analytics Portfolio Project | Python • Pandas • Power BI • DAX
## 📌 Project Overview

This project analyzes historical Lending Club loan data to understand loan portfolio performance and identify borrower and loan characteristics associated with higher observed default rates.

Using Python for data cleaning and exploratory data analysis and Power BI for interactive visualization, the project explores credit grades, interest rates, borrower income, debt-to-income ratio (DTI), employment length, loan terms, loan purposes, geographic distribution, and loan trends over time.

The objective is to turn historical lending data into meaningful business insights that can support credit-risk monitoring and better lending decisions.

## 🎯Business Problem

Financial institutions need to understand where loan default risk is concentrated to monitor portfolio performance and assess lending exposure.

This project addresses the following business questions:

- What is the overall loan portfolio size and funded amount?
- What percentage of resolved loans have defaulted?
- Which credit grades have the highest observed default rates?
- How are interest rates and borrower income associated with defaults?
- Does a higher debt-to-income ratio indicate higher observed default risk?
- How do employment length and loan term relate to loan performance?
- Which loan purposes and states show higher default rates?
- How have loan issuance and default rates changed over time?

## 📂 Dataset Overview

- **Dataset:** LendingClub Accepted Loan Data
- **Source period:** 2007–2018 Q4
- **Final records:** 2,260,668
- **Final columns:** 16
- **Domain:** Banking and Financial Services

### Key Columns

| Column              | Description              |
| ------------------- | ------------------------ |
| `id`                | Unique loan identifier   |
| `loan_amnt`         | Loan amount requested    |
| `funded_amnt`       | Amount funded            |
| `term`              | Loan duration            |
| `int_rate`          | Loan interest rate       |
| `grade`             | LendingClub credit grade |
| `emp_length`        | Employment length        |
| `annual_inc`        | Annual income            |
| `issue_date`        | Loan issue date          |
| `loan_status_clean` | Standardized loan status |
| `default_flag`      | Default indicator        |
| `purpose`           | Loan purpose             |
| `addr_state`        | Borrower's state         |
| `dti`               | Debt-to-income ratio     |

## 🛠️ Tools & Technologies

| Tool             | Purpose                                  |
| ---------------- | ---------------------------------------- |
| Python           | Data cleaning and exploratory analysis   |
| Pandas           | Data manipulation and transformation     |
| NumPy            | Numerical operations                     |
| Matplotlib       | Data visualization                       |
| Jupyter Notebook | Analysis environment                     |
| Power BI         | Interactive dashboard development        |
| DAX              | KPI calculations and analytical measures |

## 🔍Project Workflow

1. **Data Loading:** Loaded the historical Lending Club dataset and selected relevant analytical columns.
2. **Data Cleaning:** Removed metadata/footer records, checked duplicates, handled missing values, and standardized loan statuses.
3. **Feature Engineering:** Created a default indicator and derived analytical categories for interest rate, income, DTI, and issue dates.
4. **Exploratory Data Analysis:** Analyzed portfolio performance and default rates across borrower and loan characteristics.
5. **Power BI Development:** Created an interactive three-page dashboard with KPIs, charts, geographic analysis, and slicers.
6. **Business Recommendations:** Converted the findings into practical recommendations for portfolio monitoring and risk investigation.

## Key KPIs

| KPI                   |         Result |
| --------------------- | -------------: |
| Total Loan Records    |      2,260,668 |
| Total Funded Amount   | $34.00 Billion |
| Average Loan Amount   |     $15,046.93 |
| Average Interest Rate |         13.09% |
| Resolved Loans        |      1,348,099 |
| Defaulted Loans       |        269,360 |
| Observed Default Rate |         19.98% |

**Default Rate Calculation:**

`Default Rate = (Defaulted Loans / Resolved Loans) × 100`

Only loans with resolved outcomes were included in default-rate calculations. Current, late, and grace-period loans were treated as unresolved rather than as fully paid loans.

## 📊Key Business Insights

### 1. Credit Grade Analysis

- Grade A recorded the lowest observed default rate at **6.04%**.
- Grade G recorded the highest observed default rate at **49.67%**.
- Default rates increased consistently from Grade A to Grade G.

### 2. Interest Rate Analysis

- Low interest category: 8.17% default rate.
- Moderate interest category: 18.61%.
- High interest category: 29.57%.
- Very High interest category: 38.51%.
- Extremely High interest category: 47.81%.

Higher interest-rate categories were associated with higher observed default rates.

### 3. Income Analysis

- Borrowers earning below $25K recorded a 24.46% observed default rate.
- Borrowers earning above $100K recorded a 15.74% observed default rate.

The lower-income group showed a higher observed default rate in this dataset.

### 4. Debt-to-Income (DTI) Analysis

- Very Low DTI: 14.92%.
- Low DTI: 17.87%.
- Moderate DTI: 23.06%.
- High DTI: 29.10%.
- Very High DTI: 30.55%.

Observed default rates increased as DTI categories increased.

### 5. Loan Term Analysis

| Loan Term | Observed Default Rate |
| --------- | --------------------: |
| 36 Months |                16.02% |
| 60 Months |                32.45% |

The 60-month loan segment recorded approximately twice the observed default rate of the 36-month segment.

### 6. Loan Purpose Analysis

- Small Business recorded the highest observed default rate at **29.86%**.
- Wedding loans recorded the lowest at **12.43%**.

### 7. Geographic Analysis

- California recorded the highest loan volume with 196,853 loans.
- Mississippi recorded the highest observed state default rate at 26.11% among states with at least 1,000 resolved loans.

### 8. Yearly Default Trend

- 2009 recorded the lowest observed annual default rate at 13.69%.
- 2016 recorded the highest listed annual default rate at 23.29%.
- 2015 recorded the largest resolved-loan volume.

Recent loan vintages have had less time to mature, so their observed default rates should not be treated as final performance.

## Power BI Dashboard

The interactive Power BI report contains three pages:

### Page 1 – Portfolio Overview

- Total loan records
- Total funded amount
- Resolved loans
- Defaulted loans
- Overall observed default rate
- Loan distribution by credit grade
- Loan status and purpose analysis

### Page 2 – Credit Risk Analysis

- Default rate by credit grade
- Default rate by interest category
- Default rate by employment length
- Default rate by income category
- Default rate by DTI category
- Loan purpose risk analysis

### Page 3 – Loan Trends & Geography

- Monthly loan issuance trends
- Yearly default rate
- State-wise loan distribution
- State-wise default rate
- Year slicer for interactive filtering

## 💡 Business Recommendations

1. **Monitor higher-risk credit grades:** Give additional attention to Grades E, F, and G through detailed repayment-capacity and affordability reviews.
2. **Strengthen affordability assessment:** Consider annual income, existing debt obligations, DTI, and loan amount together.
3. **Monitor long-term loans:** Investigate the higher observed default rate in 60-month loans and review the characteristics of this borrower segment.
4. **Review small-business lending:** Investigate the repayment performance and cash-flow characteristics of small-business loans.
5. **Improve borrower data quality:** Strengthen the collection and validation of employment information.
6. **Monitor geographic performance:** Review state-level loan volume and default rates together, without relying on geography alone for lending decisions.
7. **Track loan vintages:** Compare loan cohorts at similar maturity stages to avoid misleading conclusions about recent loans.
8. **Establish regular portfolio monitoring:** Use recurring dashboards to identify changes in default rates and emerging risk segments.

## Limitations

- The analysis uses historical LendingClub data from 2007–2018 Q4.
- Default rates are calculated only for loans with resolved outcomes.
- Recent loan vintages have less time to mature.
- Missing borrower information may affect some comparisons.
- Smaller categories should be interpreted cautiously.
- The findings show associations, not causal relationships.
- This is a descriptive analytics project; no machine-learning model or predictive credit-scoring system was developed.

## Conclusion

This project demonstrates practical data analytics skills through the analysis of more than 2.26 million historical loan records.

By combining Python-based data preparation and exploratory analysis with Power BI dashboards, the project identifies important patterns in credit grades, borrower affordability, DTI, loan terms, loan purposes, geography, and lending trends.

The findings provide a foundation for better portfolio monitoring, further risk investigation, and data-driven business recommendations.

## Future Improvements

- Add SQL-based analysis and database validation.
- Compare loan vintages at equivalent maturity periods.
- Include additional borrower and repayment variables.
- Perform deeper statistical analysis.
- Refresh the analysis with more recent lending data.

---

**Project Category:** Banking & Financial Services Analytics
**Project Type:** Descriptive Data Analytics
**Tools:** Python | Pandas | NumPy | Matplotlib | Power BI | DAX
**Author:** v.selva
