# Module 07 — Treasury & Capital Markets Basics

> **Series:** Banking-101 Domain Masterclass
> **Previous Module:** [06 — Core Banking Systems Awareness](./06-core-banking-systems.md)
> **Back to Start:** [README — Module Index](./README.md)

---

## Overview

Treasury & Capital Markets is the **most sophisticated and high-stakes arena in banking** — where banks manage their own money, trade financial instruments, price risk, and connect the financial system to global capital markets.

**Why it matters:**
- Treasury manages the **single most important risk in banking** — the risk that a bank runs out of money or becomes insolvent due to asset-liability mismatches
- Capital markets divisions generate **some of the highest revenues per employee** in all of finance
- Every interest rate on every loan, every FX rate, every bond yield — all determined by capital markets
- The 2008 financial crisis, SVB collapse, LTCM failure — all rooted in **treasury and capital markets failures**

> Think of Treasury as the **CFO function of the bank itself** — managing the bank's own balance sheet, liquidity, funding, and investments. Capital Markets is the **trading and deal-making engine** — connecting issuers of capital with investors who have it.

### Treasury vs Capital Markets — The Distinction

| Dimension | Treasury | Capital Markets |
|---|---|---|
| Focus | Manages the **bank's own** balance sheet | Manages **client** transactions in financial markets |
| Activities | ALM, Liquidity, Funding | Trading, Underwriting, Advisory |
| Orientation | Risk **management** focus | Revenue **generation** focus |
| Nature | Internal function | Client-facing business |
| Reports to | CFO / CRO | Investment Banking / Markets |

### The Treasury Universe

```
                    ┌─────────────────────────┐
                    │     BANK TREASURY        │
          ┌─────────┴──┬──────────┬───────────┴──────────┐
          │            │          │                        │
    ┌─────▼────┐ ┌─────▼───┐ ┌───▼──────┐ ┌─────────────▼──┐
    │   ALM    │ │Liquidity│ │  Invest- │ │    FX &         │
    │(Asset-   │ │  Mgmt   │ │  ment    │ │   Derivatives   │
    │Liability │ │         │ │Portfolio │ │   Management    │
    │  Mgmt)   │ │         │ │(HTM/AFS) │ │                 │
    └──────────┘ └─────────┘ └──────────┘ └─────────────────┘
```

---

## Key Components

### 1. Asset-Liability Management (ALM) — The Heart of Treasury

**What is ALM?**
Managing the **structure, timing, and sensitivity** of a bank's assets (loans, investments) and liabilities (deposits, borrowings) to optimize profitability while controlling interest rate risk and liquidity risk.

**The Fundamental Banking Mismatch:**

```
LIABILITIES (How bank funds itself)    ASSETS (How bank deploys funds)
────────────────────────────────────────────────────────────────────
Savings deposits   → Short-term        Home loans      → 20-year tenor
Current accounts   → Overnight         Infrastructure  → 15-year tenor
3-month FDs        → Short-term        Corporate loans → 5-year tenor
Call money         → 1-day             Government bonds→ 10-year tenor

The bank BORROWS SHORT and LENDS LONG
→ This mismatch is INTENTIONAL (earns the spread)
→ But creates INTEREST RATE RISK and LIQUIDITY RISK
→ ALM's job: manage this mismatch within risk appetite
```

---

#### Net Interest Income (NII) & Net Interest Margin (NIM)

```
NII  = Interest Income (from loans/investments) − Interest Expense (on deposits/borrowings)
NIM  = NII / Average Earning Assets × 100

Example:
₹10,000 Cr income − ₹6,000 Cr expense = ₹4,000 Cr NII
NIM = 4,000 / 1,00,000 = 4%

ALM's goal: MAXIMIZE NIM while CONTROLLING risk
```

---

#### Interest Rate Risk — Two Dimensions

```
Dimension 1 → NII Risk (Short-term)
              How does a 100bps rate rise affect next 12 months' NII?
              More floating-rate loans = NII rises when rates rise
              More fixed-rate loans = NII doesn't benefit from rate rise

Dimension 2 → Economic Value of Equity (EVE) Risk (Long-term)
              How does a rate shock affect the NET PRESENT VALUE
              of all future cash flows on balance sheet?
              Long-duration fixed bonds lose value when rates rise
              (This is EXACTLY what killed SVB)
```

---

#### Repricing Gap Analysis

| Time Bucket | Rate-Sensitive Assets (RSA) | Rate-Sensitive Liabilities (RSL) | GAP (RSA−RSL) |
|---|---|---|---|
| 0–1 month | ₹20,000 Cr | ₹35,000 Cr | −₹15,000 Cr |
| 1–3 months | ₹15,000 Cr | ₹10,000 Cr | +₹5,000 Cr |
| 3–6 months | ₹10,000 Cr | ₹8,000 Cr | +₹2,000 Cr |
| 6–12 months | ₹25,000 Cr | ₹12,000 Cr | +₹13,000 Cr |
| 1–5 years | ₹40,000 Cr | ₹15,000 Cr | +₹25,000 Cr |

> Negative GAP (0–1 month): Liabilities reprice faster than assets. If rates RISE → NII falls in short term (pay more on deposits before earning more on loans).

---

#### ALCO — The Asset-Liability Committee

The bank's senior management committee governing treasury decisions.

**Members:** CFO (Chair), CRO, Head of Treasury, Head of Retail Banking, Head of Corporate Banking, Chief Economist

**ALCO Decisions:**
- Set internal **transfer pricing rates (FTP)**
- Approve interest rate positions and hedging strategies
- Set deposit and lending rates for the month
- Review liquidity position, LCR, NSFR
- Approve investment portfolio strategy
- Monitor ALM limits and exceptions

---

### 2. Liquidity Management

**The Liquidity Spectrum:**

```
Most Liquid ◄────────────────────────────────────────► Least Liquid
Cash &         Government    Corporate    Loans         Illiquid
Central Bank   Bonds (G-Secs) Bonds      (can be       Assets
Reserves (CRR) (SLR)                     securitized)  (Plant, Land)
│────────────────────────────────────────────────────────────────│
     These count as HQLA              These DO NOT count as HQLA
     for LCR purposes                 for LCR purposes
```

**RBI-Mandated Liquidity Buffers (India):**

| Requirement | Full Name | Meaning | Rate |
|---|---|---|---|
| **CRR** | Cash Reserve Ratio | % of deposits kept as cash with RBI — earns no interest | 4% |
| **SLR** | Statutory Liquidity Ratio | % of deposits invested in govt securities | 18% |
| **LCR** | Liquidity Coverage Ratio | HQLA / 30-day stressed outflows ≥ 100% | 100% |

**Funding Sources for Banks:**

| Stable Funding (Cheap, Sticky) | Wholesale Funding (Expensive, Volatile) |
|---|---|
| CASA deposits (cheapest) | Call Money (overnight interbank) |
| Retail FDs | Repo / Reverse Repo with RBI |
| Retail RDs | Certificate of Deposits (CDs) |
| | Commercial Papers (CPs) |
| | Bonds / Debentures |
| | External Commercial Borrowings (ECB) |

**The Liquidity Crisis Playbook:**

```
Normal:   Use CASA + retail FDs for day-to-day funding
Stress:   Draw down HQLA buffer (G-Secs) via repo with RBI
Severe:   RBI Emergency Liquidity Assistance (ELA) / MSF
Crisis:   Government / central bank bailout
```

---

### 3. Investment Portfolio Management

**Three Portfolio Categories (Accounting Treatment):**

| Category | Full Name | Marking | Profit Impact | Typical Holdings |
|---|---|---|---|---|
| **HTM** | Held to Maturity | Amortized cost (no MTM) | Only on sale or impairment | Long-dated G-Secs, SLR bonds |
| **AFS** | Available for Sale | MTM via OCI (equity) | Unrealized gains/losses in equity | Medium-term bonds, corporate bonds |
| **HFT** | Held for Trading | MTM via P&L | Daily MTM hits P&L | Short-term trading positions |

> **SVB's fatal mistake:** Held $80B+ in long-duration bonds classified as **HTM** — no P&L impact until they were forced to sell, at which point $15B in losses crystallized instantly.

**Bond Mathematics — Essentials:**

```
Bond Price and Yield move in OPPOSITE directions:
→ Rates RISE  → Bond prices FALL  (existing bonds less attractive)
→ Rates FALL  → Bond prices RISE  (existing bonds more attractive)

Duration: Sensitivity of bond price to interest rate change
→ Duration of 5 = 1% rate rise → ~5% fall in bond price
→ Higher duration = Higher interest rate risk

Example:
Bank holds ₹10,000 Cr of 10-year G-Secs (Duration ~7)
RBI raises rates by 100bps (1%)
→ Portfolio loses ~7% in value = ₹700 Cr MTM loss
→ If HTM: Hidden. If AFS: Hits equity. If HFT: Hits P&L immediately.
```

---

### 4. Foreign Exchange (FX) Management

**Banks are major participants in the $7.5 trillion/day global FX market.**

**Three Sources of FX Risk:**

| Risk Type | Description |
|---|---|
| **Transaction Risk** | Specific trade/payment in foreign currency |
| **Translation Risk** | Converting foreign subsidiary financials to home currency |
| **Economic Risk** | Long-term competitiveness impact of FX moves |

**FX Products Banks Use & Sell:**

| Product | Description | Use Case |
|---|---|---|
| **Spot FX** | Buy/sell currency at today's rate, settle T+2 | Immediate currency need |
| **Forward Contract** | Lock in exchange rate for future date | Hedge known future payment |
| **FX Swap** | Swap currencies today + reverse at future date | Short-term liquidity in foreign currency |
| **Cross-Currency Swap** | Exchange both principal AND interest in different currencies | Long-term foreign currency funding |
| **FX Options** | Right (not obligation) to buy/sell at a set rate | Hedge with upside participation |
| **NDF** | Non-Deliverable Forward — offshore forward settled in USD | Hedging in restricted currencies |

**USD/INR Forward Pricing:**

```
Forward Rate = Spot Rate × (1 + INR interest rate) / (1 + USD interest rate)
             = 83.50 × (1 + 7%) / (1 + 5.25%)
             = 83.50 × 1.07 / 1.0525
             = 84.89 (6-month forward)

The premium/discount = Interest rate differential between two currencies
Higher interest rate currency ALWAYS trades at a forward discount
```

---

### 5. Capital Markets — Fixed Income, Equity & Derivatives

#### A. Fixed Income / Debt Capital Markets (DCM)

**The Debt Issuance Process:**

```
ISSUER needs capital → Approaches bank's DCM desk
Bank structures the bond: tenor, coupon, rating, covenants
Bank conducts roadshow: presentations to institutional investors
Book building: investors submit bids (size + yield demanded)
Pricing: bank prices the bond based on demand
Allotment: bonds distributed to investors
Listing: bond listed on exchange (BSE/NSE/London Stock Exchange)
Settlement: T+2, bonds delivered, money received by issuer
```

**Indian Debt Market:**

| Instrument | Description |
|---|---|
| **G-Secs** | Government Securities — issued by RBI on behalf of GOI; benchmark for all rates |
| **SDL** | State Development Loans — state government bonds; slightly higher yield than G-Secs |
| **Corporate Bonds** | Rated instruments issued by companies; traded on BSE/NSE/OTC |
| **T-Bills** | 91/182/364 day short-term government paper; issued at discount, redeemed at par |

---

#### B. Equity Capital Markets (ECM)

| Transaction | Description |
|---|---|
| **IPO** | Company's first public offering of shares |
| **FPO** | Follow-on Public Offer — existing listed company raises more equity |
| **QIP** | Qualified Institutional Placement — faster equity raise for listed companies |
| **Rights Issue** | Existing shareholders offered new shares at discount |
| **Block Deal** | Large share sale to institutional investors in a single transaction |
| **OFS** | Offer for Sale — promoters/PE investors sell existing shares via exchange |

**IPO Process — Bank's Role:**

```
Step 1 → BRLM (Book Running Lead Manager) appointed — bank manages the IPO
Step 2 → Due diligence — financial, legal, business verification
Step 3 → DRHP filed with SEBI (Draft Red Herring Prospectus)
Step 4 → SEBI review and observations (45–75 days)
Step 5 → Roadshow — management meets 50+ institutional investors globally
Step 6 → Price band set (e.g., ₹800–850 per share)
Step 7 → Subscription open (3 days) — QIB, NII, Retail categories
Step 8 → Allotment — shares distributed based on subscription
Step 9 → Listing on NSE/BSE — bank earns underwriting fee (1–3% of issue size)
```

---

#### C. Derivatives — Managing & Creating Risk

**The Four Building Blocks:**

```
1. FORWARDS   → Agreement to buy/sell at future date at agreed price
                 Custom, OTC, not exchange-traded, counterparty risk

2. FUTURES    → Standardized forward, exchange-traded, daily settlement
                 NSE/BSE: Nifty futures, currency futures, commodity futures

3. OPTIONS    → RIGHT (not obligation) to buy (Call) or sell (Put)
                 Premium paid upfront
                 Buyer: limited loss, unlimited gain
                 Seller: limited gain, unlimited loss

4. SWAPS      → Exchange of cash flows over time
                 Most common: Interest Rate Swap (IRS) — Fixed ↔ Floating
```

**Interest Rate Swap — The Most Important Derivative in Banking:**

```
SCENARIO:
Bank has given a 5-year FIXED rate loan at 9% to a corporate.
Bank is EXPOSED if floating rates rise (cost of funds rises, income is fixed).

SOLUTION — Enter an IRS:
Bank pays FIXED 7% to swap dealer
Bank receives FLOATING (MIBOR + 50bps) from swap dealer

NET EFFECT:
→ Fixed loan income: 9%
→ Pay fixed in swap: −7%
→ Receive floating in swap: MIBOR + 50bps
→ Net = 2% + floating rate income
→ Bank has effectively converted FIXED exposure to FLOATING ✓
```

**Credit Default Swap (CDS):**

```
Protection Buyer pays regular premium
Protection Seller pays full face value if credit event (default) occurs

Used by: Banks to hedge credit exposure without selling the loan
         Infamously misused in 2008 crisis (AIG wrote CDS on $440B of CDOs)
```

---

### 6. Funds Transfer Pricing (FTP) — The Internal Market

FTP is the mechanism by which Treasury **charges business units** for funds they use and **credits them** for funds they raise.

```
HOW FTP WORKS:

Business Unit RAISES funds              Business Unit USES funds
(Retail branch collects savings         (Corporate banking
 deposit at 4%)                          gives a loan at 9%)
        │                                        │
        ▼                                        ▼
Treasury BUYS funds from retail         Treasury SELLS funds to corporate
at FTP rate (say 5.5%)                  at FTP rate (say 6.5%)
        │                                        │
        ▼                                        ▼
Retail Branch earns:                    Corporate Banking earns:
5.5% − 4% = 1.5% spread                9% − 6.5% = 2.5% spread

Treasury earns:
6.5% − 5.5% = 1% spread (for taking duration/liquidity risk)

Total bank NIM = 1.5% + 2.5% + 1% = 5%
(= Loan rate 9% − Deposit rate 4% = 5%) ✓
```

**Why FTP matters:**
- Makes each business unit's **true profitability visible**
- Prevents branches from wrong pricing (e.g., offering 8% deposit when it hurts the bank)
- Allocates liquidity and interest rate risk **centrally to Treasury**

---

### 7. Stress Testing & Scenario Analysis

**Types of Stress Tests:**

| Type | Description |
|---|---|
| **Sensitivity Analysis** | Change ONE variable: e.g., what if rates rise 200bps? |
| **Scenario Analysis** | Change MULTIPLE variables: e.g., recession — rates rise 150bps + GDP falls 3% + NPA ratio doubles |
| **Reverse Stress Test** | Work backwards: what scenario would BREAK the bank? |
| **Regulatory Stress Test** | RBI/Fed/ECB mandated: specific scenarios applied to all banks |

**Famous Stress Test Scenarios:**
- **COVID-19 shock (2020):** RBI required banks to model 3% GDP contraction
- **Fed's DFAST (2023):** "Severely adverse" — unemployment 10%, GDP −8.75%
- **SVB post-mortem:** Had it run a 300bps rate rise scenario, the crisis would have been visible years earlier

---

## End-to-End Process Flows

### ALCO Monthly Cycle

```
Week 1 — DATA GATHERING
→ Treasury MIS team compiles:
   • Balance sheet composition (product-wise assets/liabilities)
   • Maturity/repricing gap report across all time buckets
   • Investment portfolio MTM and duration
   • LCR / NSFR position
   • FX open position (net USD/GBP/EUR exposure)
   • Cost of funds vs lending yields trend

Week 2 — ANALYSIS & SCENARIO MODELING
→ ALM team runs:
   • NII sensitivity: +100bps / −100bps / +200bps scenarios
   • EVE sensitivity across parallel shifts + twist scenarios
   • Liquidity stress test: 30-day survival horizon
   • Capital adequacy projection (CET1, CRAR)

Week 3 — STRATEGY FORMULATION
→ Treasury proposes:
   • Rate changes (savings rate, FD rates, MCLR)
   • Hedging actions (IRS to fix floating exposure)
   • Investment actions (buy/sell G-Secs, adjust duration)
   • Funding plan (issue CDs, tap bond markets if needed)

Week 4 — ALCO MEETING
→ CFO chairs; all decisions ratified:
   • Rate changes approved → communicated to business
   • Hedging program approved → Treasury executes in markets
   • Regulatory positions reviewed → filed with RBI
   • Minutes documented → sent to Board Risk Committee
```

---

### Bond Trading — Government Securities Desk

```
Step 1 — Morning: Review overnight global cues
         → US Fed commentary, US Treasury yields, USD/INR
         → RBI policy stance, domestic inflation print
         → Liquidity in banking system (RBI surplus/deficit)

Step 2 — Trader sets opening bid-offer quotes:
         → e.g., 10-year benchmark G-Sec: 7.18% / 7.17%

Step 3 — Client order received:
         → Mutual fund wants to buy ₹500 Cr of 10-year G-Sec
         → Trader prices it: 7.17% (bank sells from inventory)

Step 4 — Risk management:
         → Bank's DV01 limit: ₹1 Cr per basis point
         → Current position checked vs limit
         → If near limit → hedge via futures (NSE bond futures)

Step 5 — Trade execution:
         → Trade done on NDS-OM (RBI's trading platform) or OTC
         → Confirmation sent to both parties

Step 6 — Settlement (T+1 for G-Secs):
         → Bonds transferred via CCIL
         → Funds transferred via RTGS
         → Positions updated in Treasury Management System (Murex/Kondor)

Step 7 — End of day:
         → Mark all positions to market (MTM)
         → P&L calculated (realized + unrealized)
         → Risk reports generated (VaR, DV01, duration)
         → Sent to Risk Management for limit monitoring
```

---

### Cross-Currency Swap — Corporate Hedging Deal

```
SCENARIO: Infosys issues $500M bond in USD at 5.5% for 5 years
          But Infosys earns primarily in INR
          → Needs to hedge USD interest payments back to INR

Step 1 → Infosys approaches HDFC Bank's Derivatives desk
Step 2 → HDFC Bank structures a Cross-Currency Swap:
          Infosys PAYS: INR fixed rate (7.2%) to HDFC Bank
          Infosys RECEIVES: USD fixed rate (5.5%) from HDFC Bank

Step 3 → Net effect for Infosys:
          → Bond coupon obligation (5.5% USD) OFFSET by swap receipt
          → Net obligation: Pay 7.2% INR only → natural hedge ✓

Step 4 → At maturity:
          → Infosys pays back $500M principal (received from swap)
          → Infosys receives ₹ equivalent (converted at inception rate)

Step 5 → HDFC Bank's position:
          → Earns structuring fee (~25–50bps on notional)
          → Manages residual USD/INR basis risk via FX market

Step 6 → Regulatory reporting:
          → Swap reported to Trade Repository (CCIL in India)
          → HDFC Bank includes in market risk capital (FRTB framework)
```

---

## Real-World Example

### How RBI's Rate Hike Cycle (2022–23) Played Out Across Bank Treasuries

**The Setup:**
RBI raised the repo rate from **4% to 6.5% in just 11 months** (May 2022 – February 2023) — a cumulative 250bps increase — the most aggressive rate cycle in a decade.

**Impact on Treasury Portfolios:**

```
Banks held massive G-Sec portfolios (SLR requirement = 18% of deposits)
10-year G-Sec yield moved from 6.8% → 7.45% in 12 months
→ Price of ₹10,000 Cr 10-year G-Sec portfolio fell ~4–5%
→ MTM loss = ₹400–500 Cr for a mid-sized bank
```

**Winners vs Losers — HTM vs AFS Classification:**

| Bank Action | Impact |
|---|---|
| **Moved bonds to HTM early** (e.g., SBI) | No P&L/equity hit — HTM not marked to market |
| **Kept bonds in AFS** | OCI (Other Comprehensive Income) hit — equity fell |
| **Kept bonds in HFT** | Direct P&L hit — reported trading losses |

**RBI's Special Dispensation:**
Recognizing the stress, RBI allowed banks to shift **securities from AFS to HTM** in Q1 FY23 — a one-time measure to prevent P&L damage.

**Impact on NIM — The Good Side:**

```
Banks with FLOATING RATE LOAN portfolios BENEFITTED:
→ MCLR reset upward
→ Existing floating rate loans repriced to higher rates
→ NIM EXPANDED for banks with high floating-rate loan books

Banks with FIXED RATE LOAN books:
→ Earning 6.9% fixed while cost of funds rose to 6%+
→ NIM COMPRESSED
```

**ICICI Bank's Treasury Performance:**
- Proactively shifted large portion of bond portfolio to HTM in early 2022
- Maintained high proportion of floating-rate retail loans
- NIM expanded from **3.69% to 4.43%** over the rate cycle
- Reported record profit of **₹31,896 Cr in FY23**

> **The Lesson:** A well-managed Treasury — with proactive ALCO decisions, smart portfolio classification, and disciplined hedging — can turn a rate cycle into a **profit opportunity** rather than a crisis. The difference between SVB (collapsed) and ICICI Bank (record profits) in the same rate cycle was entirely **treasury management quality**.

---

## Key Terms

| Term | Definition |
|---|---|
| **ALM** | Asset-Liability Management — managing balance sheet structure to optimize NIM and control risk |
| **ALCO** | Asset-Liability Committee — bank's senior decision-making body for treasury/balance sheet |
| **NIM** | Net Interest Margin — NII / Average Earning Assets; primary bank profitability metric |
| **NII** | Net Interest Income — interest earned minus interest paid |
| **FTP** | Funds Transfer Pricing — internal pricing of funds between Treasury and business units |
| **Duration** | Sensitivity of bond price to interest rate changes |
| **DV01** | Dollar/Rupee Value of 1 basis point — portfolio value change per 1bp rate move |
| **HTM** | Held to Maturity — bonds held at cost; no MTM impact until sale |
| **AFS** | Available for Sale — bonds marked to market through equity (OCI) |
| **HFT** | Held for Trading — bonds marked to market daily through P&L |
| **MTM** | Mark to Market — revaluing positions at current market prices |
| **VaR** | Value at Risk — maximum expected loss within confidence interval |
| **HQLA** | High Quality Liquid Assets — assets counting toward LCR buffer |
| **CRR** | Cash Reserve Ratio — % of deposits mandatorily held as cash with RBI |
| **SLR** | Statutory Liquidity Ratio — % of deposits invested in govt securities |
| **Repo Rate** | Rate at which banks borrow from RBI overnight against G-Sec collateral |
| **Reverse Repo** | Rate at which banks park surplus funds with RBI overnight |
| **MSF** | Marginal Standing Facility — emergency overnight borrowing from RBI at penal rate |
| **G-Sec** | Government Security — sovereign bond issued by central government via RBI |
| **MCLR** | Marginal Cost of Funds based Lending Rate — benchmark for floating rate loans |
| **IRS** | Interest Rate Swap — exchange of fixed and floating interest cash flows |
| **CDS** | Credit Default Swap — insurance against borrower default |
| **NDF** | Non-Deliverable Forward — offshore FX forward settled in USD |
| **EVE** | Economic Value of Equity — NPV of all assets minus NPV of all liabilities |
| **Basis Risk** | Risk that two related rates (e.g., LIBOR vs MIBOR) move differently |
| **Yield Curve** | Graph of bond yields across all maturities — normal, inverted, flat |
| **CCIL** | Clearing Corporation of India — settles G-Sec, FX, and derivatives trades |
| **NDS-OM** | Negotiated Dealing System — RBI's electronic platform for G-Sec trading |
| **Murex / Kondor** | Leading treasury management systems for trading book management |
| **BRLM** | Book Running Lead Manager — bank managing an IPO or bond issuance |

---

## Trends & Challenges (2024–2026)

### Trends Reshaping Treasury & Capital Markets

**1. The End of LIBOR — SOFR & New Benchmarks**
LIBOR permanently discontinued June 2023 after the rate-rigging scandal. Replaced by:
- **SOFR** (Secured Overnight Financing Rate) — USA
- **SONIA** — UK
- **€STR** — Europe
- **MIFOR → MIOIS** — India transition

Trillions of dollars of contracts had to be **renegotiated and repriced**.

**2. FRTB — The Market Risk Capital Revolution**
- Moving from **VaR to Expected Shortfall (ES)** — better captures tail risk
- Stricter boundary between **Trading Book and Banking Book**
- Banks spending $500M+ on FRTB implementation programs
- India: RBI implementing FRTB from April 2025

**3. AI & ML in Trading & Treasury**
- **Algorithmic trading** — 70%+ of G-Sec trades in India now algo-driven
- **ML for yield curve prediction** — forecasting rate moves
- **GenAI for treasury operations** — automated regulatory report drafting
- **NLP parsing market news** in real-time to inform trading positions

**4. Digital Bond Issuance & Tokenized Securities**
- HDFC Bank, NTPC issued blockchain-based bonds in India
- European Investment Bank issued first digital bond on Ethereum (€100M, 2021)
- **Tokenized G-Secs** — RBI exploring tokenized government securities on CBDC rails
- Settlement compressing from T+2 to **T+0 or instantaneous** via DLT

**5. Climate Risk in Treasury**
- **Green Bond market** — $500B+ issuance annually globally
- Banks structuring **Sustainability-Linked Bonds (SLBs)** — coupon rises if ESG targets missed
- Treasury teams managing **stranded asset risk** in investment portfolios

**6. CBDC Impact on Treasury**
- Retail CBDC success → Bank deposits could migrate → **disintermediates bank funding**
- Banks modeling CBDC scenarios in **liquidity stress tests**
- RBI's e-Rupee wholesale CBDC enabling **instant interbank settlement**

**7. Real-Time Treasury**
- Traditionally operated on T+1 data — seeing yesterday's positions today
- **Real-time treasury dashboards** — live balance sheet, live LCR, live FX position
- **Intraday liquidity monitoring** now a regulatory expectation (Basel III)

### Key Challenges

- **Yield curve inversion** — short rates above long rates compresses NIM
- **Geopolitical risk** — Russia-Ukraine, Middle East tensions causing FX volatility
- **Regulatory capital inflation** — FRTB + Basel IV output floor increasing market risk RWA
- **Talent gap** — need for quants + technology + regulatory knowledge simultaneously
- **Model risk** — VaR models consistently underestimate tail risk in genuine crises
- **Concentration in government securities** — Indian banks hold 28%+ of assets in G-Secs → massive interest rate risk

---

## Quick Summary

> **Treasury & Capital Markets** is where the bank manages its **own money and risk** (treasury) while simultaneously **facilitating capital flows** for clients and the broader economy (capital markets) — operating at the intersection of finance, mathematics, regulation, and market intuition.

| Function | Core Purpose | Key Metric |
|---|---|---|
| **ALM** | Manage interest rate & liquidity risk on balance sheet | NIM, EVE sensitivity, Gap report |
| **Liquidity Mgmt** | Ensure bank always meets cash obligations | LCR, NSFR, CRR, SLR |
| **Investment Portfolio** | Deploy surplus funds in bonds/securities | Portfolio yield, duration, MTM |
| **FX Management** | Manage currency risk on own + client positions | Open FX position, VaR |
| **FTP** | Internal pricing of funds across business units | FTP curve, business unit NIM |
| **Fixed Income / DCM** | Help issuers raise debt capital; trade bonds | Deal volume, spread earned |
| **Derivatives** | Hedge and create risk positions using swaps/options | DV01, notional, P&L |
| **Capital Markets** | IPOs, bonds, block deals — connect issuers & investors | Fee income, deal count |

**The three golden rules of Treasury:**
1. **Never run out of cash** — liquidity is existential
2. **Never take more interest rate risk than you can absorb** — duration kills
3. **Always know your position in real-time** — surprises in treasury are always bad surprises

---

*Previous: [Module 06 — Core Banking Systems Awareness](./06-core-banking-systems.md)*
*Back to Index: [README — Module Index](./README.md)*

---

## 🎓 You've completed the Banking-101 Masterclass!

**Full Coverage:**
- ✅ Module 01 — Retail Banking Products & Processes
- ✅ Module 02 — Corporate & Commercial Banking
- ✅ Module 03 — Payments & Transaction Banking
- ✅ Module 04 — Risk, Compliance & Regulatory Landscape
- ✅ Module 05 — Digital Banking & FinTech Trends
- ✅ Module 06 — Core Banking Systems Awareness
- ✅ Module 07 — Treasury & Capital Markets Basics
