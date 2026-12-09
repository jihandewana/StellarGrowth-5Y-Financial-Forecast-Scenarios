# **StellarGrowth Co — 5-Year FP&A & Scenario Budget Model (Y1–Y8)**

## **Overview**

An Excel-based Financial Planning & Analysis (FP&A) and scenario budget model for **StellarGrowth Co** (adapted from a 365 Financial Analyst FP&A case study and expanded into a dynamic multi-scenario model). The workbook covers **Y1–Y3 (Actuals)** and **Y4–Y8 (5-Year Forecast)** in **USD thousands** (with USD working schedules for Training & Development), designed to show how **profit and expenses change through margin, cost efficiency, and business expansion over a 5-year horizon under automated reconciliation controls.**

## Model Architecture & Tabs

* **Executive_Dashboard:** Active scenario selector, assumption strip, summary KPI cards (Y8 Revenue, EBIT, Net Income, Revenue CAGR, Headcount, and Model Audit Status), and multi-year stream/P&L tables.
* **Control_Assumptions:** Scenario parameter table (Base Case, Optimistic Case, Pessimistic Case) driving active model inputs via dynamic index matching, alongside operational & governance rules.
* **Payroll:** Employee-level and stream-level headcount & compensation schedule across functions, including New joiner additions and discontinuation logic for Leisure and entertainment starting in Y4.
* **Revenue_COGS:** Stream-level revenue schedule, GPM-linked revenue mechanics in Y4–Y8, and COGS - Payroll vs. COGS - Other projections.
* **Training_Others:** Training & Development (T&D) workings (transitioning from lump sum + allowance in Y1–Y3 to per-FTE allowance in Y4+) and annual Interest Expense schedule (-$2,000/yr step-down from Y3).
* **PL_Budget:** Consolidated 5-year P&L statement (Y1–Y8) with growth rates, margin ratios, and **Financial Control & Reconciliation Checks.**

## Scenario & Profitability Mechanics (Y4–Y8)

The model evaluates three scenarios (Base Case, Optimistic Case, and Pessimistic Case) across key levers:

* **Margin (Target GPM):** 25.0% (Base), 32.5% (Optimistic), 20.0% (Pessimistic) in Y4–Y8.
* **Cost Efficiency (COGS - Other growth & OpEx / Revenue):** 6.0% (Base), 4.0% (Optimistic), 9.0% (Pessimistic) annual COGS - Other growth in Y4–Y8, paired with operating expense tracking as revenue scales.
* **Business Expansion & Restructuring:** Active sales hiring (New joiners/Str: 5 Base, 7 Optimistic, 3 Pessimistic FTE), updated per-employee T&D allowance ($400 Base, $600 Optimistic, $350 Pessimistic), and full exit from Leisure and entertainment starting in Y4.

## When Expenses Rise: Sustain, Growth More, or Loss?

Rather than treating higher expenses as automatically unfavorable, the model frames expense increases in three outcomes:

1. **Sustain (Profitable, Margin Compressed):** Expenses rise, but Gross Profit still covers OpEx and Interest Expense, keeping EBIT and Net Income positive while compressing profitability ratios.
2. **Growth More (Higher Spend, Higher Profit):** Expenses increase alongside expansion (such as additional FTEs and training in the Optimistic Case), but stronger Target GPM (32.5%) and lower COGS - Other growth (4.0%) expand Gross Profit enough to lift EBIT and Net Income well above the Base Case.
3. **Loss (Operating or Net Loss):** Expense growth or margin erosion (20.0% GPM and 9.0% COGS - Other growth in the Pessimistic Case) outpaces gross profit generation, pushing EBIT or Net Income below zero.

## Automated Reconciliation & Control Checks

Every scenario passes three built-in control checks on PL_Budget (with zero variance tolerance beyond rounding/floating-point precision):

* **Check 1:** Total P&L payroll (COGS - Payroll, Admin Expenses - Payroll, Selling Expenses - Payroll) vs. Payroll schedule total.
* **Check 2:** P&L Revenue vs. stream sum (Y1–Y3) and GPM-implied revenue (Y4–Y8).
* **Check 3:** Actual Gross Profit Margin % vs. Target GPM (Y4–Y8).

## Suggested Repository Structure
```text
stellargrowth-fpa-5y-scenario-model/
├── README.md
├── model/
│   └── StellarGrowth_FPA_5Y_Budget_Scenario_Model_JihanDewana.xlsx
├── visuals/
│   └── scenario_dashboard_demo.mp4
