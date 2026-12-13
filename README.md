# Credit Card Default Analysis

**Question:** Which customers are likely to miss their credit card payment
next month, and which warning signs appear in the last six months?

**Data:** 30,000 customers of a Taiwanese bank, from the UCI Machine Learning
Repository ("Default of Credit Card Clients").

## Main findings
- Payment behavior matters far more than demographics.
- The default rate rises from 11.7% (never late) to 70.3% (late in all six months).
- Past late payments are an early warning, even for customers who paid on time last month.

## How to run
Install the packages with `pip install -r requirements.txt`, then open
`credit_risk_analysis.ipynb` in Jupyter. The data is in the folder.

## Tools
Python, pandas, matplotlib, seaborn
