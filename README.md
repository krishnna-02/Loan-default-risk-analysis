# Loan Default Risk Analysis

> Who defaults on a loan, and can simple statistics tell us before it happens?

A small data analysis project where I used Python, probability and statistics
to study loan default risk on 5000 customer records.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-data-lightgrey)
![Status](https://img.shields.io/badge/Status-Completed-green)

---

## The Problem

A bank gives loans to thousands of customers, but some of them never pay back.
The goal of this project is to explain the key statistics concepts in theory
and then use them on real-looking data to find which customers are risky.

## The Dataset

`loan_applications.csv` has 5000 rows and 7 columns.

| Column | Meaning |
|---|---|
| Customer_ID | Unique ID of the customer |
| Age | Age of the customer (21 to 65) |
| Income | Yearly income |
| Loan_Amount | Amount of loan taken |
| Credit_Score | Score from 300 to 850 |
| Loan_Term | Loan duration in months |
| Default_Status | Yes / No |

The data is synthetic (generated with an AI tool), so it is only for practice.

## What I Found

| Question | Answer |
|---|---|
| Overall chance of default | 16.2% |
| Chance of default if Credit Score < 600 | 34.7% |
| Chance of default if Credit Score is 700+ | 5.9% |
| Mean vs Median income | 68,554 vs 61,200 (right-skewed) |
| Loan amount skewness | 1.77 (long right tail) |

**Main takeaway:** customers with a credit score below 600 are about
2 times more likely to default than an average customer.

## What's Inside

```
loan-default-risk-analysis/
├── data/        -> loan_applications.csv
├── notebooks/   -> loan_default_analysis.ipynb   (Part B, Python work)
├── report/      -> Part_A_Theory_Answers.docx    (Part A, theory)
└── README.md
```

## Topics Covered

- **Theory:** mean, median, mode, variance, standard deviation, random variable,
  conditional probability, Bayes theorem, empirical vs theoretical probability,
  Poisson distribution
- **Probability:** contingency table, P(Default | Credit_Score < 600)
- **Distributions:** histogram with Gaussian curve, skewness, kurtosis, Q-Q plot
- **Linear algebra:** vectors, dot product, norm, angle between customers

## How to Run

1. Download or clone this repository
2. Install the libraries:
   `pip install pandas numpy matplotlib seaborn scipy`
3. Open `loan_default_analysis.ipynb` in Jupyter or Google Colab
4. Keep the CSV path correct and click **Run all**

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy

## Author

**<Your Name>**
<Class / College> | <GitHub link>
