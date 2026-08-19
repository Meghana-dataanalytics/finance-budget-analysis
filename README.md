# Personal Finance & Budget Analysis

A full pipeline from raw transaction data to a polished, chart-embedded budget report — built with Excel and Python.

## Overview
This project analyzes a full year (2025) of personal income and expenses to track savings trends, spending patterns, and budget adherence.

**Pipeline:** Excel (raw transactions) → Python/pandas (analysis) → Excel (formatted report with embedded charts)

## Tools Used
- **Python:** pandas, matplotlib, openpyxl
- **Excel:** raw data input and final formatted report

## Key Insights
- 💰 Average monthly savings rate: **28.1%**
- 📊 Total income: **$39,289** | Total expenses: **$28,225** | Net savings: **$11,064**
- 🏠 Highest spending category: **Rent** ($14,400/year)
- ⚠️ Only category over budget: **Healthcare** (avg $132/mo vs. $100 budgeted)
- ✅ All other categories (Groceries, Dining Out, Entertainment, Transport, etc.) stayed under budget

## What's in this repo
- `finance_analysis.ipynb` — full analysis notebook (data cleaning, monthly trends, category breakdown, budget vs. actual comparison, auto-generated insights)
- `budget_data.xlsx` — raw transaction data and budget targets
- `budget_report.xlsx` — final formatted report with embedded charts (Monthly Summary, Category Breakdown, Budget vs Actual, Charts)

## Charts Included
- Monthly Income vs Expenses
- Expense Breakdown by Category
- Monthly Savings Rate Trend
- Budget vs Actual Average Monthly Spend
