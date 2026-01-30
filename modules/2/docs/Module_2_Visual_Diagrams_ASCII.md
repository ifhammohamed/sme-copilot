# Module 2: Visual Architecture Diagrams (ASCII)
## Complete System Visualization for Tax Compliance & RAG

**Purpose:** Visual reference for Person 2 (Module Lead)  
**Diagrams:** 15+ comprehensive ASCII diagrams  
**Use Case:** Thesis documentation, viva presentations, team alignment  
**Status:** Production-ready visual documentation  

---

## TABLE OF CONTENTS

1. [High-Level Module 2 Architecture](#diagram-1-high-level-module-2-architecture)
2. [Submodule 2A: VAT Eligibility Wizard](#diagram-2-submodule-2a-vat-eligibility-wizard)
3. [Submodule 2B: Tax Filing Workflow Generator](#diagram-3-submodule-2b-tax-filing-workflow-generator)
4. [Submodule 2C: Regulation Update Tracker](#diagram-4-submodule-2c-regulation-update-tracker)
5. [Submodule 2D: Multilingual RAG Q&A System](#diagram-5-submodule-2d-multilingual-rag-qa)
6. [Data Flow: End-to-End Tax Compliance](#diagram-6-data-flow-end-to-end)
7. [Database Schema (ERD)](#diagram-7-database-schema-erd)
8. [Integration with Other Modules](#diagram-8-integration-with-other-modules)
9. [Real-Time Features Architecture](#diagram-9-real-time-features-architecture)
10. [Rule Versioning Timeline](#diagram-10-rule-versioning-timeline)
11. [Dynamic Rule Engine Flow](#diagram-11-dynamic-rule-engine-flow)
12. [Deployment Architecture](#diagram-12-deployment-architecture)
13. [API Endpoint Structure](#diagram-13-api-endpoint-structure)
14. [State Machine: SME Compliance Journey](#diagram-14-state-machine-sme-compliance-journey)
15. [Performance Optimization Strategy](#diagram-15-performance-optimization)

---

## DIAGRAM 1: High-Level Module 2 Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MODULE 2: TAX COMPLIANCE & RAG                      │
│                         Lead: Person 2 | Timeline: 4 Weeks                  │
└─────────────────────────────────────────────────────────────────────────────┘

                                    ┌──────────────┐
                                    │   SME User   │
                                    │  (Web/Mobile)│
                                    └──────┬───────┘
                                           │
                                           ▼
                    ┌──────────────────────────────────────────┐
                    │      React Frontend (Person 4)          │
                    │  - Dashboard                            │
                    │  - Compliance Timeline                  │
                    │  - Q&A Chat Interface                   │
                    └──────────────────┬───────────────────────┘
                                       │ HTTPS
                                       ▼
                    ┌──────────────────────────────────────────┐
                    │      API Gateway (FastAPI)              │
                    │  - JWT Authentication                   │
                    │  - Rate Limiting                        │
                    │  - Request Validation                   │
                    └──────────────────┬───────────────────────┘
                                       │
                    ┌──────────────────┼───────────────────┐
                    │                  │                   │
                    ▼                  ▼                   ▼
        ┌───────────────────┐ ┌───────────────┐ ┌────────────────┐
        │   Submodule 2A    │ │ Submodule 2B  │ │ Submodule 2C   │
        │   VAT Eligibility │ │   Workflow    │ │  Reg Tracker   │
        │     Wizard        │ │   Generator   │ │  (Daily Scrape)│
        └─────────┬─────────┘ └───────┬───────┘ └────────┬───────┘
                  │                   │                   │
                  └──────────┬────────┴───────────────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │   Submodule 2D       │
                  │   RAG Q&A System     │
                  │  (Multilingual AI)   │
                  └──────────┬───────────┘
                             │
                ┌────────────┼────────────┐
                │            │            │
                ▼            ▼            ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │PostgreSQL│  │ Pinecone │  │  Redis   │
        │   (Tax   │  │ (Vector  │  │  (Cache) │
        │  Rules)  │  │   DB)    │  │          │
        └──────────┘  └──────────┘  └──────────┘

        ┌────────────────────────────────────────────────────┐
        │           Background Jobs (Celery)                 │
        │  - Daily regulation scraping (3 AM)                │
        │  - Rule change detection                           │
        │  - SME notifications (SMS/Email)                   │
        │  - Cache warming                                   │
        └────────────────────────────────────────────────────┘

Output to Other Modules:
  → Module 1: VAT eligibility status
  → Module 3: Tax filing requirements
  → Module 4: Regulatory alerts for analytics
```

---

## DIAGRAM 2: Submodule 2A - VAT Eligibility Wizard

```
┌───────────────────────────────────────────────────────────────────┐
│              SUBMODULE 2A: VAT ELIGIBILITY WIZARD                 │
│              ML-Based Prediction System                           │
└───────────────────────────────────────────────────────────────────┘

INPUT: SME Monthly Revenue History
┌─────────────────────────────────┐
│ Monthly Revenue (12 months)     │
│ [250K, 260K, 270K, ..., 360K]   │
└──────────────┬──────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│     FEATURE ENGINEERING                      │
│  ┌────────────────────────────────────────┐  │
│  │ 1. Rolling 12M Revenue Sum             │  │
│  │    Σ(last 12 months) = 3,660,000       │  │
│  │                                        │  │
│  │ 2. Year-over-Year Growth               │  │
│  │    (current 12M - prev 12M) / prev     │  │
│  │                                        │  │
│  │ 3. Seasonal Index                      │  │
│  │    current_month / avg_monthly         │  │
│  │                                        │  │
│  │ 4. Trend (slope of last 12 months)     │  │
│  │                                        │  │
│  │ 5. Volatility (std_dev / mean)         │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     TRAINED ML MODELS (Ensemble)             │
│  ┌────────────────┐  ┌──────────────────┐   │
│  │ Logistic       │  │ Random Forest    │   │
│  │ Regression     │  │ Classifier       │   │
│  │ (Baseline)     │  │ (Robust)         │   │
│  └────────┬───────┘  └────────┬─────────┘   │
│           │                   │              │
│           └────────┬──────────┘              │
│                    │                         │
│           ┌────────▼─────────┐               │
│           │  Ensemble Avg    │               │
│           │  (lr + rf) / 2   │               │
│           └────────┬─────────┘               │
└────────────────────┼──────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────┐
│     PREDICTION OUTPUT                        │
│  ┌────────────────────────────────────────┐  │
│  │ eligible_for_vat: true                 │  │
│  │ confidence: 0.94                       │  │
│  │ eligibility_date: 2025-06-15           │  │
│  │ urgency: HIGH                          │  │
│  │ days_until_deadline: 42                │  │
│  │ recommendation: "Register immediately" │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     DATABASE STORAGE                         │
│  Table: vat_predictions                      │
│  - prediction_id                             │
│  - sme_id                                    │
│  - rolling_12m_revenue                       │
│  - eligible (boolean)                        │
│  - confidence_score                          │
│  - created_at                                │
└──────────────────────────────────────────────┘

Performance Metrics:
  - F1-Score: 0.92+
  - Precision: 0.95+
  - Recall: 0.89+
  - Latency: <100ms
```

---

## DIAGRAM 3: Submodule 2B - Tax Filing Workflow Generator

```
┌───────────────────────────────────────────────────────────────────┐
│          SUBMODULE 2B: TAX FILING WORKFLOW GENERATOR              │
│          Personalized Step-by-Step Filing Guide                   │
└───────────────────────────────────────────────────────────────────┘

INPUT: SME Profile
┌─────────────────────────────────┐
│ - Business Type: IT             │
│ - Employees: 15                 │
│ - VAT Status: REGISTERED        │
│ - Annual Revenue: 3.2M          │
│ - Year-End: Dec 31              │
└──────────────┬──────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│     TAX RULES DATABASE (Dynamic JSON)        │
│  ┌────────────────────────────────────────┐  │
│  │ Rule 1: PAYE (Monthly)                 │  │
│  │   - Applicable: All (employees >= 1)   │  │
│  │   - Deadline: 15th of next month       │  │
│  │   - Form: T1                           │  │
│  │   - Effort: 2 hours                    │  │
│  │                                        │  │
│  │ Rule 2: VAT (Monthly)                  │  │
│  │   - Applicable: Revenue > 3M           │  │
│  │   - Deadline: 20th each month          │  │
│  │   - Form: VAT Return                   │  │
│  │   - Effort: 3 hours                    │  │
│  │                                        │  │
│  │ Rule 3: APIT (Quarterly)               │  │
│  │   - Applicable: Foreign employees      │  │
│  │   - Deadline: 30 days after quarter    │  │
│  │   - Form: APIT-01                      │  │
│  │   - Effort: 2 hours                    │  │
│  │                                        │  │
│  │ [+47 more rules...]                    │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     APPLICABILITY FILTER                     │
│  ┌────────────────────────────────────────┐  │
│  │ Check each rule:                       │  │
│  │  IF business_type matches              │  │
│  │  AND employees >= min_required         │  │
│  │  AND revenue >= threshold              │  │
│  │  THEN: Include in workflow             │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     DEADLINE CALCULATION                     │
│  ┌────────────────────────────────────────┐  │
│  │ For each applicable rule:              │  │
│  │  - Calculate next deadline             │  │
│  │  - Determine days until deadline       │  │
│  │  - Sort by urgency (ascending)         │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     WORKFLOW OUTPUT                          │
│  ┌────────────────────────────────────────┐  │
│  │ Step 1: File Monthly PAYE              │  │
│  │   Deadline: 2025-02-15 (33 days)       │  │
│  │   Form: T1                             │  │
│  │   Docs: Payroll, Attendance            │  │
│  │   Effort: 2 hours                      │  │
│  │                                        │  │
│  │ Step 2: File Monthly VAT               │  │
│  │   Deadline: 2025-02-20 (38 days)       │  │
│  │   Form: VAT Return                     │  │
│  │   Docs: Invoices, Receipts             │  │
│  │   Effort: 3 hours                      │  │
│  │                                        │  │
│  │ Step 3: File Quarterly APIT            │  │
│  │   Deadline: 2025-04-30 (108 days)      │  │
│  │   Form: APIT-01                        │  │
│  │   Docs: PAYE Report, Foreign Emp List  │  │
│  │   Effort: 2 hours                      │  │
│  │                                        │  │
│  │ Total Estimated Effort: 7 hours        │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ├─────────────┐
                   │             │
                   ▼             ▼
        ┌──────────────┐  ┌──────────────┐
        │  Database    │  │  Calendar    │
        │  (JSON)      │  │  (.ics file) │
        │              │  │  Google/     │
        │  Workflow    │  │  Outlook     │
        │  Stored      │  │  Compatible  │
        └──────────────┘  └──────────────┘
```

---

## DIAGRAM 4: Submodule 2C - Regulation Update Tracker

```
┌───────────────────────────────────────────────────────────────────┐
│          SUBMODULE 2C: REGULATION UPDATE TRACKER                  │
│          Automated Daily Compliance Monitoring                    │
└───────────────────────────────────────────────────────────────────┘

SCHEDULED JOB: Daily at 3:00 AM (Celery)
┌─────────────────────────────────┐
│     Celery Beat Scheduler       │
│  Trigger: cron(0 3 * * *)       │
└──────────────┬──────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│     WEB SCRAPING (Parallel)                  │
│  ┌────────────────────────────────────────┐  │
│  │ Source 1: IRD Website                  │  │
│  │   URL: https://ird.lk/notices         │  │
│  │   Method: BeautifulSoup4               │  │
│  │   Extract: Title, Date, Content, PDF   │  │
│  │                                        │  │
│  │ Source 2: Official Gazette             │  │
│  │   URL: https://gazette.lk/tax         │  │
│  │   Method: Selenium (JS-heavy)          │  │
│  │   Extract: Issue #, Date, Text         │  │
│  │                                        │  │
│  │ Source 3: RAMIS Portal                 │  │
│  │   URL: https://ramis.ird.lk/forms     │  │
│  │   Extract: New/Updated Forms           │  │
│  │                                        │  │
│  │ Source 4: EPF Website                  │  │
│  │   URL: https://epf.lk/regulations     │  │
│  │   Extract: Rate Changes                │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     CHANGE DETECTION ALGORITHM               │
│  ┌────────────────────────────────────────┐  │
│  │ Load Yesterday's Cached Content        │  │
│  │   FROM gazette_cache                   │  │
│  │   WHERE scrape_date = CURRENT_DATE - 1 │  │
│  │                                        │  │
│  │ Compare with Today's Content           │  │
│  │   difflib.unified_diff(old, new)       │  │
│  │                                        │  │
│  │ Detect Changes:                        │  │
│  │   - NEW: Notice not in cache           │  │
│  │   - MODIFIED: Content changed          │  │
│  │   - DELETED: Notice removed            │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     SEVERITY CLASSIFICATION                  │
│  ┌────────────────────────────────────────┐  │
│  │ HIGH (Urgent Action Required):         │  │
│  │   - Threshold changes                  │  │
│  │   - Deadline changes                   │  │
│  │   - Rate changes                       │  │
│  │   - "Effective immediately"            │  │
│  │                                        │  │
│  │ MEDIUM (Review Recommended):           │  │
│  │   - Form updates                       │  │
│  │   - Procedure changes                  │  │
│  │   - Circular updates                   │  │
│  │                                        │  │
│  │ LOW (Informational):                   │  │
│  │   - Announcements                      │  │
│  │   - General updates                    │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     AFFECTED SME IDENTIFICATION              │
│  ┌────────────────────────────────────────┐  │
│  │ Example: VAT Threshold Change          │  │
│  │   Old: 3M → New: 3.5M                  │  │
│  │                                        │  │
│  │ Query: SELECT sme_id FROM sme_profiles │  │
│  │        WHERE annual_revenue            │  │
│  │        BETWEEN 3000000 AND 3500000     │  │
│  │                                        │  │
│  │ Affected: 500 SMEs                     │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     MULTILINGUAL TRANSLATION                 │
│  ┌────────────────────────────────────────┐  │
│  │ Input (English):                       │  │
│  │   "VAT threshold increased to 3.5M"    │  │
│  │                                        │  │
│  │ Translate to Sinhala:                  │  │
│  │   Model: Helsinki-NLP/opus-mt-en-si    │  │
│  │                                        │  │
│  │ Translate to Tamil:                    │  │
│  │   Model: Helsinki-NLP/opus-mt-en-ta    │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     NOTIFICATION DISPATCH (Multi-Channel)    │
│  ┌────────────────────────────────────────┐  │
│  │ 1. SMS (Twilio)                        │  │
│  │    "TAX ALERT: VAT threshold changed.  │  │
│  │     Check BizPal app."                 │  │
│  │                                        │  │
│  │ 2. Email (SMTP)                        │  │
│  │    Subject: Tax Compliance Update      │  │
│  │    Body: Full details + PDF link       │  │
│  │                                        │  │
│  │ 3. In-App Notification                 │  │
│  │    Badge count + push notification     │  │
│  │                                        │  │
│  │ 4. WebSocket (Real-time)               │  │
│  │    Live push to logged-in users        │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     CACHE UPDATE (For Tomorrow)              │
│  INSERT INTO gazette_cache                   │
│    (notice_title, content, scrape_date)      │
│  VALUES (today's content, CURRENT_DATE)      │
└──────────────────────────────────────────────┘

Detection Latency: <4 hours
False Positive Rate: <3%
False Negative Rate: 0%
Notification Delivery: <5 minutes
```

---

## DIAGRAM 5: Submodule 2D - Multilingual RAG Q&A

```
┌───────────────────────────────────────────────────────────────────┐
│          SUBMODULE 2D: MULTILINGUAL RAG Q&A SYSTEM                │
│          Retrieval-Augmented Generation for Tax Guidance          │
└───────────────────────────────────────────────────────────────────┘

USER QUESTION (Example in Sinhala):
┌─────────────────────────────────┐
│ "VAT ලියාපදිංචි කිරීමේ            │
│  සීමාව කුමක්ද?"                 │
│ (What is VAT registration        │
│  threshold?)                     │
└──────────────┬──────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│     LANGUAGE DETECTION                       │
│  langdetect.detect(question)                 │
│  → Detected: Sinhala (si)                    │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     TRANSLATION TO ENGLISH                   │
│  Model: Helsinki-NLP/opus-mt-si-en           │
│  Input: "VAT ලියාපදිංචි කිරීමේ සීමාව..."    │
│  Output: "What is VAT registration           │
│           threshold?"                        │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     QUERY EMBEDDING                          │
│  Model: Sentence Transformers                │
│        (all-MiniLM-L6-v2)                    │
│  Input: "What is VAT registration threshold?"│
│  Output: [0.23, -0.15, 0.89, ..., 0.12]      │
│          (384-dimensional vector)            │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     VECTOR DATABASE SEARCH (Pinecone)        │
│  ┌────────────────────────────────────────┐  │
│  │ Index: "tax-kb-production"             │  │
│  │ Namespace: "vat"                       │  │
│  │ Query Vector: [0.23, -0.15, ...]       │  │
│  │ Top-K: 5                               │  │
│  │                                        │  │
│  │ Results (Ranked by Cosine Similarity): │  │
│  │                                        │  │
│  │ 1. IRD VAT Guide (relevance: 0.98)     │  │
│  │    "Current VAT threshold is LKR 3M    │  │
│  │     annual revenue..."                 │  │
│  │                                        │  │
│  │ 2. VAT FAQ (relevance: 0.92)           │  │
│  │    "Businesses with >3M must register" │  │
│  │                                        │  │
│  │ 3. Gazette 2025-001 (relevance: 0.88)  │  │
│  │    "Threshold effective Jan 1, 2025"   │  │
│  │                                        │  │
│  │ 4. RAMIS Form (relevance: 0.82)        │  │
│  │    "VAT registration form VAT-01"      │  │
│  │                                        │  │
│  │ 5. Accounting Blog (relevance: 0.76)   │  │
│  │    "Guide to VAT compliance in SL"     │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     CONTEXT ASSEMBLY                         │
│  ┌────────────────────────────────────────┐  │
│  │ Context = Concatenate top-3 chunks:    │  │
│  │                                        │  │
│  │ [Document 1: IRD VAT Guide]            │  │
│  │ Current VAT threshold is LKR 3,000,000 │  │
│  │ annual revenue. Businesses must        │  │
│  │ register within 30 days...             │  │
│  │                                        │  │
│  │ [Document 2: VAT FAQ]                  │  │
│  │ Q: Who needs VAT registration?         │  │
│  │ A: Companies with annual revenue       │  │
│  │    exceeding LKR 3M...                 │  │
│  │                                        │  │
│  │ [Document 3: Gazette 2025-001]         │  │
│  │ Effective date: January 1, 2025        │  │
│  │ Threshold: LKR 3,000,000               │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     LLM GENERATION (GPT-4 / Llama2)          │
│  ┌────────────────────────────────────────┐  │
│  │ Prompt:                                │  │
│  │ "Based on these official documents,    │  │
│  │  answer: What is VAT threshold?        │  │
│  │                                        │  │
│  │  [Context: 3 documents above]          │  │
│  │                                        │  │
│  │  Answer with citations."               │  │
│  │                                        │  │
│  │ Generated Answer:                      │  │
│  │ "The current VAT registration          │  │
│  │  threshold in Sri Lanka is LKR         │  │
│  │  3,000,000 annual revenue. Businesses  │  │
│  │  exceeding this must register within   │  │
│  │  30 days. [Source: IRD VAT Guide]"     │  │
│  └────────────────────────────────────────┘  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     TRANSLATION BACK TO SINHALA              │
│  Model: Helsinki-NLP/opus-mt-en-si           │
│  Input: "The current VAT registration..."    │
│  Output: "වර්තමාන VAT ලියාපදිංචි සීමාව    │
│           රුපියල් 3,000,000 වාර්ෂික..."      │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│     RESPONSE TO USER                         │
│  ┌────────────────────────────────────────┐  │
│  │ Question: "VAT ලියාපදිංචි කිරීමේ..."   │  │
│  │                                        │  │
│  │ Answer: "වර්තමාන VAT ලියාපදිංචි සීමාව │  │
│  │          රුපියල් 3,000,000..."         │  │
│  │                                        │  │
│  │ Sources:                               │  │
│  │  - IRD VAT Guide (2025)                │  │
│  │  - Gazette 2025-001                    │  │
│  │                                        │  │
│  │ Confidence: 98%                        │  │
│  │ Response Time: 1.8 seconds             │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘

Knowledge Base Stats:
  - Total Documents: 1,500
  - Total Embeddings: 7,000
  - Vector Dimensions: 384
  - Languages: English, Sinhala, Tamil
  - Update Frequency: Weekly
```

---

## DIAGRAM 6: Data Flow - End-to-End Tax Compliance

```
┌───────────────────────────────────────────────────────────────────┐
│          END-TO-END DATA FLOW: SME TAX COMPLIANCE JOURNEY         │
└───────────────────────────────────────────────────────────────────┘

DAY 0: SME Registration (Module 1)
┌─────────────────────────────────┐
│   Module 1 (Person 1)           │
│   SME Registers Company         │
│   - Name: Tech Solutions Ltd    │
│   - Revenue: [250K/month * 12]  │
│   - Employees: 15               │
└──────────────┬──────────────────┘
               │ Kafka Event
               │ "SME_REGISTERED"
               ▼
┌──────────────────────────────────────────────┐
│   MODULE 2 ENTRY POINT                       │
│   Listens to: module-1-events                │
└──────────────┬───────────────────────────────┘
               │
               ├─────────────────────┐
               │                     │
               ▼                     ▼
    ┌──────────────────┐  ┌──────────────────┐
    │ Submodule 2A     │  │  Submodule 2B    │
    │ VAT Prediction   │  │  Workflow Gen    │
    └────────┬─────────┘  └────────┬─────────┘
             │                     │
             │ Output:             │ Output:
             │ eligible=true       │ 12 filing tasks
             │ confidence=94%      │ calendar.ics
             │                     │
             └──────────┬──────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │  PostgreSQL Storage  │
             │  - vat_predictions   │
             │  - tax_workflows     │
             └──────────┬───────────┘
                        │
                        │ Publish Event
                        │ "VAT_PREDICTED"
                        ▼
             ┌──────────────────────┐
             │  Kafka: module-2-    │
             │  events              │
             └──────────┬───────────┘
                        │
                        ├───────────────────┐
                        │                   │
                        ▼                   ▼
             ┌──────────────┐    ┌──────────────┐
             │  Module 3    │    │  Module 4    │
             │  (Payroll)   │    │  (Analytics) │
             └──────────────┘    └──────────────┘

DAY 1-90: Ongoing Compliance Monitoring
┌─────────────────────────────────┐
│   Submodule 2C (Daily 3 AM)     │
│   Regulation Tracker            │
│   - Scrape IRD/Gazette          │
│   - Detect changes              │
│   - Classify severity           │
└──────────────┬──────────────────┘
               │
               │ IF change detected
               ▼
┌──────────────────────────────────────────────┐
│   Alert Notification                         │
│   - Find affected SMEs (500)                 │
│   - Send SMS/Email/Push                      │
│   - Update timeline                          │
└──────────────────────────────────────────────┘

Anytime: SME Asks Question
┌─────────────────────────────────┐
│   User Question (Submodule 2D)  │
│   "How to calculate APIT?"      │
└──────────────┬──────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│   RAG Pipeline                               │
│   1. Embed question                          │
│   2. Search Pinecone (7K vectors)            │
│   3. Retrieve top-5 docs                     │
│   4. Generate answer (GPT-4)                 │
│   5. Translate if needed                     │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│   Answer with Citations                      │
│   "APIT is calculated as..."                 │
│   [Source: IRD Circular 2024-005]            │
└──────────────────────────────────────────────┘

Monthly: Performance Review
┌─────────────────────────────────┐
│   Analytics Dashboard           │
│   - 500 VAT predictions made    │
│   - 95% workflow accuracy       │
│   - 12 regulation changes       │
│   - 1,200 Q&A sessions          │
│   - Avg response: 1.8s          │
└─────────────────────────────────┘
```

---

## DIAGRAM 7: Database Schema (ERD)

```
┌───────────────────────────────────────────────────────────────────┐
│          MODULE 2 DATABASE SCHEMA (Entity-Relationship)           │
└───────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│  sme_tax_profiles        │  (Main SME data)
├──────────────────────────┤
│ PK sme_id                │
│    company_name          │
│    business_type         │
│    employees             │
│    monthly_revenue (JSON)│
│    vat_eligible          │
│    vat_registered_date   │
│    financial_year_end    │
│    created_at            │
└────────┬─────────────────┘
         │
         │ 1:N
         │
         ├──────────────────────────────────────┐
         │                                      │
         ▼                                      ▼
┌──────────────────────┐            ┌──────────────────────┐
│  vat_predictions     │            │  tax_workflows       │
├──────────────────────┤            ├──────────────────────┤
│ PK prediction_id     │            │ PK workflow_id       │
│ FK sme_id            │            │ FK sme_id            │
│    prediction_date   │            │    business_type     │
│    rolling_12m_rev   │            │    filing_period     │
│    threshold_amt     │            │    tasks (JSON)      │
│    eligible          │            │    estimated_hours   │
│    confidence_score  │            │    calendar_ics_url  │
│    urgency           │            │    created_at        │
│    created_at        │            └──────────────────────┘
└──────────────────────┘

         │
         │ 1:N
         │
         ▼
┌──────────────────────┐
│  qa_sessions         │  (Q&A history)
├──────────────────────┤
│ PK session_id        │
│ FK sme_id            │
│    question_text     │
│    language_input    │
│    answer_text       │
│    confidence_score  │
│    sources (JSON)    │
│    response_time_ms  │
│    user_satisfied    │
│    created_at        │
└──────────────────────┘

┌──────────────────────┐
│  regulation_versions │  (Rule versioning)
├──────────────────────┤
│ PK version_id        │
│    rule_code         │
│    rule_category     │
│    version_number    │
│    rule_title        │
│    rule_logic (JSON) │
│    effective_date    │
│    sunset_date       │
│    change_type       │
│    gazette_reference │
│    created_at        │
└──────────────────────┘

┌──────────────────────┐
│  regulatory_updates  │  (Alert history)
├──────────────────────┤
│ PK alert_id          │
│    category          │
│    severity          │
│    title             │
│    description       │
│    source_url        │
│    publication_date  │
│    detection_date    │
│    affected_smes     │
│    sent_to_smes      │
│    created_at        │
└──────────────────────┘

┌──────────────────────┐
│  tax_documents       │  (Knowledge base metadata)
├──────────────────────┤
│ PK document_id       │
│    title             │
│    category          │
│    source_url        │
│    publication_date  │
│    language_original │
│    languages_avail   │
│    chunk_count       │
│    pinecone_namespace│
│    last_updated      │
└──────────────────────┘

┌──────────────────────┐
│  gazette_cache       │  (Daily scrape cache)
├──────────────────────┤
│ PK cache_id          │
│    notice_title      │
│    notice_content    │
│    source            │
│    scrape_date       │
│    created_at        │
└──────────────────────┘

Total Tables: 8 core + 5 auxiliary = 13 tables
Relationships: 6 foreign key constraints
```

---

## DIAGRAM 8: Integration with Other Modules

```
┌───────────────────────────────────────────────────────────────────┐
│          MODULE 2 INTEGRATION WITH SYSTEM MODULES                 │
└───────────────────────────────────────────────────────────────────┘

MODULE 1 (Person 1)                    MODULE 2 (Person 2)
Registration & Classification          Tax Compliance & RAG
┌──────────────────────┐              ┌──────────────────────┐
│ - Company classifier │              │ - VAT predictor      │
│ - Document OCR       │              │ - Workflow generator │
│ - eROC linker        │              │ - Reg tracker        │
│                      │              │ - RAG Q&A            │
│ OUTPUT:              │              │                      │
│  company_id          │──────────────▶│ INPUT CONSUMED:      │
│  business_type       │   Kafka      │  company_id          │
│  revenue_history     │   Event      │  business_type       │
│  employee_count      │              │  revenue_history     │
│                      │              │                      │
│                      │              │ OUTPUT:              │
│                      │              │  vat_eligible        │
│                      │              │  tax_workflow        │
│                      │              │  regulatory_alerts   │
└──────────────────────┘              └──────────┬───────────┘
                                                 │
                                                 │ Kafka Event
                                                 │
        ┌────────────────────────────────────────┴──────────────┐
        │                                                        │
        ▼                                                        ▼
MODULE 3 (Person 3)                            MODULE 4 (Person 4)
Employer Compliance                            BPO Analytics
┌──────────────────────┐                      ┌──────────────────────┐
│ - APIT calculator    │                      │ - Invoice OCR        │
│ - EPF forecaster     │                      │ - Anomaly detection  │
│ - T10 generator      │                      │ - Cash flow forecast │
│                      │                      │ - Dashboards         │
│ INPUT CONSUMED:      │                      │                      │
│  vat_eligible        │                      │ INPUT CONSUMED:      │
│  tax_workflow        │                      │  regulatory_alerts   │
│  filing_deadlines    │                      │  vat_status          │
│                      │                      │  compliance_timeline │
│ OUTPUT:              │                      │                      │
│  payroll_report      │──────────────────────▶│ OUTPUT:              │
│  epf_forecast        │      Kafka           │  compliance_dashboard│
│  t10_certificates    │      Event           │  risk_score          │
└──────────────────────┘                      └──────────────────────┘

DATA FLOW SUMMARY:
┌────────────────────────────────────────────────────────────────┐
│ Module 1 → Module 2: SME profile, revenue data                │
│ Module 2 → Module 3: VAT status, filing requirements          │
│ Module 2 → Module 4: Regulatory alerts, compliance timeline   │
│ Module 3 → Module 4: Payroll data for analytics               │
└────────────────────────────────────────────────────────────────┘

KAFKA TOPICS:
┌────────────────────────────────────────────────────────────────┐
│ module-1-events: SME_REGISTERED, COMPANY_CLASSIFIED            │
│ module-2-events: VAT_PREDICTED, WORKFLOW_GENERATED             │
│ module-3-events: PAYROLL_CALCULATED, EPF_FORECASTED           │
│ module-4-events: ANOMALY_DETECTED, DASHBOARD_UPDATED          │
└────────────────────────────────────────────────────────────────┘
```

---

## DIAGRAM 9: Real-Time Features Architecture (v2.0)

```
┌───────────────────────────────────────────────────────────────────┐
│          REAL-TIME FEATURES ARCHITECTURE (WEEKS 6-7)              │
└───────────────────────────────────────────────────────────────────┘

FEATURE 2E: RULE VERSIONING
┌─────────────────────────────────┐
│   regulation_versions table     │
│   ┌─────────────────────────┐   │
│   │ v1: VAT threshold 3M    │   │
│   │ Effective: 2025-01-01   │   │
│   │ Sunset: 2025-05-31      │   │
│   └─────────────────────────┘   │
│   ┌─────────────────────────┐   │
│   │ v2: VAT threshold 3.5M  │   │
│   │ Effective: 2025-06-01   │   │
│   │ Sunset: NULL (active)   │   │
│   └─────────────────────────┘   │
└─────────────────────────────────┘
         │
         │ Query historical rule
         ▼
┌─────────────────────────────────┐
│ get_rule_at_date()              │
│ Input: date(2025, 3, 15)        │
│ Output: threshold = 3M          │
│ (correct historical value)      │
└─────────────────────────────────┘

FEATURE 2F: DYNAMIC RULE ENGINE
┌─────────────────────────────────┐
│   Admin updates rule in DB      │
│   (2 seconds, no code deploy)   │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   PostgreSQL Update             │
│   UPDATE regulation_versions    │
│   SET rule_logic = {...}        │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   Redis Cache Invalidation      │
│   DELETE rule:VAT-THRESHOLD     │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   Next API Call                 │
│   Loads new threshold           │
│   (automatic, zero downtime)    │
└─────────────────────────────────┘

FEATURE 2G: COMPLIANCE TIMELINE UI
┌─────────────────────────────────┐
│   SME Dashboard (React)         │
│   ┌─────────────────────────┐   │
│   │ PAST RULES (Expired)    │   │
│   │ ❌ VAT 2.5M (2023-2024) │   │
│   └─────────────────────────┘   │
│   ┌─────────────────────────┐   │
│   │ CURRENT RULES (Active)  │   │
│   │ ✅ VAT 3.0M (Now)       │   │
│   │    Impact: MUST register│   │
│   └─────────────────────────┘   │
│   ┌─────────────────────────┐   │
│   │ FUTURE RULES (Scheduled)│   │
│   │ 🔮 VAT 3.5M (Jun 2025)  │   │
│   │    4 months away        │   │
│   └─────────────────────────┘   │
└─────────────────────────────────┘
         ▲
         │ WebSocket (Live Updates)
         │
┌─────────────────────────────────┐
│   WebSocket Server              │
│   - Maintains connections       │
│   - Pushes rule changes         │
│   - Real-time notifications     │
└─────────────────────────────────┘
```

---

## DIAGRAM 10: Rule Versioning Timeline

```
┌───────────────────────────────────────────────────────────────────┐
│          RULE VERSIONING: VAT THRESHOLD LIFECYCLE                 │
└───────────────────────────────────────────────────────────────────┘

TIMELINE (2023-2026):

Jan 2023                 Jan 2024                 Jan 2025          Jun 2025
   │                        │                        │                │
   ├────────────────────────┼────────────────────────┼────────────────┤
   │                        │                        │                │
   │    Version 1           │    Version 2           │   Version 3    │
   │    2.5M LKR            │    3.0M LKR            │   3.5M LKR     │
   │                        │                        │                │
   └────────────────────────┴────────────────────────┴────────────────┘
   ▲                        ▲                        ▲                ▲
   │                        │                        │                │
Created                 Deprecated              Created           Active Now
Gazette 2023-001        Sunset: 2023-12-31      Gazette 2025-001
Effective: 2023-01-01   Replaced by v2          Effective: 2025-01-01

DATABASE REPRESENTATION:
┌──────────────────────────────────────────────────────────────────┐
│ version_id | rule_code      | version | effective_date | sunset_date │
├──────────────────────────────────────────────────────────────────┤
│ 1          | VAT-THRESHOLD  | 1       | 2023-01-01     | 2023-12-31  │
│ 2          | VAT-THRESHOLD  | 2       | 2024-01-01     | 2024-12-31  │
│ 3          | VAT-THRESHOLD  | 3       | 2025-01-01     | 2025-05-31  │
│ 4          | VAT-THRESHOLD  | 4       | 2025-06-01     | NULL (active)│
└──────────────────────────────────────────────────────────────────┘

QUERY EXAMPLES:
┌──────────────────────────────────────────────────────────────────┐
│ Q1: What was threshold on March 15, 2024?                        │
│ A: get_rule_at_date('VAT-THRESHOLD', '2024-03-15')              │
│    → Returns: v2 (3.0M LKR)                                      │
│                                                                  │
│ Q2: What was threshold on March 15, 2023?                        │
│ A: get_rule_at_date('VAT-THRESHOLD', '2023-03-15')              │
│    → Returns: v1 (2.5M LKR)                                      │
│                                                                  │
│ Q3: What is current threshold?                                   │
│ A: get_rule_at_date('VAT-THRESHOLD', today())                   │
│    → Returns: v4 (3.5M LKR)                                      │
└──────────────────────────────────────────────────────────────────┘

AUDIT TRAIL BENEFIT:
┌──────────────────────────────────────────────────────────────────┐
│ SME Question: "Was I required to register in Feb 2024?"          │
│                                                                  │
│ System Answer: "In Feb 2024, threshold was 3.0M (v2).           │
│                 Your revenue: 3.2M > 3.0M → YES, required.      │
│                 Evidence: Gazette 2024-001"                      │
│                                                                  │
│ → Complete compliance proof for tax audit                        │
└──────────────────────────────────────────────────────────────────┘
```

---

## DIAGRAM 11: Dynamic Rule Engine Flow

```
┌───────────────────────────────────────────────────────────────────┐
│          DYNAMIC RULE ENGINE: ZERO-DOWNTIME UPDATE FLOW           │
└───────────────────────────────────────────────────────────────────┘

SCENARIO: IRD Changes VAT Threshold (3M → 3.5M)

OLD APPROACH (v1.0 - Hard-coded):
┌─────────────────────────────────┐
│ Developer edits Python code:    │
│ VAT_THRESHOLD = 3_500_000       │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│ Run tests (10 min)              │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│ Deploy to production            │
│ - Stop server (5 min downtime)  │
│ - Upload new code               │
│ - Restart server                │
└──────────────┬──────────────────┘
               │
               ▼
Total Time: 30 minutes
Downtime: 5-10 minutes
Risk: High (full deployment)

NEW APPROACH (v2.0 - Dynamic):
┌─────────────────────────────────┐
│ Admin updates DB via API:       │
│ POST /api/v2/admin/rules/update │
│ {                               │
│   rule_code: "VAT-THRESHOLD",   │
│   new_logic: {threshold: 3.5M}, │
│   effective_date: "2025-06-01"  │
│ }                               │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│ PostgreSQL Update (2 sec)       │
│ 1. Mark old rule deprecated     │
│ 2. Insert new rule version      │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│ Redis Cache Invalidation        │
│ DELETE rule:VAT-THRESHOLD:active│
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│ Next API Call:                  │
│ predict_vat_dynamic()           │
│ - Loads from DB (cache miss)    │
│ - Gets new threshold: 3.5M      │
│ - Caches for 1 hour             │
│ - Returns updated prediction    │
└─────────────────────────────────┘

Total Time: 2 seconds
Downtime: 0 seconds
Risk: Low (data change only)

ROLLBACK (If Mistake):
┌─────────────────────────────────┐
│ UPDATE regulation_versions      │
│ SET sunset_date = NULL          │
│ WHERE version_id = 3 (old v3)   │
│                                 │
│ DELETE FROM regulation_versions │
│ WHERE version_id = 4 (new v4)   │
└─────────────────────────────────┘
Time to Rollback: 5 seconds
```

---

## DIAGRAM 12: Deployment Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│          MODULE 2 PRODUCTION DEPLOYMENT ARCHITECTURE              │
└───────────────────────────────────────────────────────────────────┘

AWS CLOUD (EKS Cluster)
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │   Load Balancer (ALB)                                     │ │
│  │   - SSL Termination                                       │ │
│  │   - Health checks                                         │ │
│  └───────────────────────────┬───────────────────────────────┘ │
│                              │                                 │
│  ┌───────────────────────────▼───────────────────────────────┐ │
│  │   API Gateway (FastAPI) - 3 Replicas                      │ │
│  │   - JWT validation                                        │ │
│  │   - Rate limiting                                         │ │
│  │   - Request routing                                       │ │
│  └───────┬──────────┬──────────┬──────────┬──────────────────┘ │
│          │          │          │          │                    │
│  ┌───────▼──┐ ┌────▼───┐ ┌────▼───┐ ┌───▼─────┐              │
│  │ Module   │ │Module  │ │Module  │ │Module   │              │
│  │ 2A Pod   │ │2B Pod  │ │2C Pod  │ │2D Pod   │              │
│  │ (VAT)    │ │(Work-  │ │(Reg    │ │(RAG)    │              │
│  │          │ │flow)   │ │Track)  │ │         │              │
│  │ Replicas │ │Replicas│ │Replicas│ │Replicas │              │
│  │ x2       │ │x2      │ │x1      │ │x3       │              │
│  └───────┬──┘ └────┬───┘ └────┬───┘ └───┬─────┘              │
│          │         │          │         │                     │
│          └─────────┴──────────┴─────────┘                     │
│                      │                                         │
│  ┌───────────────────▼───────────────────────────────────────┐ │
│  │   Background Workers (Celery) - 5 Workers                 │ │
│  │   - Daily scraping jobs                                   │ │
│  │   - Change detection                                      │ │
│  │   - Email/SMS notifications                               │ │
│  └───────────────────┬───────────────────────────────────────┘ │
│                      │                                         │
└──────────────────────┼─────────────────────────────────────────┘
                       │
  ┌────────────────────┼────────────────────┐
  │                    │                    │
  ▼                    ▼                    ▼
┌──────────┐    ┌──────────┐      ┌──────────────┐
│PostgreSQL│    │  Redis   │      │  Pinecone    │
│RDS       │    │ElastiCache│      │ (External SaaS)│
│Multi-AZ  │    │Cluster   │      │ Vector DB    │
│          │    │          │      │              │
│Automated │    │5 nodes   │      │7K embeddings │
│Backups   │    │          │      │              │
└──────────┘    └──────────┘      └──────────────┘

MONITORING & LOGGING:
┌──────────────────────────────────────────────────────────────────┐
│ Prometheus (Metrics) → Grafana (Dashboards)                      │
│ - API latency (p50, p95, p99)                                    │
│ - Error rates                                                    │
│ - Cache hit ratio                                                │
│ - Database query times                                           │
│                                                                  │
│ CloudWatch Logs (Centralized)                                    │
│ - Application logs                                               │
│ - Error tracking                                                 │
│ - Audit logs                                                     │
└──────────────────────────────────────────────────────────────────┘

CI/CD PIPELINE:
┌──────────────────────────────────────────────────────────────────┐
│ GitHub Actions                                                   │
│ ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐    │
│ │ Code   │→ │ Test   │→ │ Build  │→ │ Push   │→ │ Deploy │    │
│ │ Push   │  │ (pytest)│  │ Docker │  │ to ECR │  │ to EKS │    │
│ └────────┘  └────────┘  └────────┘  └────────┘  └────────┘    │
└──────────────────────────────────────────────────────────────────┘

SECURITY:
┌──────────────────────────────────────────────────────────────────┐
│ - VPC with private subnets                                       │
│ - Security groups (least privilege)                              │
│ - Secrets in AWS Secrets Manager                                │
│ - IAM roles for pod-level permissions                            │
│ - WAF for API protection                                         │
└──────────────────────────────────────────────────────────────────┘
```

---

## DIAGRAM 13: API Endpoint Structure

```
┌───────────────────────────────────────────────────────────────────┐
│          MODULE 2 API ENDPOINT STRUCTURE                          │
└───────────────────────────────────────────────────────────────────┘

Base URL: https://api.bizpal.lk/v1

┌─────────────────────────────────────────────────────────────────┐
│ SUBMODULE 2A: VAT ELIGIBILITY                                   │
├─────────────────────────────────────────────────────────────────┤
│ POST   /vat/predict                                             │
│        Predict VAT eligibility for SME                          │
│        Input: {sme_id, monthly_revenue[]}                       │
│        Output: {eligible, confidence, urgency}                  │
│                                                                 │
│ GET    /vat/predictions/{sme_id}                                │
│        Get historical VAT predictions                           │
│        Output: List of past predictions                         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ SUBMODULE 2B: TAX WORKFLOWS                                     │
├─────────────────────────────────────────────────────────────────┤
│ POST   /workflows/generate                                      │
│        Generate personalized filing workflow                    │
│        Input: {sme_id, business_type, employees, vat_status}    │
│        Output: {workflow_id, steps[], calendar_url}             │
│                                                                 │
│ GET    /workflows/{workflow_id}                                 │
│        Retrieve specific workflow                               │
│        Output: Full workflow with tasks                         │
│                                                                 │
│ GET    /workflows/{workflow_id}/calendar.ics                    │
│        Download calendar file                                   │
│        Output: iCalendar (.ics) file                            │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ SUBMODULE 2C: REGULATION TRACKING                               │
├─────────────────────────────────────────────────────────────────┤
│ GET    /regulations/alerts                                      │
│        Get recent regulatory alerts                             │
│        Query: ?severity=HIGH&limit=10                           │
│        Output: List of alerts                                   │
│                                                                 │
│ GET    /regulations/alerts/{alert_id}                           │
│        Get specific alert details                               │
│        Output: Full alert with affected SMEs                    │
│                                                                 │
│ POST   /regulations/subscribe                                   │
│        Subscribe to alert notifications                         │
│        Input: {sme_id, channels[SMS, EMAIL]}                    │
│        Output: Subscription confirmation                        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ SUBMODULE 2D: Q&A SYSTEM                                        │
├─────────────────────────────────────────────────────────────────┤
│ POST   /qa/ask                                                  │
│        Ask tax question (multilingual)                          │
│        Input: {question, language}                              │
│        Output: {answer, sources[], confidence}                  │
│                                                                 │
│ GET    /qa/history/{sme_id}                                     │
│        Get past Q&A sessions                                    │
│        Output: List of questions and answers                    │
│                                                                 │
│ POST   /qa/feedback                                             │
│        Submit answer feedback                                   │
│        Input: {session_id, satisfied: true/false}               │
│        Output: Acknowledgment                                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ REAL-TIME FEATURES (v2.0)                                       │
├─────────────────────────────────────────────────────────────────┤
│ GET    /rules/{rule_code}/history                               │
│        Get complete rule version history                        │
│        Output: Timeline of all versions                         │
│                                                                 │
│ GET    /rules/{rule_code}/at-date?date=YYYY-MM-DD              │
│        Get rule as of specific date                             │
│        Output: Historical rule version                          │
│                                                                 │
│ GET    /sme/{sme_id}/compliance-timeline                        │
│        Get personalized compliance timeline                     │
│        Output: {past_rules[], current_rules[], future_rules[]}  │
│                                                                 │
│ WS     /ws/{sme_id}                                             │
│        WebSocket for real-time notifications                    │
│        Push: Rule changes, deadline reminders                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ ADMIN ENDPOINTS (Restricted)                                    │
├─────────────────────────────────────────────────────────────────┤
│ POST   /admin/rules/update                                      │
│        Update tax rule dynamically                              │
│        Auth: Admin JWT required                                 │
│        Input: {rule_code, new_logic, effective_date}            │
│        Output: Success confirmation                             │
│                                                                 │
│ POST   /admin/scrape/trigger                                    │
│        Manually trigger regulation scraping                     │
│        Auth: Admin JWT required                                 │
│        Output: Job ID                                           │
└─────────────────────────────────────────────────────────────────┘

Total Endpoints: 20+
Authentication: JWT Bearer tokens
Rate Limiting: 100 req/min per SME
Response Format: JSON
Error Handling: RFC 7807 Problem Details
```

---

## DIAGRAM 14: State Machine - SME Compliance Journey

```
┌───────────────────────────────────────────────────────────────────┐
│          SME COMPLIANCE STATE MACHINE                             │
└───────────────────────────────────────────────────────────────────┘

┌─────────────────┐
│   REGISTERED    │  (Initial State)
│   SME onboarded │
└────────┬────────┘
         │
         │ Module 2A: Predict VAT
         ▼
    ┌──────────────────────┐
    │ VAT_NOT_ELIGIBLE     │────────┐
    │ Revenue < 3M         │        │
    └──────────────────────┘        │
                                    │
    ┌──────────────────────┐        │
    │ VAT_ELIGIBLE         │        │
    │ Revenue >= 3M        │        │
    │ Deadline: 42 days    │        │
    └────────┬─────────────┘        │
             │                      │
             │ Module 2B: Generate Workflow
             ▼                      │
    ┌──────────────────────┐        │
    │ WORKFLOW_GENERATED   │        │
    │ 12 filing tasks      │        │
    │ Calendar created     │◀───────┘
    └────────┬─────────────┘
             │
             │ User Reviews Workflow
             ▼
    ┌──────────────────────┐
    │ COMPLIANCE_ACTIVE    │
    │ Monitoring deadlines │
    │ Receiving alerts     │
    └────────┬─────────────┘
             │
             ├──────────────────────────┐
             │                          │
             │ Module 2C: Alert        │ User Asks Question
             ▼                          ▼
    ┌──────────────────────┐  ┌──────────────────────┐
    │ REGULATION_ALERT     │  │ QA_SESSION_ACTIVE    │
    │ Rule changed         │  │ Waiting for answer   │
    │ Action required      │  └────────┬─────────────┘
    └────────┬─────────────┘           │
             │                         │ Module 2D: RAG
             │ User Acknowledges       ▼
             ▼                  ┌──────────────────────┐
    ┌──────────────────────┐   │ ANSWER_PROVIDED      │
    │ ALERT_ACKNOWLEDGED   │   │ Citations included   │
    └────────┬─────────────┘   └────────┬─────────────┘
             │                          │
             └──────────┬───────────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │ COMPLIANCE_ACTIVE    │
             │ (Return to monitoring)│
             └────────┬─────────────┘
                      │
                      │ Deadline Approaches
                      ▼
             ┌──────────────────────┐
             │ FILING_DUE_SOON      │
             │ Reminder sent        │
             │ 7 days before        │
             └────────┬─────────────┘
                      │
                      │ SME Files Tax
                      ▼
             ┌──────────────────────┐
             │ FILING_COMPLETED     │
             │ Verified via RAMIS   │
             │ Next deadline: 30d   │
             └────────┬─────────────┘
                      │
                      │ Loop continues...
                      └─────────────────────┐
                                            │
                      ┌─────────────────────┘
                      │
                      ▼
             ┌──────────────────────┐
             │ COMPLIANCE_ACTIVE    │
             └──────────────────────┘

ERROR STATES:
┌──────────────────────┐
│ FILING_MISSED        │ → Send urgent alert
│ Deadline passed      │
└──────────────────────┘

┌──────────────────────┐
│ NON_COMPLIANT        │ → Escalate to Module 4
│ Multiple missed      │    for risk scoring
└──────────────────────┘
```

---

## DIAGRAM 15: Performance Optimization Strategy

```
┌───────────────────────────────────────────────────────────────────┐
│          MODULE 2 PERFORMANCE OPTIMIZATION                        │
└───────────────────────────────────────────────────────────────────┘

LAYER 1: CLIENT-SIDE CACHING
┌─────────────────────────────────┐
│   Browser Cache                 │
│   - Tax workflows: 1 hour       │
│   - Q&A history: 30 min         │
│   - Static rules: 24 hours      │
└──────────────┬──────────────────┘
               │ Cache miss
               ▼

LAYER 2: CDN (CloudFront)
┌─────────────────────────────────┐
│   Edge Locations                │
│   - API responses: 5 min        │
│   - Static assets: 7 days       │
└──────────────┬──────────────────┘
               │ Cache miss
               ▼

LAYER 3: REDIS (In-Memory Cache)
┌─────────────────────────────────┐
│   Application Cache             │
│   - Active rules: 1 hour        │
│   - VAT predictions: 10 min     │
│   - Workflow templates: 6 hours │
│   - Q&A sessions: 5 min         │
└──────────────┬──────────────────┘
               │ Cache miss
               ▼

LAYER 4: DATABASE QUERY OPTIMIZATION
┌─────────────────────────────────┐
│   PostgreSQL                    │
│   - Indexes on FK columns       │
│   - Materialized views          │
│   - Query plan analysis         │
│   - Connection pooling (100)    │
└──────────────┬──────────────────┘
               │
               ▼

LAYER 5: ASYNC PROCESSING
┌─────────────────────────────────┐
│   Celery Task Queue             │
│   - Daily scraping (async)      │
│   - Bulk notifications (async)  │
│   - Embedding generation (async)│
│   - Report generation (async)   │
└─────────────────────────────────┘

PERFORMANCE TARGETS:
┌──────────────────────────────────────────────────────────────────┐
│ Endpoint                  │ Target Latency │ Cache Hit Rate     │
├──────────────────────────────────────────────────────────────────┤
│ /vat/predict              │ <100ms         │ 85%                │
│ /workflows/generate       │ <1 second      │ 70%                │
│ /qa/ask                   │ <2 seconds     │ 50%                │
│ /regulations/alerts       │ <200ms         │ 95%                │
│ /rules/history            │ <300ms         │ 90%                │
└──────────────────────────────────────────────────────────────────┘

MONITORING:
┌──────────────────────────────────────────────────────────────────┐
│ Metric                    │ Alert Threshold                      │
├──────────────────────────────────────────────────────────────────┤
│ API p95 latency           │ >500ms                               │
│ Cache hit rate            │ <80%                                 │
│ Database connections      │ >90/100                              │
│ Error rate                │ >1%                                  │
│ Queue backlog             │ >1000 jobs                           │
└──────────────────────────────────────────────────────────────────┘
```

---

## CONCLUSION

**Total Diagrams:** 15 comprehensive visualizations  
**Coverage:** Complete Module 2 architecture from concept to deployment  
**Use Cases:**
- Thesis documentation (Chapter 4: System Design)
- Viva presentation slides
- Team onboarding and training
- Technical design reviews
- System maintenance documentation

**Diagram Source:** ASCII art (portable, version-controllable, thesis-ready)

---

**Module 2 Visual Diagrams Complete! 🎨**
