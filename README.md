# Loan Default Risk Analysis (Power BI)

A three-page interactive Power BI dashboard on 48,917 loans. It shows which borrowers and loans default most, and what a lender could change in underwriting and pricing.

**Overall default rate: 11.64% (5,692 defaults)**

## Business problem

Every loan that is not repaid costs the lender money. If approval rules are too loose, losses go up. If they are too strict, the lender turns away good customers.

**Question:** which borrowers and loans are most likely to default, and how should approval limits and interest rates change?

**Who uses the answer:** the credit risk and underwriting teams.

## Dashboard

### Page 1: Credit Risk Overview
![Credit risk overview](images/page1_credit_risk_overview.png)

### Page 2: Borrower Risk Profiling
![Borrower risk profiling](images/page2_borrower_risk_profiling.png)

### Page 3: Portfolio and Pricing Strategy
This screenshot was taken with two slicers set (small loans, part-time borrowers), so its totals are for that segment only.

![Portfolio and pricing strategy](images/page3_portfolio_pricing_strategy.png)

## Key findings

| Factor | Default rate |
|---|---|
| Income | 17.3% in the lowest-income quarter, 9.3% in the top half |
| Interest rate | 6.6% below 8% interest, 18.1% above 20% |
| Loan amount | 8.6% in the smallest quarter of loans, 15.5% in the largest |
| Employment | 13.6% unemployed, 12.0% part-time, 9.7% full-time |
| Credit score | 12.4% below 580, falling to 9.7% at 800 and above |
| Debt-to-income | 10.5% up to 0.2, 12.5% above 0.6 |

Borrowers with a score below 580 account for about 54% of defaults, but they also hold about 51% of the loans. In this dataset, credit score separates good and bad loans less than income, interest rate or loan size.

## Recommendations

1. Tighten underwriting for low-income borrowers asking for large loans, for example with a co-signer or a lower limit.
2. Price by risk, using income, loan size and DTI together instead of credit score alone.
3. Review high-DTI applications manually.
4. Watch the share of large loans, which default more often and cost more when they do.

## Data

`Loan_default.xlsx`: 48,917 rows and 18 columns, including age, income, loan amount, credit score, interest rate, DTI, employment type and a 0/1 default flag.

## Files

```
Loan_Default_Dashboard.pbix    Power BI report
Loan_default.xlsx              Source data
images/                        Dashboard screenshots
```

## How to open it

1. Download or clone this repository.
2. Open `Loan_Default_Dashboard.pbix` in Power BI Desktop.
3. If asked for the data, go to Transform data > Data source settings > Change source, and pick `Loan_default.xlsx`.

## Tools

Power BI (KPI cards, decomposition trees, scatter plots, slicers), Excel

## Author

Utkarsh Suman, PGDM (Analytics), SOIL School of Business Design | [LinkedIn](https://linkedin.com/in/utkarsh372)
