# Module 04 — Risk, Compliance & Regulatory Landscape

> **Series:** Banking-101 Domain Masterclass
> **Previous Module:** [03 — Payments & Transaction Banking](./03-payments-transaction-banking.md)
> **Next Module:** [05 — Digital Banking & FinTech Trends](./05-digital-banking-fintech.md)

---

## Overview

Risk and Compliance is the **immune system of banking** — the frameworks, rules, and processes that prevent banks from collapsing, being misused for crime, or harming customers. Every product, process, and decision in banking is shaped by risk and regulatory considerations.

**Why it matters:**
- Banks operate with **extreme leverage** — they lend out 10x+ what they hold in capital. A small shock can wipe them out (2008 proved this)
- Banks handle **public money** — depositors must be protected
- Banks are **systemically important** — a single large bank failing can cascade into an economic crisis
- Regulatory fines are **enormous** — HSBC paid $1.9B for AML failures; Deutsche Bank paid $2.5B for rate manipulation

> Think of risk & compliance as the **rules of the game** — banks that master them build sustainable businesses; those that ignore them face collapse or massive penalties.

### The Three Lines of Defence Model

```
1st Line → Business Units (RMs, traders, operations) — own the risk
2nd Line → Risk & Compliance functions — set policy, monitor, challenge
3rd Line → Internal Audit — independently verify controls work
4th Line → External Audit + Regulators — ultimate oversight
```

### Types of Risk in Banking

| Risk Type | Description |
|---|---|
| **Credit Risk** | Borrower won't repay |
| **Market Risk** | Asset values move adversely |
| **Operational Risk** | Systems, people, processes fail |
| **Liquidity Risk** | Can't meet cash obligations |
| **Regulatory Risk** | Non-compliance with rules |
| **Reputational Risk** | Loss of public trust |

---

## Key Components

### 1. The Basel Framework — The Global Capital Bible

**What is Basel?**
International banking regulations developed by the **Basel Committee on Banking Supervision (BCBS)** — based in Basel, Switzerland. Sets minimum capital requirements to ensure banks can absorb losses.

---

#### Basel I (1988) — The Foundation

- Introduced **Capital Adequacy Ratio (CAR)** — minimum 8% of risk-weighted assets
- Treated all corporate loans equally regardless of borrower quality
- **Limitation:** Did not account for market risk or operational risk

---

#### Basel II (2004) — Three Pillars

**Pillar 1 — Minimum Capital Requirements**

| Risk | Approach |
|---|---|
| **Credit Risk** | Standardized Approach (SA) or Internal Ratings-Based (IRB) |
| **Market Risk** | Standardized or Internal Models Approach |
| **Operational Risk** | Basic Indicator, Standardized, or Advanced Measurement |

**Pillar 2 — Supervisory Review**
- Regulators review whether banks hold *enough* capital for their specific risk profile
- **ICAAP** — bank's own self-assessment
- **SREP** — regulator's assessment

**Pillar 3 — Market Discipline**
- Banks must **disclose** risk exposures and capital adequacy publicly

**Limitation:** Failed to prevent 2008 crisis — off-balance-sheet exposures not captured.

---

#### Basel III (2010, phased to 2028) — Post-Crisis Overhaul

The response to Lehman Brothers. Dramatically tightened capital and liquidity requirements.

**A. Higher & Better Quality Capital**

```
Capital Structure:
├── Tier 1 Capital (going concern)
│   ├── CET1 (Common Equity Tier 1) → Ordinary shares + retained earnings → Min 4.5%
│   └── AT1 (Additional Tier 1) → Perpetual bonds (CoCos) → Min 1.5%
└── Tier 2 Capital (gone concern) → Subordinated debt → Min 2%

Total Minimum CAR = 8%
+ Capital Conservation Buffer = 2.5%
+ Countercyclical Buffer = 0–2.5%
= Effective minimum ~10.5–13%
```

> **CET1 is the highest quality capital** — pure equity that absorbs losses first.

**B. Leverage Ratio**
- Minimum 3% Tier 1 Capital / Total Exposure
- Prevents banks from gaming risk-weight calculations

**C. Liquidity Requirements**

| Ratio | Full Name | Meaning | Minimum |
|---|---|---|---|
| **LCR** | Liquidity Coverage Ratio | Hold enough HQLA to survive 30-day stress | 100% |
| **NSFR** | Net Stable Funding Ratio | Long-term assets funded by stable long-term funding | 100% |

**D. SIFI Surcharge**
- Systemically Important Financial Institutions must hold additional **1–3.5% CET1**
- G-SIBs (Global): HSBC, JPMorgan, BNP Paribas
- D-SIBs (Domestic): SBI, HDFC Bank in India

---

#### Basel IV (Basel III Final) — 2025–2028

- **Output floor:** Internal models can't produce capital requirements lower than 72.5% of standardized approach
- Revamped **CVA (Credit Valuation Adjustment)** framework
- New **FRTB (Fundamental Review of the Trading Book)** — overhauled market risk capital

---

### 2. Credit Risk Management

| Concept | Definition |
|---|---|
| **PD (Probability of Default)** | Likelihood borrower defaults within 1 year |
| **LGD (Loss Given Default)** | % of exposure lost if default occurs |
| **EAD (Exposure at Default)** | Outstanding amount at time of default |
| **Expected Loss (EL)** | PD × LGD × EAD — provisioned for in P&L |
| **Unexpected Loss (UL)** | Tail risk — covered by capital |
| **RWA (Risk-Weighted Assets)** | Assets adjusted for riskiness; drives capital requirement |
| **RAROC** | Risk-Adjusted Return on Capital — is this deal worth the capital it consumes? |
| **ECL (Expected Credit Loss)** | IFRS 9 concept — provision = expected loss over loan lifetime |

**IFRS 9 — The Accounting Revolution:**

Under old rules (IAS 39), banks provisioned only when a loss was *incurred*. IFRS 9 (2018) moved to **Expected Credit Loss** — provision forward-looking losses immediately.

```
Stage 1: Performing loans → 12-month ECL provision
Stage 2: Significant credit deterioration → Lifetime ECL provision
Stage 3: Credit-impaired (NPA) → Lifetime ECL + impairment
```

---

### 3. Market Risk

Risk that the **value of the bank's trading portfolio** falls due to interest rate changes, FX movements, equity price changes, or volatility.

| Measure | Definition |
|---|---|
| **VaR (Value at Risk)** | Maximum loss over X days with Y% confidence (e.g., "99% 1-day VaR = $50M") |
| **Stressed VaR** | VaR calculated under stressed market conditions |
| **ES (Expected Shortfall)** | Average loss beyond the VaR threshold — better tail risk measure |
| **DV01** | Dollar value change per 1 basis point move in interest rates |
| **Duration** | Sensitivity of bond price to interest rate changes |

---

### 4. Operational Risk

Risk of loss from **failed internal processes, people, systems, or external events**.

**Basel categories:** Internal fraud, external fraud, employment practices, client suitability failures, system failures, business disruption, execution errors.

**Key tool: RCSA (Risk & Control Self-Assessment)**
Each business unit identifies risks → assesses likelihood & impact → maps to controls → residual risk rating.

---

### 5. AML / CFT Compliance

**AML = Anti-Money Laundering | CFT = Countering Financing of Terrorism**

**The 3 Stages of Money Laundering:**

```
Stage 1 — PLACEMENT   → Dirty cash enters the financial system
                         (e.g., cash deposits at multiple branches)

Stage 2 — LAYERING    → Obscuring the trail through complex transactions
                         (shell companies, multiple transfers, crypto)

Stage 3 — INTEGRATION → Clean money re-enters the economy
                         (real estate, luxury goods, investments)
```

**Bank's AML Obligations:**

| Obligation | Description |
|---|---|
| **KYC** | Verify customer identity at onboarding |
| **CDD** | Customer Due Diligence — understand business, expected transactions |
| **EDD** | Enhanced Due Diligence — deeper checks for high-risk customers (PEPs, high-risk countries) |
| **Transaction Monitoring** | Real-time / batch screening for suspicious patterns |
| **SAR** | Suspicious Activity Report — filed with FIU when suspicious activity detected |
| **Sanctions Screening** | Screen against OFAC, UN, EU sanctions lists |
| **PEP Screening** | Identify Politically Exposed Persons |

**Global AML Regulators:**
- **FATF** — sets global AML standards; grey/blacklists countries
- **FinCEN** (USA), **FCA** (UK), **FIU-IND** (India)

---

### 6. DORA — Digital Operational Resilience Act

**What is DORA?**
The EU's **Digital Operational Resilience Act** (effective January 2025) — ensuring financial institutions can withstand, respond to, and recover from **ICT (Information & Communication Technology) disruptions**.

**5 Pillars of DORA:**

| Pillar | Requirement |
|---|---|
| **ICT Risk Management** | Formal framework for managing technology risks |
| **ICT Incident Reporting** | Mandatory reporting of major incidents to regulators |
| **Digital Operational Resilience Testing** | Annual TLPT (Threat-Led Penetration Testing) |
| **Third-Party Risk Management** | Manage risk from cloud providers, fintechs, core banking vendors |
| **Information Sharing** | Banks encouraged to share cyber threat intelligence |

**Key DORA Requirement — Third-Party Risk:**
Banks must maintain a **register of all ICT third-party providers**, conduct due diligence on critical vendors, and ensure **contractual exit strategies** exist.

---

### 7. Other Key Regulations

| Regulation | Region | Focus |
|---|---|---|
| **Dodd-Frank Act** | USA | Post-2008 reform; Volcker Rule (no proprietary trading) |
| **MiFID II** | EU | Market transparency, investor protection, trade reporting |
| **GDPR** | EU | Data privacy — affects all customer data handling |
| **PSD2** | EU | Open Banking — banks must share data with licensed third parties via APIs |
| **FRTB** | Global | New market risk capital framework for trading books |
| **BRRD** | EU | Bank Recovery & Resolution Directive — bail-in instead of bailout |
| **RBI Master Directions** | India | Comprehensive guidelines on lending, KYC, cybersecurity |
| **IBC** | India | Insolvency & Bankruptcy Code |
| **SEBI Regulations** | India | Capital markets, mutual funds, investment banking |

---

## End-to-End Process Flows

### Credit Risk Process — Loan Portfolio Management

```
Step 1: Underwriting          → Credit appraisal, rating assignment (AAA to D)
Step 2: Limit Setting         → Single borrower limit, group exposure limit, sector cap
Step 3: Disbursement          → Funds released post documentation
Step 4: Ongoing Monitoring    → Quarterly financials, covenant tracking, EWS triggers
Step 5: Classification        → Standard → SMA-0 → SMA-1 → SMA-2 → NPA (90 days overdue)
Step 6: Provisioning          → As per IFRS 9/RBI norms (Stage 1, 2, 3)
Step 7: Recovery              → Restructuring → SARFAESI → IBC / NCLT → Write-off
```

**NPA Classification (RBI):**

```
SMA-0: Overdue 1–30 days    → Watch list
SMA-1: Overdue 31–60 days   → Elevated concern
SMA-2: Overdue 61–90 days   → High risk
NPA:   Overdue > 90 days    → Non-Performing Asset → mandatory provisioning
```

---

### AML Transaction Monitoring Process

```
Step 1: Rule-Based Alerts     → System flags: large cash deposit, frequent
                                 round-number transfers, sudden spike in activity
Step 2: ML Model Scoring      → Behavioral analytics assigns risk score to each alert
Step 3: Alert Triage          → Level 1 analyst reviews alert (true/false positive)
Step 4: Investigation         → Level 2 analyst deep-dives: source of funds,
                                 counterparties, geography, pattern analysis
Step 5: Decision              → Close (false positive) OR Escalate
Step 6: SAR Filing            → If suspicious: file SAR/STR with FIU within 7 days
Step 7: Account Action        → Restrict / close account, freeze funds if required
Step 8: No Tipping Off        → Bank CANNOT inform the customer a SAR was filed
```

---

### Capital Adequacy Calculation (Simplified)

```
Step 1: Calculate Risk-Weighted Assets (RWA)
        → Assign risk weights to each asset class:
           Government bonds    = 0% risk weight
           Retail mortgages    = 35% risk weight
           Corporate loans     = 100% risk weight
           Unsecured personal  = 150% risk weight

Step 2: Apply risk weights to outstanding balances
        → e.g., ₹100 Cr corporate loan × 100% = ₹100 Cr RWA

Step 3: Sum all RWAs across the portfolio

Step 4: Calculate Capital Ratios
        → CET1 Ratio = CET1 Capital / Total RWA ≥ 4.5%
        → Total CAR  = Total Capital / Total RWA ≥ 8% (+ buffers)

Step 5: If below threshold → Raise capital (equity issuance, AT1 bonds) or
        reduce RWA (sell assets, reduce lending)
```

---

## Real-World Example

### The Silicon Valley Bank (SVB) Collapse — Every Risk Type in One Story

**March 2023. SVB — a $212 billion US bank — collapsed in 48 hours.**

**Market Risk Failure:**
SVB invested $80B+ of customer deposits into long-duration US government bonds when rates were near zero (2020–21). When the Fed raised rates aggressively (0% → 5.25%), bond prices crashed. SVB sat on **$15B+ in unrealized losses** — but hadn't hedged interest rate risk.

**Liquidity Risk Failure:**
SVB's depositors were tech startups — a concentrated, correlated base. As tech funding dried up, startups began withdrawing. SVB was forced to **sell bonds at a loss** to meet withdrawals — crystallizing the unrealized losses.

**Operational / Communication Risk Failure:**
SVB announced a $1.8B loss and a capital raise — *poorly communicated*, triggering panic. Within 48 hours, depositors attempted to withdraw **$42 billion in a single day** — a bank run accelerated by social media.

**Regulatory Risk:**
SVB was exempt from stringent Basel III rules because of a **2018 US regulatory rollback**. Had full Basel III LCR applied, SVB would have been required to hold more liquid assets.

**Outcome:** FDIC seized SVB on March 10, 2023. US government guaranteed all deposits. **First major bank failure since 2008.**

**Lessons:**
- Duration mismatch between assets and liabilities is existential
- Concentration risk (in assets AND depositor base) is lethal
- Basel III liquidity rules exist for exactly this reason
- Social media has made bank runs instantaneously viral

---

## Key Terms

| Term | Definition |
|---|---|
| **CAR / CRAR** | Capital Adequacy Ratio — Total Capital / RWA; minimum 10.5%+ under Basel III |
| **CET1** | Common Equity Tier 1 — highest quality capital (equity + retained earnings) |
| **RWA** | Risk-Weighted Assets — assets adjusted for credit/market/op risk |
| **LCR** | Liquidity Coverage Ratio — 30-day liquidity stress survival ratio |
| **NSFR** | Net Stable Funding Ratio — long-term structural liquidity ratio |
| **NPA** | Non-Performing Asset — loan overdue >90 days |
| **SMA** | Special Mention Account — early warning stage before NPA |
| **ECL** | Expected Credit Loss — forward-looking provisioning under IFRS 9 |
| **PD / LGD / EAD** | Probability of Default / Loss Given Default / Exposure at Default |
| **VaR** | Value at Risk — maximum expected loss within confidence interval |
| **HQLA** | High Quality Liquid Assets — assets counting toward LCR buffer |
| **AML** | Anti-Money Laundering |
| **KYC / CDD / EDD** | Customer identity verification — standard / enhanced due diligence |
| **SAR / STR** | Suspicious Activity / Transaction Report — filed with FIU |
| **FATF** | Financial Action Task Force — global AML standard setter |
| **PEP** | Politically Exposed Person — higher risk, requires EDD |
| **DORA** | Digital Operational Resilience Act — EU ICT resilience regulation |
| **TLPT** | Threat-Led Penetration Testing — ethical hacking of bank systems |
| **ICAAP** | Internal Capital Adequacy Assessment Process |
| **SREP** | Supervisory Review and Evaluation Process |
| **G-SIB / D-SIB** | Global / Domestic Systemically Important Bank — "Too Big to Fail" |
| **Bail-in** | Converting bank's debt to equity to recapitalize — replaces taxpayer bailout |

---

## Trends & Challenges

### Trends Reshaping Risk & Compliance

**1. AI-Powered Risk Management**
ML models driving real-time fraud detection, AML monitoring, credit scoring. Explainability challenge: Regulators demand banks explain *why* an AI model declined a loan. GenAI automating regulatory reporting, policy interpretation, SAR drafting.

**2. Climate Risk — The New Frontier**
TCFD mandates — banks must disclose climate-related risks. Physical risk (flood-prone collateral), transition risk (stranded fossil fuel assets). RBI, ECB, PRA all mandating **climate stress testing**.

**3. Cyber Risk as Systemic Risk**
DORA (EU), SEBI cybersecurity framework (India), NIST (USA) — regulators treating cyber risk like credit risk. Banks spending **$10B+ annually** on cybersecurity.

**4. RegTech Explosion**
Automating compliance: KYC automation, real-time regulatory reporting, policy management. Players: Chainalysis, ComplyAdvantage, Actico, Themis. Banks replacing armies of compliance analysts with automated workflows.

**5. Crypto & Digital Asset Regulation**
**MiCA (Markets in Crypto Assets)** — EU's comprehensive crypto framework (2024). FATF Travel Rule — crypto exchanges must share sender/receiver data like banks. Regulatory uncertainty remains the biggest barrier.

**6. Operational Resilience**
RBI's Business Continuity guidelines, Bank of England's Operational Resilience policy. **Important Business Services (IBS)** — identify critical services and ensure they never go down. **Impact Tolerances** — maximum downtime a bank can tolerate for each service.

### Key Challenges

- **Regulatory fragmentation** — different rules in 50+ countries; billions spent on compliance
- **Model risk** — over-reliance on risk models that fail in tail events
- **Data quality** — risk models only as good as the data feeding them
- **Talent gap** — intersection of banking + technology + regulation is extremely scarce
- **Cost of compliance** — estimated $270B spent globally on financial crime compliance annually

---

## Quick Summary

> **Risk & Compliance** is the framework that keeps banks **solvent, honest, and trustworthy** — governing capital adequacy, liquidity, credit quality, market exposures, financial crime prevention, and digital resilience.

| Framework | Core Purpose | Key Metric |
|---|---|---|
| **Basel III** | Ensure banks hold enough capital | CET1 ≥ 4.5%, CAR ≥ 10.5%+ |
| **LCR / NSFR** | Ensure banks survive liquidity stress | LCR ≥ 100%, NSFR ≥ 100% |
| **IFRS 9** | Forward-looking loan provisioning | Stage 1/2/3 ECL |
| **AML / KYC** | Prevent financial crime | SAR filings, screening hits |
| **DORA** | Digital resilience for EU financial sector | ICT risk, TLPT, third-party mgmt |
| **VaR / Stress Testing** | Measure & limit market risk | Daily VaR, stressed scenarios |

> **The fundamental tension:** Too little risk = no profit. Too much risk = collapse. The entire regulatory framework exists to keep banks in the **profitable but survivable zone.**

---

*Previous: [Module 03 — Payments & Transaction Banking](./03-payments-transaction-banking.md)*
*Next: [Module 05 — Digital Banking & FinTech Trends](./05-digital-banking-fintech.md)*
