# Module 06 — Core Banking Systems Awareness

> **Series:** Banking-101 Domain Masterclass
> **Previous Module:** [05 — Digital Banking & FinTech Trends](./05-digital-banking-fintech.md)
> **Next Module:** [07 — Treasury & Capital Markets Basics](./07-treasury-capital-markets.md)

---

## Overview

A **Core Banking System (CBS)** is the central nervous system of a bank — the software platform that processes all banking transactions, maintains customer accounts, and connects every channel (branch, ATM, mobile, internet) to a single, unified, real-time ledger.

**Why it matters:**
- Every single banking product, transaction, and customer interaction ultimately **touches the core banking system**
- CBS is why you can withdraw money from **any ATM** and see your balance update instantly
- Legacy CBS is the **#1 technology challenge** for incumbent banks — billion-dollar modernization programs are underway globally
- For consultants, architects, and banking technologists — **CBS awareness is non-negotiable**

> Think of CBS as the **engine room of a bank** — customers never see it, but without it, nothing works. Every digital innovation (UPI, neobank, open banking API) ultimately reads from and writes to the core.

### The Core Banking Evolution

```
1960s–1980s → Mainframe batch processing
              (overnight runs, next-day balance updates)

1980s–2000s → Distributed CBS (Finacle, Flexcube born)
              (real-time processing, branch connectivity)

2000s–2015  → Multi-channel CBS
              (ATM, internet banking, mobile connected to same core)

2015–2023   → Cloud-native & API-first cores
              (Thought Machine, Mambu, 10x Banking)

2023+       → AI-augmented, composable banking platforms
              (modular, event-driven, microservices architecture)
```

---

## Key Components

### 1. What a Core Banking System Does

**Five Core Functions:**

```
┌─────────────────────────────────────────────────────┐
│                 CORE BANKING SYSTEM                  │
├─────────────────┬───────────────────┬───────────────┤
│  Account Mgmt   │  Transaction Proc │  Customer Mgmt│
│  ─────────────  │  ───────────────  │  ───────────  │
│  Open accounts  │  Debit/credit     │  CIF (master  │
│  Calculate int  │  Real-time posting│  customer rec)│
│  Maintain ledger│  Batch processing │  KYC data     │
│  FD/RD/Loan     │  Reconciliation   │  Relationships│
├─────────────────┼───────────────────┼───────────────┤
│  Product Catalog│  GL (General      │  Reporting &  │
│  ─────────────  │  Ledger)          │  Compliance   │
│  Product rules  │  ───────────────  │  ───────────  │
│  Interest rates │  Financial        │  Regulatory   │
│  Fee structures │  accounting       │  reports      │
│  Limits, tenor  │  P&L, Balance     │  Audit trails │
│                 │  Sheet feeds      │  MIS dashboards│
└─────────────────┴───────────────────┴───────────────┘
```

---

### 2. Major CBS Vendors & Platforms

#### Global Tier-1 CBS Vendors

| Vendor | Product | Key Markets | Architecture |
|---|---|---|---|
| **Infosys Finacle** | Finacle | India, Middle East, Africa, Europe | Modular, cloud-ready |
| **Oracle FLEXCUBE** | FLEXCUBE Universal Banking | Global — 600+ banks | Comprehensive suite |
| **Temenos** | Temenos Transact (T24) | Europe, Africa, Asia | Cloud-native available |
| **FIS** | FIS Modern Banking Platform | USA, Global | Full-service |
| **Finastra** | Fusion Temenos / Fusion Essence | Global | Modular |
| **TCS BaNCS** | BaNCS | India, Global | Event-driven |
| **SAP Banking** | SAP S/4HANA Banking | Large enterprises | ERP-integrated |

#### New-Generation Cloud-Native Cores

| Vendor | Product | Key Differentiator | Clients |
|---|---|---|---|
| **Thought Machine** | Vault Core | 100% cloud-native, Smart Contracts for products | JPMorgan, Lloyds, SEB |
| **Mambu** | Mambu | SaaS, composable, API-first | N26, Santander, ABN AMRO |
| **10x Banking** | SuperCore | Real-time, cloud-native, event-driven | JP Morgan UK (Chase) |
| **Nymbus** | Nymbus Core | US community banks going digital | Multiple US credit unions |
| **Leveris** | Leveris Core | European digital banks | Several EU banks |

**India-Specific:**
- **Finacle** (Infosys) — dominant in India; SBI, Canara, Union Bank, Yes Bank
- **BaNCS** (TCS) — Axis Bank, Kotak, several cooperative banks
- **iGTB** (Intellect Design Arena) — corporate/transaction banking focus

---

### 3. CBS Architecture — Traditional vs Modern

#### Traditional Monolithic Architecture

```
                    ┌─────────────────────┐
                    │   PRESENTATION LAYER │
                    │  Branch | ATM | Web  │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   MIDDLEWARE / ESB   │
                    │  (Integration Bus)   │
                    └──────────┬──────────┘
                               │
          ┌────────────────────▼─────────────────────┐
          │              CORE BANKING ENGINE           │
          │  ┌──────────┐ ┌──────────┐ ┌──────────┐  │
          │  │ Deposits  │ │  Loans   │ │  Trade   │  │
          │  │  Module   │ │  Module  │ │ Finance  │  │
          │  └──────────┘ └──────────┘ └──────────┘  │
          │  ┌──────────┐ ┌──────────┐ ┌──────────┐  │
          │  │ Payments  │ │GL/Finance│ │ Customer │  │
          │  │  Module   │ │  Module  │ │   360°   │  │
          │  └──────────┘ └──────────┘ └──────────┘  │
          └────────────────────┬─────────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │      DATABASE        │
                    │  Oracle / DB2 /      │
                    │  PostgreSQL          │
                    └─────────────────────┘
```

**Problems with monolithic architecture:**
- All modules tightly coupled — changing one breaks others
- Scaling requires scaling the **entire system** (expensive)
- Deployment cycles: months, not days
- Runs on expensive on-premise servers / mainframes
- Batch processing at night → real-time reporting gaps

---

#### Modern Microservices / Cloud-Native Architecture

```
         ┌────────────────────────────────────────────┐
         │           API GATEWAY / OPEN APIs           │
         │    Mobile | Web | Partner | Third-Party     │
         └─────────────────┬──────────────────────────┘
                           │
         ┌─────────────────▼──────────────────────────┐
         │           EVENT STREAMING LAYER              │
         │         (Apache Kafka / Event Bus)           │
         └──┬────────┬────────┬────────┬───────────────┘
            │        │        │        │
     ┌──────▼─┐ ┌────▼──┐ ┌──▼────┐ ┌─▼──────┐
     │Account │ │Loans  │ │Paymts │ │Customer│  ← Microservices
     │Service │ │Service│ │Service│ │Service │    (independent,
     └────────┘ └───────┘ └───────┘ └────────┘     deployable)
            │        │        │        │
         ┌──▼────────▼────────▼────────▼──────┐
         │         CLOUD INFRASTRUCTURE         │
         │     AWS / Azure / GCP / Private      │
         └──────────────────────────────────────┘
```

**Benefits of microservices:**
- Each service deploys independently — faster releases
- Scale only the services under load
- Technology flexibility — each service can use different language/database
- Resilience — one service failing doesn't bring down the whole bank
- **Continuous deployment** — Monzo deploys 60+ times a day vs legacy banks deploying quarterly

---

### 4. Surrounding Systems Ecosystem

CBS doesn't operate alone — it's connected to a constellation of surrounding systems:

| System | Purpose | Common Vendors |
|---|---|---|
| **CRM** | Customer Relationship Management | Salesforce, Microsoft Dynamics |
| **AML / Compliance** | Transaction monitoring, KYC | NICE Actimize, Oracle FCCM, SAS |
| **Payment Hub** | Payment processing & routing | Finastra, Volante, ACI |
| **Treasury / TMS** | Trading, ALM, FX management | Murex, Finastra Kondor, Calypso |
| **Data Warehouse** | Analytics, MIS, reporting | Snowflake, Teradata, AWS Redshift |
| **GL / Finance** | General ledger, accounting | Oracle Financials, SAP |
| **Loan Origination (LOS)** | Digital loan application processing | Newgen, Nucleus Software |
| **Collateral Management** | Tracking & managing security | FIS, Broadridge |
| **Document Management** | Storing contracts, KYC docs | OpenText, Newgen |
| **Fraud Detection** | Real-time fraud scoring | FICO Falcon, Feedzai, Featurespace |

---

### 5. The Legacy Modernization Challenge

**The core paradox:**
> Banks run on **40-year-old COBOL mainframe code** — processing $3 trillion daily — while simultaneously trying to become digital-first tech companies.

**Why legacy is a problem:**

| Issue | Impact |
|---|---|
| **COBOL shortage** | Avg age of COBOL programmers: 60+; dying skill set |
| **Batch processing** | Overnight batch runs → real-time data gaps |
| **Tight coupling** | Changing one product rule can break 50 others |
| **No APIs** | Cannot connect to modern digital channels easily |
| **High cost** | IBM mainframe licensing: $10M–$100M+ per year |
| **Slow innovation** | New product launch: 18 months vs 2 weeks on modern cores |
| **Compliance risk** | Aging code = higher operational risk, harder to audit |

**Real scale of the problem:**
- **95% of ATM transactions** still run on COBOL
- **$3 trillion** in daily commerce touches COBOL code
- US banks alone run **800 million lines** of COBOL code
- **TSB Bank (UK) migration failure (2018):** 1.9 million customers locked out, CEO resigned, £330M loss

---

### 6. Core Banking Modernization Strategies

| Strategy | Description | Risk / Reward |
|---|---|---|
| **Big Bang Replacement** | Rip out old CBS entirely, replace with new platform | High risk, high reward |
| **Strangler Fig Pattern** | Gradually replace CBS functionality piece by piece; legacy becomes thinner over time | Lower risk, longer timeline (5–10 years) |
| **Two-Speed Architecture** | Keep legacy CBS for existing customers; build new cloud-native core for new products | Quick parallel start; migration eventually |
| **Cloud Lift & Shift** | Move existing CBS to cloud without re-architecture | Quick win, limited long-term benefit |
| **Composable Banking** | CBS becomes modular best-of-breed services assembled via APIs | Future state; where industry is heading |

**Examples:**
- **Big Bang:** Commonwealth Bank of Australia → SAP (7 years, $1B+)
- **Strangler Fig:** BBVA, Goldman Sachs (Marcus)
- **Two-Speed:** ING (with Mambu), Santander (Openbank)

---

## End-to-End Process Flows

### How a UPI Transaction Flows Through CBS

```
Step 1 — You initiate ₹5,000 UPI transfer on PhonePe app
         ↓
Step 2 — PhonePe app → Your bank's UPI API layer
         (Authentication: PIN verified on-device)
         ↓
Step 3 — Bank's API Gateway → Payment Hub / Switch
         (Routes payment instruction)
         ↓
Step 4 — Payment Hub → NPCI UPI Switch (via IMPS rails)
         (Payment instruction transmitted in ISO 8583 message format)
         ↓
Step 5 — NPCI routes to Beneficiary Bank's UPI endpoint
         ↓
Step 6 — Beneficiary Bank validates account → sends SUCCESS
         ↓
Step 7 — NPCI sends success response to your bank
         ↓
Step 8 — YOUR BANK's Core Banking System:
         • Debit ₹5,000 from your account (real-time posting)
         • Update General Ledger (accounting entries)
         • Generate transaction reference number
         • Update account balance in real-time
         ↓
Step 9 — BENEFICIARY BANK's Core Banking System:
         • Credit ₹5,000 to beneficiary account
         • Update their GL
         • Trigger SMS/notification
         ↓
Step 10 — Both customers receive instant notifications
          Total time: ~3 seconds
          End-of-day: NPCI sends net settlement file →
          RBI settles inter-bank positions via RTGS
```

---

### New Product Launch in CBS — Term Deposit

```
Step 1 — Business team defines product parameters:
         → Tenure: 12 months | Rate: 7.5% p.a. | Min: ₹10,000
         → Premature withdrawal: penalty 1%
         → Interest: Quarterly compounding | TDS: 10%

Step 2 — Product configured in CBS Product Catalog:
         → Rule engine updated with all parameters
         → Interest calculation engine updated
         → GL account codes mapped

Step 3 — Channel team connects product to:
         → Mobile app (customer-facing UI)
         → Branch teller system
         → Internet banking

Step 4 — UAT (User Acceptance Testing):
         → Test 50+ scenarios: opening, interest calculation,
           premature closure, auto-renewal, TDS deduction

Step 5 — Compliance sign-off:
         → Ensure RBI guidelines on FD rates followed
         → FATCA/CRS reporting mapped correctly

Step 6 — Production deployment:
         → Legacy CBS: 6–18 months
         → Modern CBS (Mambu/Thought Machine): 2–4 weeks

Step 7 — Monitoring post-launch:
         → Interest posting accuracy checked daily
         → GL reconciliation automated
         → Exception reports reviewed
```

---

## Real-World Example

### JP Morgan Chase Builds a New Core — The 10x Banking Story

**The Problem:**
JP Morgan's UK digital bank **Chase** (launched 2021) needed a green-field, cloud-native core — they could not build on JP Morgan's legacy US infrastructure for a digital-first UK challenger bank.

**The Decision:**
JP Morgan selected **10x Banking's SuperCore** — a cloud-native, real-time core banking platform built on AWS.

**Why 10x Banking?**
- **100% real-time** — no batch processing, every transaction instant
- **Event-driven architecture** — every account event published as an event stream
- **API-first** — every function accessible via REST API
- **Cloud-native** — runs entirely on AWS; scales automatically during peak
- **Product configurability** — new savings product can be launched in days, not months

**What JP Morgan Chase UK achieved:**
- Launched current accounts, savings, and debit cards in **months**
- 1% cashback on all debit card spending — instantly configured in product engine
- Real-time balance updates, instant notifications, round-up savings features
- **1 million customers** in first year with zero branch network
- Entire bank runs on **50 engineers**

**The contrast with legacy:**
- JP Morgan's US core processes $10 trillion/day on a 40-year-old platform
- Annual technology budget: **$15 billion** — largest in banking
- Despite this, full US CBS replacement is still a decade away

> **Key lesson:** It is **easier to build green-field than transform legacy.** This is why new digital banks consistently out-innovate incumbents — they start with a clean slate.

---

## Key Terms

| Term | Definition |
|---|---|
| **CBS / Core Banking System** | Centralized software managing all bank accounts, transactions, and products in real-time |
| **CIF** | Customer Information File — master record of a customer across all products |
| **GL / General Ledger** | The financial accounting record of all bank transactions |
| **Monolithic Architecture** | Single, tightly-coupled system where all modules are interdependent |
| **Microservices** | Independently deployable services that together form a system |
| **API-First** | System designed with APIs as primary interface |
| **Event-Driven Architecture** | System reacts to events in real-time vs batch processing |
| **Batch Processing** | Transactions processed in bulk at scheduled intervals (e.g., overnight) |
| **ESB** | Enterprise Service Bus — integration middleware connecting legacy systems |
| **SaaS Core** | Core banking delivered as cloud-hosted software-as-a-service (e.g., Mambu) |
| **Strangler Fig** | Migration pattern — gradually replace legacy with modern services |
| **COBOL** | Common Business-Oriented Language — 60-year-old language powering bank cores |
| **Mainframe** | IBM high-performance computing platform; backbone of legacy bank processing |
| **LOS** | Loan Origination System — manages digital loan application workflow |
| **Product Catalog** | CBS module defining all product parameters, rates, rules, fees |
| **Reconciliation** | Matching internal records with external systems to detect discrepancies |
| **UAT** | User Acceptance Testing — validating system before production deployment |
| **Green-Field** | Building a new system from scratch with no legacy constraints |
| **Composable Banking** | Assembling banking capabilities from modular, interchangeable components |
| **Murex / Kondor** | Leading treasury management systems |
| **NICE Actimize** | Leading AML / financial crime compliance platform |

---

## Trends & Challenges

### Trends Reshaping Core Banking

**1. Cloud Migration — The Great Shift**
Every top bank moving workloads to cloud (AWS, Azure, GCP). HSBC: 40% of workloads on cloud by 2025. Regulatory challenge: RBI, ECB, FCA have data localization concerns. **DORA** mandates third-party ICT risk management.

**2. Cloud-Native Core Banking Adoption Accelerating**
- Thought Machine raised $200M+ — clients include Lloyds, JPMorgan, SEB
- Mambu valued at $5B — N26, Santander, ABN AMRO running on it
- Traditional vendors (Finacle, Temenos) racing to release cloud-native versions

**3. AI Embedded in CBS**
- GenAI for intelligent product configuration, anomaly detection, automated reconciliation
- **Predictive GL:** AI forecasting end-of-day positions for treasury
- **Self-healing systems:** AI detecting and fixing transaction failures automatically

**4. Real-Time Everything**
- Regulators pushing for **24x7 real-time processing** — no overnight batch
- RBI's 24x7 RTGS (since 2020) forcing banks to eliminate batch dependencies
- **ISO 20022 migration** requiring richer, structured transaction data

**5. Modular / Composable Architecture**
- Banks buying **best-of-breed** for each CBS function
- Gartner's **Composable Banking** framework gaining adoption
- Rise of **Banking Platform Orchestrators**

**6. CBS for Financial Inclusion**
- India's Jan Dhan accounts on CBS platforms handling 500M+ low-income customers
- CBS configured for **zero-balance accounts, Aadhaar-linked operations, DBT**
- Africa: mobile-first CBS serving unbanked populations

### Key Challenges

- **Migration risk:** CBS replacement is the highest-risk IT program a bank can run
- **COBOL talent crisis:** Thousands of COBOL programmers retiring; no replacements
- **Regulatory compliance:** CBS must comply with 50+ guidelines simultaneously
- **Data migration:** Moving 30 years of customer data without errors
- **Vendor lock-in:** Banks deeply dependent on single CBS vendors — exit is painful
- **Integration complexity:** 300–500 integrations typical for a large bank's CBS
- **Cost:** Full CBS replacement for a large bank: **$500M–$2B+, 5–10 years**

---

## Quick Summary

> **Core Banking Systems** are the technological heart of every bank — processing millions of transactions daily, maintaining every account, powering every channel, and feeding every downstream system. They are simultaneously the **most critical** and the **most difficult to change** piece of a bank's technology landscape.

| Dimension | Key Insight |
|---|---|
| **What CBS does** | Account management, transaction processing, product engine, GL, customer data |
| **Legacy CBS** | Monolithic, batch-based, COBOL/mainframe — powerful but inflexible |
| **Modern CBS** | Cloud-native, API-first, microservices, real-time, composable |
| **Key Vendors** | Finacle, Flexcube, Temenos (legacy) → Thought Machine, Mambu, 10x (modern) |
| **Modernization** | Strangler Fig, Big Bang, Two-Speed — each with different risk profiles |
| **The Challenge** | $3 trillion/day runs on 40-year-old code — changing it mid-flight is the hardest problem in banking technology |

> **The core banking paradox:** *"The systems that made banks successful are now the biggest barrier to their future."*

---

*Previous: [Module 05 — Digital Banking & FinTech Trends](./05-digital-banking-fintech.md)*
*Next: [Module 07 — Treasury & Capital Markets Basics](./07-treasury-capital-markets.md)*
