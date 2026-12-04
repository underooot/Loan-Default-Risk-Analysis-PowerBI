# Loan-Default-Risk-Analysis-PowerBI
Interactive Power BI dashboard analysing 48.9K loans (11.64% default rate) to find credit, income, employment, DTI and interest-rate drivers of default, with underwriting and pricing recommendations.
**KEY INSIGHT**

The portfolio has 48.9K loans with an overall default rate of 11.64% (5,692 defaults).
Credit score matters: default risk falls steadily as credit quality improves. The Poor credit band accounts for the largest share of all defaults (~54%).
Income is the strongest single driver: the lowest-income quarter of borrowers defaults at about 17%, against roughly 9% for the top half.
Employment: unemployed (13.6%) and part-time (12.0%) borrowers default more often than full-time borrowers (9.7%).
Higher interest-rate tiers carry higher default rates (about 7% below 8% interest vs 18% above 20%), so pricing broadly reflects risk.
Higher debt-to-income tiers show higher default risk.
Exposure is concentrated in medium and large loans, and large loans carry the highest risk exposure.

**Recommendations**
Tighten underwriting for low-income borrowers with poor credit scores (for example, require a co-signer or lower the loan limit).
Use risk-based pricing by credit band and DTI tier rather than a flat rate.
Cap DTI at approval and review high-DTI applications manually.
Watch large-loan concentration, since a few defaults there cost the most.

**Repository Structure**
Loan-Default-Risk-Analysis-PowerBI/
├── Loan_Default_Dashboard.pbix     # Power BI report
├── data/
│   └── Loan_default.xlsx           # Source dataset
├── images/                         # Dashboard screenshots
│   ├── page1_credit_risk_overview.png
│   ├── page2_borrower_risk_profiling.png
│   └── page3_portfolio_pricing_strategy.png
└── README.md


How to Use
Download or clone this repository.
Open Loan_Default_Dashboard.pbix in Power BI Desktop (free).
If prompted, point the data source to data/Loan_default.xlsx (Transform data → Data source settings → Change source).
Use the slicers on each page to filter by education, employment type, marital status and loan band.
