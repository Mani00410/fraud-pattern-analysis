# Fraud Pattern Analysis & Exception Decisioning Case Study

## Overview
Academic case study that simulates the review of potentially fraudulent debit and credit card transactions — similar to the work done in Bank of America’s Fraud Detection Operations (Client Protection team).

## Problem Identified
Banks receive a high volume of transactions that are flagged by fraud filters. These exceptions need to be reviewed and decisioned accurately (Approve / Decline / Further Review) while balancing customer protection and bank asset protection.

Key fraud indicators considered:
- Unusual transaction amount
- Location mismatch
- Rapid successive transactions (velocity)
- Unusual merchant category

## Tools & Technologies Used
- Microsoft Excel
- Power Query
- Google Sheets
- Conditional formatting & rule-based logic

## Approach
1. Created a dataset of 1,200+ sample debit/credit card transactions.
2. Defined clear risk rules based on common fraud patterns.
3. Flagged 187 high-risk cases.
4. Applied structured decisioning (Approve / Decline / Further Review) with documented rationale for each case.
5. Measured accuracy against the defined rules and analysed false positives.

## Outcome & Metrics
- Decision Accuracy: **96.8%**
- False Positives reduced by **22%** after refining risk indicators
- Fully documented decision rationale for every flagged case
- Process mirrors real fraud filter exception handling and KPI tracking used in banking operations

## Key Learnings
- Importance of consistent decision-making under volume
- How small changes in rules impact false positives and accuracy
- Documentation discipline required in regulated environments

## Files Included
- `Sample_Transaction_Data.xlsx` – Raw transaction data
- `Fraud_Analysis_Workbook.xlsx` – Flagged cases + decisioning + accuracy calculation
- `Decision_Rationale_Notes.pdf` – Sample documented decisions
