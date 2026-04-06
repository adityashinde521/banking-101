# Module 03 — Payments & Transaction Banking

> **Series:** Banking-101 Domain Masterclass
> **Previous Module:** [02 — Corporate & Commercial Banking](./02-corporate-banking.md)
> **Next Module:** [04 — Risk, Compliance & Regulatory Landscape](./04-risk-compliance-regulatory.md)

---

## Overview

Payments & Transaction Banking is the **plumbing of the financial system** — the infrastructure that moves money between individuals, businesses, banks, and governments, domestically and across borders.

**Why it matters:**
- Every second, **millions of transactions** flow through payment systems globally
- It underpins **all of commerce** — from a ₹10 chai payment via UPI to a $500M interbank wire
- For banks, transaction banking is a **sticky, fee-generating, low-credit-risk** business
- It is the **most rapidly innovating** area in banking — UPI, ISO 20022, CBDCs, real-time payments are all transforming this space

> Think of payments as the **circulatory system** of the economy. When it works, nobody notices. When it fails, the entire economy feels it.

### The Payments Ecosystem — 4 Layers

```
Layer 1 — Infrastructure  →  Central Bank systems, SWIFT, clearing houses
Layer 2 — Bank Rails      →  NEFT, RTGS, IMPS, CHAPS, Fedwire, SEPA
Layer 3 — Networks        →  Visa, Mastercard, RuPay, UPI
Layer 4 — User Interface  →  Apps, POS terminals, payment gateways, wallets
```

---

## Key Components

### 1. Domestic Payment Systems

#### India's Payment Rails

| System | Full Form | Speed | Limit | Best For |
|---|---|---|---|---|
| **NEFT** | National Electronic Funds Transfer | Batched (every 30 min) | No upper limit | Routine transfers |
| **RTGS** | Real Time Gross Settlement | Real-time (instant) | Min ₹2 lakh | Large value, time-critical |
| **IMPS** | Immediate Payment Service | 24x7 instant | ₹5 lakh | Instant retail transfers |
| **UPI** | Unified Payments Interface | Instant, 24x7 | ₹1–2 lakh | P2P, P2M, everyday payments |
| **NACH** | National Automated Clearing House | Batch (T+1) | Configured | Mandates, EMI, salary |
| **CTS** | Cheque Truncation System | T+1 | No limit | Cheque clearing |

#### Global Equivalents

| Country/Region | System | Type |
|---|---|---|
| USA | Fedwire / ACH / RTP | RTGS / Batch / Real-time |
| UK | CHAPS / Faster Payments | RTGS / Real-time |
| Europe | TARGET2 / SEPA | RTGS / Batch |
| Global | SWIFT | Messaging network (not settlement) |

---

### 2. Cross-Border / International Payments

**SWIFT (Society for Worldwide Interbank Financial Telecommunication)**
- Not a payment system — it's a **secure messaging network** connecting 11,000+ banks globally
- Banks send **MT messages** (e.g., MT103 = customer payment, MT202 = bank-to-bank transfer)
- Moving to **ISO 20022** standard (richer data, better reconciliation)
- **Correspondent Banking:** When two banks have no direct relationship, they use intermediary banks — causing delays and fees

**How a SWIFT payment works:**
```
Sender (India) → Sender's Bank → Correspondent Bank (USA) →
Beneficiary Bank (USA) → Receiver
Each hop = delay + fee
```

**Emerging Alternatives:**
- **RippleNet** — blockchain-based cross-border rails
- **Wise (formerly TransferWise)** — peer matching across countries
- **UPI Global** — India's UPI linking with Singapore's PayNow, UAE AANI

---

### 3. Card Payments Ecosystem

```
Cardholder → Merchant → Acquiring Bank → Card Network (Visa/MC/RuPay)
→ Issuing Bank → Authorization → Settlement
```

**Key Players:**

| Role | Who | Function |
|---|---|---|
| **Issuer** | Customer's bank | Issues the card, extends credit, bears fraud risk |
| **Acquirer** | Merchant's bank | Processes card transactions for merchants |
| **Card Network** | Visa, Mastercard, RuPay | Sets rules, routes transactions, owns the rails |
| **Payment Gateway** | Razorpay, PayU, Stripe | Connects merchant's website to the card network |
| **POS Terminal** | Verifone, Ingenico | Physical device at merchant location |

> **Interchange Fee:** The fee the acquirer pays to the issuer (~1.5–2% of transaction). This is why merchants dislike card payments.

---

### 4. Digital Wallets & UPI

**UPI Architecture (India's crown jewel):**
- Built on **IMPS rails** by NPCI (National Payments Corporation of India)
- Uses **VPA (Virtual Payment Address)** — e.g., priya@okicici
- Supports **P2P**, **P2M**, collect requests, mandates
- Processes **10+ billion transactions/month** — world's largest real-time payment system

**Wallets:** Paytm, PhonePe, Google Pay — these sit **on top of UPI** and use it as their backbone.

---

### 5. Transaction Banking (Corporate Side)

**Cash Management Services (CMS):**
- **Collections:** Bulk inward payment processing for corporates
- **Payments:** Payroll, vendor payments, tax payments — bulk outward
- **Liquidity Management:** Cash pooling, notional pooling, sweeping
- **Reconciliation:** Matching payments to invoices automatically

---

## End-to-End Process Flow — The 4 Stages of Every Payment

### Stage 1 — INITIATION

**Step 1 — Payment Instruction Created**
- Customer enters beneficiary details + amount on app/netbanking/POS
- Authentication happens: PIN, OTP, biometric, CVV

**Step 2 — Validation**
- Bank checks: sufficient balance, account active, daily limits, valid beneficiary
- **Fraud scoring** runs in real-time (ML model checks for unusual behavior)

---

### Stage 2 — AUTHORIZATION

**Step 3 — Authorization Request**
- For cards: Issuing bank authorizes in **< 2 seconds**
- For UPI: NPCI routes to payer's bank → bank checks balance → approves
- For RTGS/NEFT: Bank prepares the payment message

**Step 4 — Hold / Reservation**
- Funds **reserved** (not yet debited) until settlement
- Merchant receives **authorization code**

---

### Stage 3 — CLEARING

**Step 5 — Transaction Aggregation**
- All transactions aggregated by the **clearing house** (NPCI, Visa, ACH operator)
- Netting: Bank A owes Bank B ₹100Cr, Bank B owes Bank A ₹80Cr → net = ₹20Cr owed by A
- **Gross Settlement (RTGS):** Each transaction settled individually
- **Net Settlement (NEFT/ACH):** Batched and net positions settled at intervals

**Step 6 — Clearing File Exchange**
- Banks exchange clearing files; disputes flagged

---

### Stage 4 — SETTLEMENT

**Step 7 — Final Settlement**
- Net positions settled via **Central Bank accounts** (RBI, Federal Reserve, ECB)
- Money moves between banks' **nostro/vostro accounts** at the central bank
- **Settlement finality** = point at which payment is irrevocable

**Step 8 — Credit to Beneficiary**
- Beneficiary's account credited
- Sender's account debited
- Transaction reflects in statements

---

### Cross-Border Payment Flow (SWIFT)

```
Step 1: Indian company instructs SBI to pay $1M to US supplier
Step 2: SBI sends SWIFT MT103 message to correspondent bank (e.g., Citibank NY)
Step 3: Citibank NY debits SBI's nostro account
Step 4: Citibank NY sends payment to supplier's bank (e.g., JP Morgan)
Step 5: JP Morgan credits the supplier's account
Step 6: Confirmations sent back via SWIFT MT199/MT910
Timeline: 1–5 business days | Cost: $25–50 in fees + FX spread
```

---

### Card Payment Flow (E-commerce)

```
Step 1: Customer enters card details on Amazon checkout
Step 2: Payment Gateway (Razorpay) encrypts and sends to Card Network (Visa)
Step 3: Visa routes to Issuing Bank (HDFC) for authorization
Step 4: HDFC checks: credit limit OK, fraud score OK → sends APPROVAL
Step 5: Razorpay receives approval → Amazon confirms order
Step 6: End of day: Acquiring bank (Axis) collects settlement from Visa
Step 7: Axis credits Amazon's account (minus interchange fee)
Step 8: HDFC bills customer on monthly credit card statement
Total authorization time: < 3 seconds
```

---

## Real-World Example

### How PhonePe Processes 500 Million UPI Transactions a Month

**The Setup:**
PhonePe is a Payment Service Provider (PSP) — no banking license but partners with **Yes Bank** (and others) as its backend bank on the UPI network.

**When you pay ₹500 at a Zomato restaurant via PhonePe:**

| Step | What Happens | Time |
|---|---|---|
| Scan QR code | PhonePe app reads Zomato's VPA | 0s |
| Enter UPI PIN | PIN encrypted on-device, never sent to PhonePe | 2s |
| PhonePe → NPCI | Payment request routed via UPI switch | <1s |
| NPCI → Your Bank | Debit request sent to your bank (ICICI) | <1s |
| ICICI validates | Checks balance, PIN hash, fraud score | <1s |
| ICICI → NPCI | Success response | <1s |
| NPCI → Zomato's Bank | Credit instruction sent | <1s |
| Zomato credited | Money moves | <1s |
| Notifications sent | Success SMS/notification to both | 1s |
| **Total time** | **End-to-end** | **~3 seconds** |

**Revenue model:**
- UPI P2P: **Zero fee** (mandated by government)
- UPI P2M (merchant): **MDR = 0%** for small merchants (RBI waived it)
- PhonePe earns from: float income, financial products cross-sell, advertising, insurance/MF distribution

---

## Key Terms

| Term | Definition |
|---|---|
| **RTGS** | Real Time Gross Settlement — each transaction settled individually in real-time |
| **NEFT** | Batched payment system; net positions settled at intervals |
| **IMPS** | Instant 24x7 interbank transfer; backbone of UPI |
| **UPI** | India's real-time payment interface using VPAs |
| **SWIFT** | Global secure messaging network for interbank communication |
| **MT103** | SWIFT message type for single customer credit transfer |
| **ISO 20022** | New global payment messaging standard — richer, structured data |
| **Clearing** | Process of calculating net obligations between banks before settlement |
| **Settlement** | Actual transfer of funds between banks to discharge obligations |
| **Nostro Account** | "Our account held with you" — bank's account in a foreign bank |
| **Vostro Account** | "Your account held with us" — foreign bank's account in our bank |
| **Correspondent Banking** | Using a third bank as intermediary for cross-border payments |
| **MDR** | Merchant Discount Rate — fee charged to merchant for card/UPI acceptance |
| **Interchange** | Fee paid from acquirer to issuer for each card transaction |
| **PSP** | Payment Service Provider — facilitates payments without being a bank |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **NPCI** | National Payments Corporation of India — operates UPI, NEFT, IMPS, RuPay |
| **Tokenization** | Replacing card details with a secure token to prevent fraud |
| **Float** | Money held temporarily between debit and credit |
| **Chargeback** | Customer disputes a card transaction; issuer reverses the charge |

---

## Trends & Challenges

### Trends Reshaping Payments

**1. Real-Time Payments Going Global**
India's UPI, UK's Faster Payments, EU's SEPA Instant, Brazil's PIX, USA's FedNow (launched 2023) — every major economy now has or is building real-time rails.

**2. ISO 20022 Migration**
SWIFT migrating all cross-border payments to ISO 20022. Richer data fields → better fraud detection, regulatory reporting, reconciliation. Massive IT transformation for every bank.

**3. UPI Goes Global**
UPI now accepted in Singapore, UAE, France, UK, Mauritius, Nepal, Bhutan. NPCI International managing global UPI rollout.

**4. Central Bank Digital Currencies (CBDCs)**
130+ countries exploring CBDCs. India's **e-Rupee (Digital Rupee)** pilot running since 2022. Could disintermediate banks from the payment chain.

**5. A2A (Account-to-Account) Payments Disrupting Cards**
Open Banking enables paying directly from bank account without cards. Merchants love it — zero MDR, instant settlement. Threatens Visa/Mastercard's revenue model.

**6. Embedded Payments**
Payments disappearing into the background — Uber charges automatically, Amazon Go has no checkout. Powered by tokenized credentials and biometrics.

**7. Cross-Border Innovation**
- Ripple XRP, Stellar — blockchain settlement layers
- Project mBridge — multi-CBDC platform (China, UAE, HK, Thailand)
- Wise, Airwallex — disrupting traditional correspondent banking

### Key Challenges

- **Fraud & Cybercrime** — real-time payments = real-time fraud; no reversal window
- **Interoperability** — different real-time systems don't easily communicate
- **AML compliance** — screening 10B UPI transactions for money laundering is computationally massive
- **Regulatory fragmentation** — different rules in every country for cross-border payments

---

## Quick Summary

> **Payments & Transaction Banking** is the infrastructure layer that moves money — from a ₹10 UPI payment to a $500M SWIFT wire — through a precisely choreographed sequence of initiation, authorization, clearing, and settlement.

| Pillar | Key Insight |
|---|---|
| Domestic Rails | RTGS (large/real-time), NEFT (batch), IMPS/UPI (instant retail) |
| Cross-Border | SWIFT messaging + correspondent banking; slow & expensive; being disrupted |
| Card Ecosystem | Issuer + Acquirer + Network + Gateway; interchange is the revenue engine |
| UPI | World's largest real-time payment system; free, instant, interoperable |
| Corporate | CMS — collections, payments, liquidity management for businesses |
| Revenue | MDR, interchange, float income, forex spread, transaction fees |
| Disruption | ISO 20022, CBDCs, A2A payments, UPI Global, embedded payments |

> **Speed, Security, and Cost** — you can optimize two, but all three simultaneously is the holy grail that the industry is still chasing.

---

*Previous: [Module 02 — Corporate & Commercial Banking](./02-corporate-banking.md)*
*Next: [Module 04 — Risk, Compliance & Regulatory Landscape](./04-risk-compliance-regulatory.md)*
