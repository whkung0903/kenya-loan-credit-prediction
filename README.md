# Kenya Loan Default Prediction
A course project (BA810 Supervised Machine Learning, Fall25 Instructor: Nachiketa Sahoo)

Boston University, Master of Business Analytics

Team leader: Grace Kung

Team Members: Bruce Liu, Emily Su, Allen Chiu

## Project Overview
### Problem Definition
Using loan information & macro-economic indicators to predict Default / Paid, we identify high-risk applicants, 
minimize defaults & costs, and ensure balanced lending practice.

### Business Value
* For financial institutions: Risk Mitigation, Optimized Lending Decisions, Revenue Growth
* For borrowers: Fairer Loan Terms, Financial Inclusion
* For government: Economic Stability, Trust in Financial Systems

### Data Sources
* [Kenya Loan Dataset](https://zindi.africa/competitions/african-credit-scoring-challenge/data)
* [Kenya Monthly Economic Indicators](https://www.centralbank.go.ke/monthly-economic-indicators/)

### Data Dictionary
##**2.3 Data Dictionary**
Data Size: 66854 rows x 26 columns

| Column Name                     | Data Type       | Description |
|----------------------------------|------------------|-------------|
| ID                               | int64            | A unique identifier for each entry in the dataset. |
| customer_id                      | int64            | Unique identifier for each customer in the dataset. |
| country_id                       | object           | Identifier or code representing the country where the customer resides or where the loan was issued. |
| tbl_loan_id                      | int64            | Unique identifier for each loan associated with the customer. |
| lender_id                        | int64            | Unique identifier for the lender or institution that issued the loan. |
| loan_type                        | object           | The category or type of loan. |
| Total_Amount                     | float64          | The total loan amount initially disbursed to the customer. |
| Total_Amount_to_Repay            | float64          | The total amount the customer is expected to repay, including principal, interest, and fees. |
| disbursement_date                | datetime64[ns]   | The date when the loan amount was disbursed to the customer. |
| due_date                         | object           | The date by which the loan repayment is due. |
| duration                         | int64            | The length of the loan term, typically expressed in days. |
| New_vs_Repeat                    | object           | Indicates whether the loan is the customer's first loan ("New") or if the customer has taken loans before ("Repeat"). |
| Amount_Funded_By_Lender          | float64          | The portion of the loan funded directly by the lender. |
| Lender_portion_Funded            | float64          | Percentage of the total loan amount funded by the lender. |
| Lender_portion_to_be_repaid      | float64          | The portion of the outstanding loan that needs to be repaid to the lender. |
| target                           | int64            | This variables takes the value 0 or 1. 1 means the customer defaulted on the loan, whereas 0 means, the customer paid the loan. |
| year                             | int32            | Year of the loan record. |
| month                            | int32            | Month of the loan record. |
| overall_inflation                | float64          | Monthly inflation indicator. |
| CBR_interest_rates               | float64          | Central Bank Reference interest rate. |
| avg_exchange_rates_to_USD        | float64          | Average monthly exchange rate (KES to USD). |
| total_assets_of_banking_KSh_B    | float64          | Total banking sector assets (in billions KSh). |
| external_debt_ratio              | float64          | External debt ratio for the period. |
| total_domestic_debt              | float64          | Total domestic debt level. |
| market_capitalization_KSh_B      | float64          | Market capitalization (in billions KSh). |
| bond_volume_KSh_M                | float64          | Bond market volume (in millions KSh). |

## Model Evaluation
* GaussianNB, Logistic Regression, and GradientBoosting showed the highest balanced accuracy.
* We used the 3 models to stack and got a balanced accuracy of 0.67.

## Challenge & Mitigation
### Limitations
* Estimated Cost Matrix
  * Using estimates based on Lab 4 Cost Matrix rather than verified cost data
  * Model's optimization is constrained by the accuracy of these assumptions
  * Incorporating real cost information would likely shift decision boundaries and improvepractical relevance
* Data Quality Issues
  * The dataset focused on loan structure attributes and macroeconomic indicators, ratherthan features like credit history and income that could more accurately predict default
  * Incorporating borrower-specific features would likely lead to substantial improvements in predictive performance.
### Biggest Challenge
Hyperparameter Tuning Search Limitations
* The large data size and high time complexityof search methods made it impractical toexplore broader parameter ranges with GridSearch
* As a result, the final model may not reflect thebest possible configuration
* Additional tuning with optimized searchstrategies or better computational resources could improve the model
