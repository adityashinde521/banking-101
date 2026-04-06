# Module 01 — Retail Banking Products & Processes

> **Series:** Banking-101 Domain Masterclass
> **Prerequisite:** None — start here
> **Next Module:** [02 — Corporate & Commercial Banking](./02-corporate-banking.md)

---

## Overview

Retail banking (also called **consumer banking** or **personal banking**) refers to the suite of financial services that banks offer directly to **individual customers and households** — as opposed to businesses or institutions.

**Why it matters:**
- It is the **largest revenue segment** for most commercial banks by customer volume
- It forms the **deposit base (CASA)** that funds the bank's lending activities
- It is the **most visible face** of banking — branches, ATMs, mobile apps
- Regulatory scrutiny is highest here due to **consumer protection** requirements

> Think of retail banking as the **"B2C" arm of a bank** — high volume, standardized products, margin driven by scale.

---

## Key Components

### 1. Liability Products *(Bank owes the customer)*

| Product | Description |
|---|---|
| **Savings Account** | Interest-bearing account for individuals; liquid and low-risk |
| **Current Account** | Non-interest (mostly) transactional account for frequent use |
| **Fixed Deposit (FD)** | Lump sum locked for a fixed term at a higher interest rate |
| **Recurring Deposit (RD)** | Monthly fixed contribution; builds a corpus over time |
| **NRI Accounts** | NRE/NRO accounts for non-resident customers |

> **CASA = Current Account + Savings Account** — this is the **cheapest source of funds** for a bank. A high CASA ratio = healthy, low-cost deposit base.

---

### 2. Asset Products *(Customer owes the bank)*

| Product | Description |
|---|---|
| **Home Loan / Mortgage** | Long-term secured loan against property |
| **Auto Loan** | Loan for vehicle purchase; asset-backed |
| **Personal Loan** | Unsecured loan for any personal use; higher interest rate |
| **Credit Card** | Revolving credit facility with a credit limit |
| **Education Loan** | Loan for higher education; often subsidized |
| **Loan Against Property (LAP)** | Secured loan using property as collateral |

---

### 3. Third-Party / Fee-Based Products

- **Insurance** (life, health, general) — sold as bancassurance
- **Mutual Funds / SIPs** — distributed through the bank
- **Forex Services** — currency exchange, travel cards
- **Demat & Trading Accounts** — investment products

---

### 4. Delivery Channels

| Channel | Description |
|---|---|
| **Branch Banking** | Physical touchpoint; high-cost, trust-intensive |
| **ATM Network** | Cash dispensing, balance inquiry |
| **Internet Banking** | Desktop-based self-service |
| **Mobile Banking App** | Dominant channel today |
| **Phone Banking / IVR** | Assisted service |
| **Video KYC** | Remote onboarding |

---

## End-to-End Process Flow — Customer Lifecycle

### Phase 1: Customer Acquisition & Onboarding

**Step 1 — Lead Generation**
Customer discovers the bank via branch walk-in, digital ad, referral, or aggregator (e.g., BankBazaar, NerdWallet).

**Step 2 — Application Submission**
Customer fills out an account opening form — digitally (app/web) or physically (branch). Collects personal data: name, address, income, PAN/SSN, etc.

**Step 3 — KYC Verification**
Bank verifies identity and address proof.
- **Documents checked:** Passport, National ID, utility bill, PAN card
- **Methods:** In-person, Video KYC, Aadhaar-based eKYC, biometric verification
- **AML Screening:** Customer screened against sanctions lists (OFAC, UN) and PEP databases

**Step 4 — Credit Assessment** *(for loan products)*
- Bureau check (CIBIL, Experian, Equifax) to pull credit score
- Income verification (salary slips, ITR, bank statements)
- Debt-to-income ratio (DTI) calculated
- Internal scoring model run

**Step 5 — Account Activation**
- Account number generated in the Core Banking System (CBS)
- Welcome kit dispatched (debit card, checkbook, PIN)
- Customer onboarded to mobile/internet banking

---

### Phase 2: Servicing & Transactions

**Step 6 — Day-to-Day Transactions**
Customer deposits, withdraws, transfers, pays bills. Each transaction is processed in real-time or batch through CBS and payment rails (NEFT, RTGS, UPI, SWIFT).

**Step 7 — Statement Generation & Reporting**
Monthly/quarterly account statements generated. Interest credited (savings) or debited (loans) as per schedule.

**Step 8 — Customer Service**
Grievance handling, dispute resolution, fraud reporting — through branch, call center, or app.

---

### Phase 3: Loan Lifecycle *(if applicable)*

**Step 9 — Loan Disbursement**
Post-approval, loan amount credited to account or sent to seller/dealer directly.

**Step 10 — EMI Collection**
Auto-debit mandate (NACH in India, Direct Debit in UK/EU) set up for monthly repayments.

**Step 11 — Loan Closure / Default Management**
- Timely closure: NOC issued, lien removed
- Default: EWS triggered → collections → NPA classification → recovery

---

### Phase 4: Relationship Management & Cross-Sell

**Step 12 — Lifecycle Banking**
Bank uses data analytics to cross-sell products based on life events:
- New job → salary account + credit card
- Marriage → joint account + home loan
- Child born → education savings plan

---

## Real-World Example

### Priya's Home Loan Journey at HDFC Bank

1. **Priya** (28, IT professional, Mumbai) wants to buy a ₹80 lakh apartment
2. She visits HDFC's website → uses the **EMI calculator** → applies online
3. Bank pulls her **CIBIL score** (780 — excellent) and verifies her salary slips showing ₹1.2L/month
4. **Loan-to-Value (LTV)** assessed: Bank will fund 80% = ₹64 lakhs. Priya pays ₹16L as down payment.
5. **Legal & Technical team** verifies the property title and valuation
6. Loan sanctioned at **8.5% p.a. (floating rate)** for 20 years → EMI = ~₹55,600/month
7. A **NACH mandate** is registered for auto-debit from her salary account on the 5th of every month
8. Priya is also offered a **home insurance policy** (bancassurance) — bank earns a distribution fee
9. Over 20 years, Priya pays back ~₹1.33 crore total (₹64L principal + ₹69L interest) — this is the bank's **interest income**

---

## Key Terms

| Term | Meaning |
|---|---|
| **CASA Ratio** | % of deposits in Current + Savings accounts; higher = cheaper funds |
| **KYC** | Know Your Customer — regulatory identity verification process |
| **AML** | Anti-Money Laundering — detecting/preventing illicit fund flows |
| **PEP** | Politically Exposed Person — requires enhanced due diligence |
| **CIBIL / Credit Score** | Creditworthiness score (300–900); higher = better borrower |
| **LTV (Loan-to-Value)** | Loan amount as % of asset value |
| **DTI (Debt-to-Income)** | Monthly debt obligations ÷ gross monthly income |
| **EMI** | Equated Monthly Installment — fixed repayment amount |
| **NPA** | Non-Performing Asset — loan overdue >90 days |
| **NACH** | National Automated Clearing House — auto-debit mandate system |
| **Bancassurance** | Selling insurance products through a bank's distribution network |
| **Net Interest Margin (NIM)** | Lending rate − deposit rate = bank's spread/profit |
| **Core Banking System (CBS)** | Centralized platform managing all accounts and transactions |

---

## Trends & Challenges

### Trends Reshaping Retail Banking

**1. Digital-First Onboarding**
Banks now complete end-to-end account opening in under 10 minutes via Video KYC and Aadhaar OTP. Zero branch visit required. (e.g., Kotak 811, DBS digibank, Monzo, Revolut)

**2. Neobanks & Challenger Banks**
Fully digital banks with no physical branches — lower cost base, better UX. Examples: Revolut, N26, Fi Money, Jupiter. Forcing incumbents to modernize.

**3. Embedded Finance**
Banking becomes invisible — a customer buys a phone on Amazon and gets a loan at checkout, powered by a bank's API in the background.

**4. AI-Powered Credit Scoring**
Traditional bureau scores supplemented with **alternative data** (rental payments, utility bills, social behavior) to underwrite thin-file customers.

**5. Hyper-Personalization**
Banks using ML to offer products in real-time based on spending patterns. *"You spent ₹40,000 on travel last month — here's a travel credit card with 5x rewards."*

**6. BNPL (Buy Now Pay Later)**
Short-term interest-free credit at point of sale — disrupting personal loans and credit cards. Players: Klarna, Afterpay, LazyPay.

### Key Challenges

- Rising NPAs in unsecured lending (personal loans, credit cards) post-COVID
- Cybersecurity & fraud — phishing, SIM swapping, account takeover
- Regulatory compliance costs — KYC refresh, data localization, consumer protection
- Margin compression — competition from fintechs
- Financial inclusion — reaching the unbanked/underbanked profitably

---

## Quick Summary

> **Retail banking** is the mass-market face of banking — serving individuals with deposit, credit, investment, and insurance products through a network of branches, ATMs, and digital channels.

| Pillar | Key Insight |
|---|---|
| Products | Liability (deposits) + Asset (loans) + Fee-based (insurance/MF) |
| Revenue | Net Interest Margin (NIM) + Fee Income |
| Process | KYC → Underwriting → Account/Loan Activation → EMI → Closure |
| Health Metrics | CASA Ratio, NIM, NPA %, Credit Score Distribution |
| Disruption | Neobanks, Embedded Finance, AI Underwriting, BNPL |

> The entire business model rests on **borrowing cheaply (deposits) and lending profitably (loans)** — with compliance, risk management, and customer experience as the operating backbone.

---

*Next: [Module 02 — Corporate & Commercial Banking](./02-corporate-banking.md)*
