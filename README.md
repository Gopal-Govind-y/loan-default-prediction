# Loan Default Prediction

## Objective
Identify applicants who are high credit risks.

## Data
UCI Statlog German Credit Data: 1,000 records, 30% bad credit.
https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data

## Tools
Python, Pandas, SQL (SQLite), Matplotlib, scikit-learn

## Results (test set: 200 records)
| Model | AUC | Defaulter recall | Precision |
|---|---|---|---|
| Logistic Regression | 0.806 | 0.80 | 0.56 |
| Random Forest | 0.804 | 0.70 | 0.60 |

## Recommendations
- Review applicants with negative checking balances more carefully.
- Use the model to support credit officers, not replace them.
- Test on recent Indian data before real use.

## Limitations
Small, old dataset with known coding errors; single train-test split.
Use of age would need fairness and regulatory checks.
