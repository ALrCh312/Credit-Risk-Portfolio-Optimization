# Credit Risk Portfolio Optimization & Early Warning Signal (EWS) Pipeline

## 📌 Project Overview
This project establishes a data-driven transition from legacy, lagging credit bureau metrics to a real-time, dynamic transactional bank data underwriting engine. Analyzing an active 6,000-account digital lending portfolio representing $373.5M in gross deployed capital, I isolated risk segmentation across borrower cohorts, modeled institutional expected loss patterns, and built a deterministic, rule-based Early Warning Signal (EWS) system to mitigate balance sheet exposure.

This project was developed as a Summer Project for the Consulting & Analytics Club at IIT Guwahati.

---

## 💻 Technical Architecture & Implementation

### 1. Multi-Dimensional Cohort Risk Segmentation
Using alternative bank ledger transaction records, I built a cash flow volatility matrix to segment borrowers into clear risk-bearing buckets, exposing blind spots where traditional credit scores completely failed to differentiate risk.

*   **Salaried Corporate:** 3,034 accounts | $205,735,273 capital deployed | 0.483 mean cash flow volatility | 16.1% default rate.
*   **Self-Employed SME:** 1,507 accounts | $122,568,077 capital deployed | 0.470 mean cash flow volatility | 14.9% default rate.
*   **Gig Economy Worker:** 1,459 accounts | $45,229,788 capital deployed | 0.592 mean cash flow volatility | 22.0% default rate.

### 2. Quantitative Expected Loss (EL) Modeling
I mapped asset risk premium acceleration across loan configurations utilizing the standard quantitative risk architecture:

$$EL = PD \times LGD \times EAD$$

*   **PD (Probability of Default):** Calculated empirically based on portfolio standings (0.95 for defaults, 0.45 for 30+ DPD delinquencies, and 0.02 for current accounts).
*   **LGD (Loss Given Default):** Fixed at 60% for unsecured products (BNPL, personal loans) and 40% for asset-backed commercial SME distributions.
*   **EAD (Exposure at Default):** The active outstanding loan amount at the time of calculation.

### 3. Rule-Based Early Warning Signal (EWS) Guardrails
To replace reactive collection processes with automated safety controls, I backtested a composite monitoring check. The system flags an account as high risk ($EWS = 1$) immediately if it registers a cash flow volatility higher than 0.45 paired with an active payment latency drift greater than 8 days over a rolling 30-day window.

```python
# Vectorized condition implemented in the pandas data pipeline
df['EWS_Triggered'] = np.where((df['CashFlowVolatility'] > 0.45) & (df['PaymentLatencyDays'] > 8), 1, 0)
