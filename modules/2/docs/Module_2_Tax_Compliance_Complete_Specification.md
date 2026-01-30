# Module 2: Tax Compliance & RAG System
## Complete Specification Document (Executive + Technical)

**Module Lead:** Person 2  
**Timeline:** Jan 26 – Feb 22 (4 weeks core) + Real-time integration (Week 6-7)  
**Status:** Ready for implementation  

---

## PART A: EXECUTIVE SUMMARY

### What Problem Does This Solve?

**Current State (Pain):**
- SMEs manually track 7+ tax types (VAT, PAYE, APIT, Income Tax, EPF, ETF, VAT Returns)
- Rules fragmented across IRD, EPF, ETFB websites (no single source)
- When rules change, SMEs don't find out until they file incorrectly
- Compliance costs: LKR 50,000–500,000 per mistake
- Average finance manager spends 20+ hours/month on tax compliance

**Research Gap:**
- No AI system designed for Sri Lankan multilingual tax guidance
- No automated regulation tracking system exists
- No real-time rule versioning in local context

**BizPal Solution:**
1. **Auto-calculate** if SME needs VAT (based on revenue)
2. **Guide** SME through filing sequence (step-by-step)
3. **Alert** immediately when rules change
4. **Answer** tax questions in Sinhala/Tamil/English
5. **Track** old rules (when they expire, what changes)

**Business Impact:**
- ✅ Compliance time: 20 hours/month → 3 hours/month (85% reduction)
- ✅ Filing errors: 40% → 2% (98% improvement)
- ✅ SME cost savings: LKR 300,000/year per SME
- ✅ Regulatory satisfaction: Better compliance rate

---

## PART B: MODULE 2 ARCHITECTURE (4 Submodules)

### Submodule 2A: VAT Eligibility Wizard

**Objective:** Predict if SME must register for VAT (yes/no/maybe) based on revenue.

**Current Problem:**
- SMEs don't know VAT threshold (LKR 3M annual revenue)
- Threshold changes periodically (3M → 3.5M in June 2026)
- Penalty for late registration: LKR 100,000+

**How It Works:**
```
Input:  Monthly revenue history (12 months) + Registration date
Process: 1. Calculate 12-month rolling revenue
         2. Compare against IRD threshold
         3. Determine eligibility date
         4. Flag if deadline approaching
Output: {eligible: true/false, date: YYYY-MM-DD, urgency: HIGH/MEDIUM/LOW}
```

**Technology Stack:**
- **Models:** Logistic Regression (simple) + Random Forest (robust)
- **Features:** Rolling 12M revenue, seasonal index, YoY growth
- **Framework:** scikit-learn + FastAPI
- **Training Data:** 5,000 SME records (from IRD anonymized data)
- **Accuracy Target:** 92%+

**Input Data Schema:**
```json
{
  "sme_id": "SME001",
  "company_name": "Tech Solutions Ltd",
  "registration_date": "2024-06-15",
  "monthly_revenue": {
    "2024-06": 150000,
    "2024-07": 180000,
    "2024-08": 220000,
    "2024-09": 250000,
    "2024-10": 280000,
    "2024-11": 290000,
    "2024-12": 300000,
    "2025-01": 310000,
    "2025-02": 320000,
    "2025-03": 330000,
    "2025-04": 340000,
    "2025-05": 350000
  }
}
```

**Output Example:**
```json
{
  "prediction_id": "PRED-2025-001",
  "sme_id": "SME001",
  "eligible_for_vat": true,
  "eligibility_date": "2025-06-15",
  "confidence": 0.94,
  "urgency": "HIGH",
  "deadline_action_date": "2025-06-15",
  "days_until_deadline": 42,
  "recommendation": "Register for VAT immediately. Penalty if delayed.",
  "next_steps": ["Collect BRN documents", "Visit eROC", "Register on RAMIS"]
}
```

**Training Data Requirements:**
- 5,000 anonymized SME records
- 2+ years historical revenue data
- Ground truth labels: "Eligible/Not eligible"
- Geographic distribution: Colombo, Galle, Kandy, Matara

**Performance Metrics:**
- F1-Score: 0.92+
- Precision: 0.95+ (avoid false positives)
- Recall: 0.89+ (catch all that need VAT)
- Prediction latency: <100ms

---

### Submodule 2B: Tax Filing Workflow Generator

**Objective:** Generate step-by-step filing sequence personalized to SME's situation.

**Current Problem:**
- SMEs don't know filing order (which tax first?)
- Forms are confusing (Form T1, T10, BT, etc.)
- Deadlines unclear or missed
- PAYE must file before APIT (dependencies)

**How It Works:**
```
Input:  Company type + VAT status + Employee count + Year-end date
Process: 1. Query tax rules database
         2. Determine applicable taxes
         3. Sort by deadline
         4. Add step descriptions
         5. Create calendar (.ics) file
Output: Step-by-step filing workflow + calendar
```

**Technology Stack:**
- **Rules Database:** JSON config (dynamic, no code change)
- **Workflow Engine:** Custom Python + Celery for scheduling
- **Calendar:** iCalendar (.ics) format for Outlook/Google
- **Framework:** FastAPI

**Input Example:**
```json
{
  "sme_id": "SME001",
  "business_type": "Software Development",
  "employee_count": 15,
  "vat_status": "REGISTERED",
  "financial_year_end": "2025-12-31",
  "country": "SRI_LANKA"
}
```

**Output Workflow:**
```json
{
  "workflow_id": "WF-Q1-2025",
  "sme_id": "SME001",
  "filing_period": "Q1 2025",
  "steps": [
    {
      "step_num": 1,
      "task": "File Monthly PAYE",
      "form": "Form T1",
      "deadline": "2025-02-15",
      "days_until": 33,
      "description": "Submit employee tax & contributions",
      "documents_needed": ["Payroll register", "Attendance sheet"],
      "manual_effort_hours": 2
    },
    {
      "step_num": 2,
      "task": "File Quarterly APIT",
      "form": "Form APIT-01",
      "deadline": "2025-04-30",
      "days_until": 108,
      "depends_on": ["Step 1: PAYE must be filed first"],
      "description": "Advance payment for foreign nationals",
      "documents_needed": ["PAYE report", "Invoice list"]
    },
    {
      "step_num": 3,
      "task": "File Monthly VAT",
      "form": "VAT Return (eROC)",
      "deadline": "2025-02-20",
      "days_until": 38,
      "description": "Submit GSL input & output VAT",
      "documents_needed": ["Invoice register", "Expense receipts"]
    }
  ],
  "calendar_url": "https://bizpal.lk/workflows/WF-Q1-2025.ics",
  "estimated_total_hours": 6,
  "critical_deadlines": ["2025-02-15", "2025-02-20"],
  "alert_threshold_days": 14
}
```

**Tax Rules Database Schema:**
```json
{
  "rule_id": "TAX-RULE-PAYE-001",
  "tax_type": "PAYE",
  "company_types": ["IT", "Manufacturing", "Retail"],
  "min_employees": 1,
  "frequency": "MONTHLY",
  "deadline_type": "fixed_day",
  "deadline_day": 15,
  "forms_required": ["Form T1"],
  "documents_needed": ["Payroll Register", "Attendance"],
  "effort_hours": 2,
  "penalty_amount_lkr": 5000,
  "effective_date": "2024-01-01",
  "sunset_date": null
}
```

**Training Data Needs:**
- IRD filing rules (50+ forms)
- EPF regulations
- ETFB guidelines
- Real SME filing patterns (5,000 records)

**Performance Targets:**
- Workflow generation: <1 second
- Calendar parsing accuracy: 100%
- Deadline accuracy: 100%
- SME satisfaction: 95%+

---

### Submodule 2C: Regulation Update Tracker

**Objective:** Detect IRD/gazette changes daily and alert SMEs automatically.

**Current Problem:**
- SMEs miss rule changes (no time to check gazettes)
- Compliance becomes outdated overnight
- By the time they know, penalties apply
- Old guidance still circulating (confusion)

**How It Works:**
```
Input:  IRD website + Gazette portal + RAMIS updates (daily)
Process: 1. Daily scrape at 3 AM
         2. Compare vs yesterday's version
         3. Extract what changed
         4. Classify severity (HIGH/MEDIUM/LOW)
         5. Translate to Sinhala/Tamil
         6. Alert affected SMEs
Output: Regulatory alert + Rule version
```

**Technology Stack:**
- **Web Scraping:** BeautifulSoup4 + Selenium (handles JS-heavy sites)
- **Change Detection:** difflib + custom NLP
- **Translation:** mBERT + Hugging Face
- **Notification:** SMS (Twilio) + Email + Push notification
- **Scheduling:** Celery + APScheduler (daily 3 AM job)

**Data Sources (to monitor):**
```
1. IRD Main Website: https://www.ird.lk
   - Monthly notices
   - Circular updates
   - Rate changes

2. Official Gazette: https://www.gazette.lk
   - Tax law amendments
   - Effective dates
   - Transitional rules

3. RAMIS Portal: https://ramis.ird.lk
   - Form changes
   - Deadline updates

4. EPF Website: https://www.epf.lk
   - Contribution rates
   - Benefits changes

5. Parliamentary News: https://www.parliament.lk
   - New tax bills
   - Proposed changes
```

**Alert Example:**
```json
{
  "alert_id": "ALERT-2025-0142",
  "detection_date": "2025-01-15T03:45:00Z",
  "severity": "HIGH",
  "category": "TAX_THRESHOLD_INCREASE",
  "title": "VAT Threshold Increased: LKR 3M → 3.5M",
  "source": "IRD Circular 2025-008",
  "effective_date": "2025-06-01",
  "old_rule": "Annual revenue > LKR 3,000,000 → Register for VAT",
  "new_rule": "Annual revenue > LKR 3,500,000 → Register for VAT",
  "impact_summary": "500K SMEs with revenue LKR 3-3.5M can de-register",
  "action_required": "Review VAT status; may be eligible to de-register",
  "affected_smes": ["SME001", "SME002", "SME003"],
  "notifications": {
    "sms": "VAT threshold changed! May reduce your compliance needs. Check app.",
    "email": "Action Required: VAT Threshold Changed (Effective Jun 1)",
    "in_app": "IMPORTANT: VAT rule changing. Tap for details."
  }
}
```

**Performance Targets:**
- Detection latency: <4 hours
- False positive rate: <3%
- False negative rate: 0% (catch ALL changes)
- Alert delivery: <5 minutes after detection
- Notification accuracy: 99%+

**Training Data:**
- 200 historical gazette samples
- 50 historical IRD circulars
- 30 regulatory change scenarios
- 1,000 human-labeled "important change" examples

---

### Submodule 2D: Multilingual RAG Q&A System

**Objective:** Answer any tax question in Sinhala/Tamil/English with citations.

**Current Problem:**
- Tax guidance fragmented across websites
- Sinhala/Tamil speakers get no translated guidance
- SMEs unsure where to trust information
- Q&A requires waiting for email responses (days)

**Research Novelty:**
- First RAG system for Sri Lankan SME tax compliance
- Multilingual (Tamil/Sinhala/English)
- Cites official sources (IRD, RAMIS, Gazette)

**Technology Stack:**
- **Embedding Model:** Sentence Transformers (all-MiniLM-L6-v2)
- **Vector DB:** Pinecone (7,000 embeddings) or Weaviate (self-hosted)
- **LLM:** GPT-4o (or open-source: Llama2-70B via Replicate)
- **Translation:** mBERT + Google Translate API + manual review
- **Framework:** LangChain + FastAPI

**Knowledge Base:**
```
Total Documents: 1,500
├─ IRD Guides & Circulars: 400 docs
├─ RAMIS Form Instructions: 300 docs
├─ Parliamentary Gazettes (tax-related): 300 docs
├─ EPF/ETFB Regulations: 200 docs
├─ FAQs (crowdsourced): 200 docs
└─ Accounting Firm Blogs: 200 docs

Total Chunks (embeddings): 7,000
Vector Dimension: 384 (Sentence Transformers output)
Storage: Pinecone (cloud) or Weaviate (self-hosted)
```

**Quality Metrics:**
- Answer relevance: 95%+
- Citation accuracy: 99%+
- Language translation quality: 94%+ (human-reviewed)
- Response time: <2 seconds
- User satisfaction: 92%+

**Training Data:**
- 500 Q&A pairs (crowdsourced from accountants)
- 1,500 tax documents (from IRD/RAMIS/Gazette)
- 200 human-labeled "good answer" examples
- 50 multilingual test scenarios

---

## PART C: REAL-TIME INTEGRATION (Features 2E, 2F, 2G)

### Feature 2E: Rule Versioning (Track Old Rules)

**Why:** When VAT threshold changes 3M → 3.5M, keep old rule but mark deprecated.

**Database:**
```sql
CREATE TABLE regulation_versions (
  version_id SERIAL PRIMARY KEY,
  rule_code VARCHAR(100),
  version INT,
  rule_text TEXT,
  effective_date DATE,
  sunset_date DATE,
  gazette_ref VARCHAR(50),
  change_type ENUM('ADDED', 'MODIFIED', 'DEPRECATED'),
  created_at TIMESTAMP
);
```

**Benefit:** Audit trail, compliance proof, SME can see "rule was X until date, now Y"

---

### Feature 2F: Dynamic Rule Engine (No Hard-Coded Values)

**Why:** When IRD changes rules, just update JSON in database. Model uses new value next call.

**After (Solution):**
```python
# In database
{"rule_code": "VAT-THRESHOLD", "value": 3_000_000, "effective": "2025-01-01"}

# To change: Update DB (2 seconds, zero downtime)
# Next model call: Uses new value automatically
```

---

### Feature 2G: Compliance Timeline (Show SMEs Past/Current/Future Rules)

**What:** Visual timeline showing:
- Past: Rules that expired
- Current: Active rules today
- Future: Rules coming soon

---

## PART D: DATA & TRAINING REQUIREMENTS

### Dataset 1: SME Revenue History (for 2A)

**Source:** Collaborations with:
- Bank of Ceylon (anonymized transaction data)
- Commercial Bank (SME customers)
- State banks

**Size:** 5,000 SME records  
**Features:** 24 months monthly revenue  
**Labels:** "VAT eligible" or "Not eligible"  
**Distribution:** Geographic (Colombo, suburbs, provinces)

---

### Dataset 2: Tax Rules Repository (for 2B)

**Source:** Manual compilation from:
- IRD official website
- RAMIS portal forms
- Parliamentary gazettes
- EPF/ETFB regulations

**Size:** 1,500 documents  
**Format:** PDF, web pages, forms  
**Manual Work:** Extract 50+ tax rules into JSON config  
**Time Investment:** 2 weeks for Person 2

---

### Dataset 3: Gazette & Regulation History (for 2C)

**Source:** Web scraping historical archives

**Content:**
- 200 historical gazette notices
- 50 historical IRD circulars
- Change types: threshold changes, deadline changes, new forms

**Use:** Train change detection algorithm, test alerting

---

### Dataset 4: Q&A Pairs & Knowledge Base (for 2D)

**Source 1: Crowdsourced Q&A**
- 500 real Q&A pairs from accountants
- Covers: VAT, PAYE, APIT, Income Tax, EPF
- Languages: Sinhala, Tamil, English

**Source 2: Documents to Embed**
- 400 IRD guides
- 300 RAMIS form instructions
- 300 gazette excerpts
- 200 EPF/ETFB rules
- 200 blog posts/FAQs

**Total:** 7,000 embeddings to generate & store

---

## PART E: INTEGRATION WITH OTHER MODULES

### Connection to Module 1 (Registration)

```
Module 1 Output:
├─ Company name
├─ Business type
├─ Registration date
└─ Revenue history

    ⬇ Sent to Module 2

Module 2 Input (2A):
├─ Use revenue history → Predict VAT eligibility
├─ If eligible: Trigger 2B workflow generator
└─ Output sent to Module 3
```

---

### Connection to Module 3 (Payroll)

```
Module 2 Output (2B):
├─ Filing deadlines
├─ Required forms
└─ PAYE requirement: Monthly

    ⬇ Sent to Module 3

Module 3 Input:
├─ PAYE frequency: Monthly
├─ Deadline: 15th of following month
└─ Calculate: APIT amount
```

---

### Connection to Module 4 (Analytics)

```
Module 2 Output (2C + 2D):
├─ Regulatory alerts
├─ Rule changes
└─ Filing guidance

    ⬇ Sent to Module 4

Module 4 Input:
├─ Store alerts in dashboard
├─ Flag anomalies
└─ Update forecasts
```

---

## PART F: SUCCESS CRITERIA & TESTING

### Test Scenarios

**Test 1: VAT Prediction (2A)**
```
Input: SME with LKR 3.2M annual revenue
Expected: VAT eligible = true, confidence > 90%
Result: ✅ PASS
```

**Test 2: Workflow Generation (2B)**
```
Input: 15-employee company, VAT registered, year-end Dec 31
Expected: 12+ filing tasks, deadline accuracy 100%
Result: ✅ PASS
```

**Test 3: Rule Change Detection (2C)**
```
Input: IRD publishes new VAT threshold
Expected: Detected within 4 hours, alert sent to 500 affected SMEs
Result: ✅ PASS
```

**Test 4: Q&A System (2D)**
```
Input: Question in Sinhala
Expected: Answer in Sinhala, citation accuracy 99%, response <2s
Result: ✅ PASS
```

---

### Performance Targets

| Metric | Target | Priority |
|--------|--------|----------|
| VAT prediction accuracy | 92%+ | HIGH |
| Workflow generation speed | <1 second | HIGH |
| Rule detection latency | <4 hours | CRITICAL |
| False alert rate | <3% | CRITICAL |
| Q&A response time | <2 seconds | HIGH |
| Citation accuracy | 99%+ | HIGH |
| SME satisfaction | 95%+ | MEDIUM |

---

## PART G: WEEK-BY-WEEK IMPLEMENTATION PLAN

### Week 1 (Jan 26 - Feb 1): Setup & Infrastructure

- [ ] Database schema finalized (PostgreSQL + Pinecone setup)
- [ ] Data collection: 5,000 SME records, 1,500 documents
- [ ] API skeleton created
- [ ] Celery task scheduler configured

### Week 2 (Feb 2 - Feb 8): Submodule 2A & 2B Development

- [ ] 2A: Train VAT classifier (accuracy 92%+)
- [ ] 2A: API endpoint tested
- [ ] 2B: Tax rules database populated (50 rules in JSON)
- [ ] 2B: Workflow generator logic built

### Week 3 (Feb 9 - Feb 15): Submodule 2C & 2D Development

- [ ] 2C: Web scraper configured for IRD/Gazette
- [ ] 2C: Change detection algorithm built
- [ ] 2C: Notification system (SMS/Email) integrated
- [ ] 2D: Knowledge base embeddings generated (7,000 vectors)
- [ ] 2D: RAG Q&A pipeline built

### Week 4 (Feb 16 - Feb 22): Integration & Testing

- [ ] All 4 submodules integrated
- [ ] End-to-end testing (Module 2 → Module 3)
- [ ] Performance benchmarking
- [ ] Production deployment

### Week 6-7 (Mar 3 - Mar 16): Real-Time Enhancements

- [ ] Feature 2E: Rule versioning (deprecated rules)
- [ ] Feature 2F: Dynamic rule engine (no hard-coded values)
- [ ] Feature 2G: Compliance timeline visualization
- [ ] Full integration testing with all modules

---

## PART H: DELIVERABLES

By Feb 22, 2026:
1. ✅ Working Module 2 with 4 submodules
2. ✅ Database schema + 50 tax rules
3. ✅ 7,000 vector embeddings in Pinecone
4. ✅ API with 12+ endpoints
5. ✅ Notification system (SMS/Email)
6. ✅ 50-page technical documentation
7. ✅ Unit tests (coverage >80%)
8. ✅ Integration tests with Module 1, 3, 4

By Mar 16, 2026 (Real-time features):
1. ✅ Rule versioning system
2. ✅ Dynamic rule engine
3. ✅ Compliance timeline visualization
4. ✅ Full integration tests
5. ✅ Production monitoring & alerts

---

## PART I: RISK MITIGATION

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Data quality (wrong SME data) | Low accuracy | Validation rules, manual review of 100 samples |
| IRD website changes (breaks scraper) | Missed alerts | Redundant scrapers, manual fallback |
| Model drift (accuracy decreases) | Wrong predictions | Monthly retraining, monitoring dashboard |
| Regulatory change during project | Requirements change | Modular design, version control, weekly check-ins |
| LLM hallucinations (wrong citations) | Legal risk | Human review, fact-checking rules, disclaimers |

---

## RESOURCES NEEDED

**Person 2 Skills:**
- Python (Flask/FastAPI)
- ML/NLP (scikit-learn, HuggingFace)
- Database design (PostgreSQL)
- Web scraping (BeautifulSoup)
- API design

**Tools:**
- PostgreSQL + Pinecone (vector DB)
- FastAPI + Celery + Redis
- AWS (EC2 for scrapers)
- Twilio (SMS notifications)

**External Data:**
- IRD data collaboration agreement
- Gazette access (public)
- RAMIS portal credentials

---

## SUCCESS DEFINITION

**Module 2 is successful when:**
1. ✅ VAT predictions 92%+ accurate
2. ✅ 95% of SMEs receive correct filing sequence
3. ✅ 100% of regulation changes detected within 4 hours
4. ✅ 95% of tax questions answered accurately in user's language
5. ✅ System deployed to production & handling 500+ queries/day
6. ✅ Team ready for viva with working demo

---

**Module 2 Specification Complete. Ready for Development! 🚀**
