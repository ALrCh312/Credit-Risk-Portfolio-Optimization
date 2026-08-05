# 🏦 Financial Portfolio Optimization & Credit Policy Re-Alignment

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/pandas-2.0%2B-150458.svg?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/numpy-1.24%2B-013243.svg?style=flat&logo=numpy&logoColor=white)](https://numpy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> An end-to-end quantitative risk framework transitioning a $373.5M digital lending portfolio from lagging bureau credit scoring models to dynamic transactional volatility profiling, alternative Early Warning Signals (EWS), and RAROC-driven capital allocation.

---

## 📄 Deliverables & Core Documentation

* 📊 **[Executive Presentation Deck (PDF)](./Portfolio%20Optimization%20presentation%20deck_Alok_Ranjan.pdf):** High-level slide deck summarizing the strategic disconnect, unit economic audit, and risk realignment for executive leadership.
* 📄 **[Credit Policy Recommendation Report (PDF)](./Credit%20Policy%20Recommendation%20Report%20Alok%20Ranjan.pdf):** Full technical institutional risk audit detailing the mathematical formulas, cohort analyses, and policy implementation roadmap.
* 💻 **[Python Data Pipeline & Risk Analytics (`.ipynb`)](./portfolio_optimization.ipynb):** Reproducible script containing the synthetic data generator, quantitative risk calculations, and empirical segmentation engines.

---

## 📌 Executive Summary

An audit of 6,000 active digital lending accounts representing $373,532,138 in deployed asset capital revealed structural risk hidden beneath flat bureau metrics. Legacy credit scoring models cluster borrowers across diverse risk profiles at an identical mean bureau score of ~680. This reporting latency creates adverse selection, particularly within variable-income borrower groups.

By extracting alternative bank ledger transaction histories, this framework replaces static bureau filters with a dynamic Risk-Adjusted Return on Capital (RAROC) model and a composite Early Warning Signal (EWS) matrix. 

### Key Performance Impacts
* 📉 **Systemic Default Reduction:** **-27.7%** reduction in gross portfolio defaults.
* 🛡️ **Capital Cushion Preservation:** **$10,139,666** insulated from high-risk exposure zones.
* 📈 **Net Interest Margin (NIM) Expansion:** **+1.38% (138 bps)** NIM expansion across active lines.

---

## 🏗️ Quantitative Architecture & Core Formulas

The core framework calculates Expected Loss ($EL$) and Net Margin across all portfolio assets using the following quantitative definitions:

$$\text{Expected Loss (EL)} = PD \times LGD \times EAD$$

Where:
* **$PD$ (Probability of Default):** Empirical default probability assigned based on borrower status (Default: 0.95, Delinquent 30+ DPD: 0.45, Current: 0.02).
* **$LGD$ (Loss Given Default):** Fixed at **60%** for unsecured variants (BNPL, Unsecured Personal Loans) and **40%** for asset-backed SME Working Capital lines.
* **$EAD$ (Exposure at Default):** Active loan principal balance.
* **Pricing Engine:** Structural interest rates applied per product line—**BNPL (24%)**, **SME Working Capital (18%)**, and **Unsecured Personal Loans (15%)**.
* **Net Margin Calculation:** $\text{Net Margin} = \text{Gross Revenue} - \text{Expected Loss} - \text{Customer Acquisition Cost (CAC)}$.

---

## 📊 Empirical Risk Analysis & Data Tables

### 1. Cohort Risk Segmentation (Bureau Latency Paradox)
While Gig Economy Workers show an average bureau score of 679.80 (virtually identical to Salaried Corporate borrowers at 678.85), their actual default rate spikes to 22.0% due to an elevated cash flow volatility index of 0.592.

| Employment Segment | Total Account Volume | Total Capital Deployed | Mean Bureau Score | Mean Cash Flow Volatility | Observed Default Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Gig Economy Worker** | 1,459 | $45,229,788 | 679.800 | 0.592 | **22.0%** |
| **Salaried Corporate** | 3,034 | $205,735,273 | 678.846 | 0.483 | **16.1%** |
| **Self-Employed SME** | 1,507 | $122,568,077 | 682.171 | 0.470 | **14.9%** |



### 2. Marketing Acquisition & Unit Economics Audit
Third-party DSA networks present high fixed CAC ($2,800) and elevated defaults (18.0%). Organic In-App conversions yield the highest Customer Lifetime Value Proxy ($20,960.55) at a minimal CAC ($350).

| Acquisition Channel | Account Volume | Avg. CAC ($) | Total Net Margin ($) | Default Rate | CLV Proxy Value ($) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DSA Partner Network** | 1,151 | $2,800.00 | $20,805,183.82 | 18.0% | $18,075.75 |
| **Digital Performance Ads** | 3,020 | $1,800.00 | $56,352,786.49 | 17.0% | $18,659.86 |
| **Organic In-App Conversion** | 1,829 | $350.00 | $38,336,848.74 | 17.0% | **$20,960.55** |


### 3. Product Configurations & Expected Loss Overview
Longer loan tenures create accelerated default risk premiums, particularly in unsecured BNPL lines where 36M and 48M maturities reach 19.0% default rates.

| Loan Product | Tenure (Months) | Allocated Capital ($) | Avg. Ticket Size ($) | Total Expected Loss ($) | Default Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **BNPL** | 12 | $22,704,289 | $37,037.99 | $3,711,772.16 | 16.0% |
| **BNPL** | 24 | $23,684,810 | $37,594.94 | $4,025,461.90 | 18.0% |
| **BNPL** | 36 | $22,557,217 | $37,470.46 | $4,115,006.83 | 19.0% |
| **BNPL** | 48 | $23,471,144 | $38,923.95 | $4,072,192.87 | 19.0% |
| **SME Working Capital** | 12 | $50,473,123 | $139,044.42 | $5,246,537.63 | 15.0% |
| **SME Working Capital** | 24 | $48,617,911 | $135,425.94 | $5,534,222.89 | 18.0% |
| **SME Working Capital** | 36 | $52,119,576 | $134,328.80 | $6,199,426.49 | 18.0% |
| **SME Working Capital** | 48 | $50,988,738 | $134,180.89 | $5,466,553.70 | 16.0% |
| **Unsecured Personal** | 12 | $19,376,302 | $37,478.34 | $3,218,658.33 | 16.0% |
| **Unsecured Personal** | 24 | $19,818,460 | $37,464.01 | $3,356,866.64 | 16.0% |
| **Unsecured Personal** | 36 | $19,817,689 | $39,242.95 | $3,609,163.94 | 19.0% |
| **Unsecured Personal** | 48 | $19,903,879 | $38,950.84 | $3,397,943.44 | 16.0% |



### 4. Predictive Early Warning Signal (EWS) Trigger Matrix
Accounts are flagged as high risk (`EWS_Triggered = 1`) when Cash Flow Volatility exceeds **0.45** and Payment Latency exceeds **8 days** over a rolling 30-day window. Flagged accounts exhibit a default rate jump from 15.9% to 22.0%.

| EWS Status | Criteria / Description | Total Accounts | Actual Defaults Observed | Actual Default Rate |
| :---: | :--- | :---: | :---: | :---: |
| **`EWS = 0`** | Safe Portfolio (Volatility $\le$ 0.45 or Latency $\le$ 8 days) | 4,703 | 750 | **15.9%** |
| **`EWS = 1`** | At-Risk Portfolio (Volatility > 0.45 & Latency > 8 days) | 1,297 | 285 | **22.0%** |



---

## 💡 Strategic Credit Policy Directives

1. **Dynamic Risk-Based Pricing:** Mandatory +350-basis-point interest rate premium applied to any new profile exceeding a verified 0.50 cash flow volatility index.
2. **Automated Exposure Locks:** Limit maximum allowed loan tenure to 12 months for gig-economy segments, and execute automated drawdown locks immediately upon an `EWS = 1` event.
3. **Origination Channel Re-allocation:** Re-route 25% of acquisition capital away from high-cost DSA networks into high-margin Organic In-App programs.

---

## 🛠️ Tech Stack & Dependencies

* **Language:** Python 3.10+ 
* **Data Processing & Analytics:** `pandas`, `numpy`
* **Environment:** Google Colab / Jupyter Notebook

---

## 📁 Repository Structure

```text
├── .gitignore                                           # Git ignore configuration rules
├── Credit Policy Recommendation Report Alok Ranjan.pdf   # Complete institutional risk & policy audit report
├── LICENSE                                              # MIT License
├── Portfolio Optimization presentation deck_Alok_Ranjan.pdf # Executive slide deck for senior leadership
├── README.md                                            # Executive overview & documentation
├── portfolio_optimization.ipynb                         # Full reproducible data generation & analysis notebook
└── requirements.txt                                     # Project dependencies
