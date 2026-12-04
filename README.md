# Credit Card Default Risk Analytics (Python EDA + Power BI)

## Project Overview
An end-to-end credit risk analysis of **30,000 credit card clients** (UCI Credit Card Default dataset) combining **Python (Pandas, Matplotlib, Seaborn)** for exploratory data analysis and feature engineering with an interactive **2-page Power BI executive dashboard**.

- **Portfolio Size:** 30,000 clients  
- **Baseline Default Rate:** 22.12% (6,636 defaulters)  
- **Over-Limit Clients (>100% Utilization):** 7.04%

---

## Key Analytical Findings

1. **Recent Delinquency (`PAY_1`) is the Primary Default Driver**
   - Clients who paid in full (`-1`), revolved minimum due (`0`), or had no consumption (`-2`) defaulted at **12.8%–16.8%** (well below the 22.12% baseline).
   - Risk jumps to **33.9%** at 1 month past due and surges to **69.1%–71.9%** at 2+ months past due.

2. **Zero-Payment Behavior Signals Immediate Distress**
   - Among clients carrying a positive August statement balance, the **2,220 zero-payers** in September defaulted at **52.52%**, compared to **19.69%** for clients who made a payment (**2.67x** higher risk).

3. **Credit Limit Tiers & Over-Limit Utilization**
   - Default rates decline monotonically with higher credit limits: **31.79%** (`Low: 10k–50k`), **24.72%** (`Medium: 50k–140k`), **17.35%** (`High: 140k–240k`), and **13.98%** (`Very High: 240k+`).
   - Accounts exceeding 100% credit utilization (`BILL_AMT1 / LIMIT_BAL > 1.0`) default at **30.05%** vs. **21.52%** for accounts within limit.

4. **6-Month Bill vs. Payment Divergence (`Apr–Sep`)**
   - Healthy accounts show rising median bills (`16.7k` $\rightarrow$ `23.1k` NT$) matched by steadily increasing median payments (`1.7k` $\rightarrow$ `2.46k` NT$).
   - Defaulting accounts maintain elevated median balances (`18.0k` $\rightarrow$ `20.2k` NT$) while median payments stagnate (`1.0k` $\rightarrow$ `1.63k` NT$).

---

## Tech Stack & Methodology
- **Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`):** Data cleaning, category consolidation (`EDUCATION`, `MARRIAGE`), feature engineering (`Total_Delayed_Months`, `Utilization_Sep`, `Over_Limit`, `Paid_Zero_Sep`), and distribution/trend analysis using median aggregation to handle skewed financial amounts.
- **Power BI (`Power Query`, `DAX`):** Unpivoted 12 monthly billing/payment columns (`BILL_AMT1–6`, `PAY_AMT1–6`) for chronological trend modeling, built `DISTINCTCOUNT` and conditional `MEDIAN` measures, and designed a 2-page interactive report (*Risk Drivers* & *Financial Trends*) with synchronized demographic slicers.
