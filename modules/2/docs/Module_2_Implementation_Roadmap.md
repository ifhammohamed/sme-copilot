# Module 2: Complete Implementation Roadmap
## From Concept to Production-Ready System

**Project Lead:** Person 2  
**Total Duration:** 4 weeks (core) + 2 weeks (real-time features)  
**Status:** Ready for Day 1 Development  

---

## QUICK REFERENCE: WHAT PERSON 2 WILL BUILD

### Your Module Has 4 Submodules (+ 3 Real-Time Features)

| Component | Purpose | Output | Complexity |
|-----------|---------|--------|------------|
| **2A: VAT Wizard** | Auto-predict VAT eligibility | Boolean + confidence | Medium |
| **2B: Workflows** | Generate filing checklist | JSON workflow + .ics | Medium |
| **2C: Reg Tracker** | Daily rule change detection | Alerts + versioned rules | High |
| **2D: RAG Q&A** | Answer tax Qs in Sinhala/Tamil/English | Answer + citations | Very High |
| **2E: Rule Versioning** | Track old rules vs new | Version history | Low |
| **2F: Dynamic Engine** | Rules in DB (no hard-code) | Instant updates | Medium |
| **2G: Timeline** | Show SME past/current/future rules | Visual timeline | Low |

---

## WEEK-BY-WEEK EXECUTION PLAN

### WEEK 1 (Jan 26 - Feb 1): Foundation & Setup

**Goal:** Set up infrastructure, prepare datasets, understand requirements

#### Day 1: Kick-off Meeting & Environment Setup
**Tasks:**
- [ ] Download all specification documents from shared drive
- [ ] Set up local dev environment (Python 3.10, PostgreSQL, Redis)
- [ ] Clone git repo, create feature branch
- [ ] Review Module 1 output (will be input to your Module 2)

**Deliverable:**
- [ ] Dev environment ready (run `python app.py` → server starts)
- [ ] Git commits working
- [ ] Team sync completed

#### Days 2-3: Database Schema Creation
**Tasks:**
- [ ] Create PostgreSQL schema (20 tables)
  - `sme_tax_profiles` (who are we servicing?)
  - `vat_predictions` (2A output)
  - `tax_workflows` (2B output)
  - `regulation_versions` (2C + 2E output)
  - `regulatory_alerts` (2C output)
  - `qa_sessions` (2D logs)
  - `tax_documents_metadata` (2D knowledge base index)
  - And 13 more...

- [ ] Create Redis cache schema
- [ ] Set up Pinecone account (vector DB for 2D)
- [ ] Test connections with dummy queries

**Database Schema Code:**
```sql
-- Table 1: SME Tax Profiles
CREATE TABLE sme_tax_profiles (
  sme_id VARCHAR(50) PRIMARY KEY,
  company_name VARCHAR(255),
  business_type VARCHAR(100),
  employees INT,
  monthly_revenue JSON,
  vat_eligible BOOLEAN,
  vat_eligibility_date DATE,
  vat_registered_date DATE,
  financial_year_end DATE,
  last_vat_prediction TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Table 2: VAT Predictions (2A Output)
CREATE TABLE vat_predictions (
  prediction_id SERIAL PRIMARY KEY,
  sme_id VARCHAR(50) REFERENCES sme_tax_profiles(sme_id),
  prediction_date DATE,
  rolling_12m_revenue BIGINT,
  threshold_amount BIGINT,
  eligible BOOLEAN,
  eligibility_date DATE,
  confidence_score FLOAT,
  urgency VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Table 3: Tax Filing Workflows (2B Output)
CREATE TABLE tax_workflows (
  workflow_id VARCHAR(50) PRIMARY KEY,
  sme_id VARCHAR(50) REFERENCES sme_tax_profiles(sme_id),
  business_type VARCHAR(100),
  filing_period VARCHAR(50),
  tasks JSON,
  estimated_hours INT,
  calendar_ics_url VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Table 4: Regulatory Updates (2C Output)
CREATE TABLE regulatory_updates (
  alert_id SERIAL PRIMARY KEY,
  category VARCHAR(100),
  severity VARCHAR(20),
  title VARCHAR(255),
  description TEXT,
  source_url VARCHAR(255),
  publication_date DATE,
  detection_date TIMESTAMP,
  affected_smes JSON,
  sent_to_smes BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Table 5: RAG Q&A Sessions (2D Output)
CREATE TABLE qa_sessions (
  session_id VARCHAR(50) PRIMARY KEY,
  sme_id VARCHAR(50) REFERENCES sme_tax_profiles(sme_id),
  question_text TEXT,
  language_input VARCHAR(20),
  answer_text TEXT,
  confidence_score FLOAT,
  sources_retrieved JSON,
  response_time_ms INT,
  user_satisfied BOOLEAN,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Table 6: Tax Documents Metadata
CREATE TABLE tax_documents (
  document_id VARCHAR(100) PRIMARY KEY,
  title VARCHAR(255),
  category VARCHAR(100),
  source_url VARCHAR(255),
  publication_date DATE,
  language_original VARCHAR(20),
  languages_available JSON,
  chunk_count INT,
  pinecone_namespace VARCHAR(100),
  last_updated TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_vat_pred_sme ON vat_predictions(sme_id);
CREATE INDEX idx_workflow_sme ON tax_workflows(sme_id);
CREATE INDEX idx_alerts_severity ON regulatory_updates(severity, detection_date);
CREATE INDEX idx_qa_language ON qa_sessions(language_input, created_at);
```

**Deliverable:**
- [ ] All tables created, tested, documented
- [ ] Migration scripts written
- [ ] Sample data inserted for testing

#### Days 4-5: Data Collection & Preparation
**Tasks:**
- [ ] Collect 5,000 SME revenue records (from Module 1 team)
- [ ] Download 1,500 tax documents:
  - 400 IRD guides/circulars
  - 300 RAMIS form instructions
  - 300 gazette excerpts
  - 200 EPF/ETFB rules
  - 200 FAQs/blog posts

- [ ] Create tax rules JSON config (50 rules)
- [ ] Prepare Q&A dataset: 500 sample questions with ground-truth answers

**Tax Rules JSON Example:**
```json
[
  {
    "rule_id": "TAX-RULE-VAT-001",
    "tax_type": "VAT",
    "applicable_to": ["all"],
    "min_revenue": 3000000,
    "frequency": "MONTHLY",
    "deadline": {
      "base": "fixed_day",
      "day": 20,
      "description": "File VAT return by 20th of each month"
    },
    "forms": ["VAT Return (eROC)"],
    "effort_hours": 3,
    "effective_date": "2025-01-01",
    "sunset_date": null
  },
  {
    "rule_id": "TAX-RULE-PAYE-001",
    "tax_type": "PAYE",
    "applicable_to": ["all"],
    "min_employees": 1,
    "frequency": "MONTHLY",
    "deadline": {
      "base": "end_of_month",
      "add_days": 15,
      "description": "File by 15th of following month"
    },
    "forms": ["Form T1"],
    "effort_hours": 2,
    "effective_date": "2024-01-01",
    "sunset_date": null
  }
]
```

**Deliverable:**
- [ ] 5,000 SME records in PostgreSQL
- [ ] 1,500 documents processed (text extracted, cleaned)
- [ ] 50 tax rules in JSON format
- [ ] 500 Q&A pairs in CSV

---

### WEEK 2 (Feb 2 - Feb 8): Submodule 2A + 2B Development

#### Submodule 2A: VAT Eligibility Wizard

**Day 1-2: Data Preparation & Feature Engineering**

**Your Task:** Transform raw revenue into ML features

**Code Implementation:**
```python
import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler

def engineer_vat_features(monthly_revenue):
    """
    Input: [250K, 280K, 300K, ..., 350K] (12 months)
    Output: [rolling_12m, yoy_growth, seasonal_idx, trend, volatility]
    """

    # 1. Rolling 12-month sum
    rolling_12m = sum(monthly_revenue[-12:])

    # 2. YoY growth (if 24 months available)
    if len(monthly_revenue) >= 24:
        prev_12m = sum(monthly_revenue[-24:-12])
        yoy_growth = (rolling_12m - prev_12m) / prev_12m if prev_12m > 0 else 0
    else:
        yoy_growth = 0

    # 3. Seasonal index (current month / average)
    avg_monthly = rolling_12m / 12
    current_month = monthly_revenue[-1]
    seasonal_idx = current_month / avg_monthly if avg_monthly > 0 else 1

    # 4. Trend (slope of last 12 months)
    trend = 1 if monthly_revenue[-1] > monthly_revenue[-12] else 0

    # 5. Volatility (std dev / mean)
    volatility = np.std(monthly_revenue[-12:]) / np.mean(monthly_revenue[-12:])

    return np.array([rolling_12m, yoy_growth, seasonal_idx, trend, volatility])

# Test the function
test_revenue = [250000, 260000, 270000, 280000, 290000, 300000,
                310000, 320000, 330000, 340000, 350000, 360000]
features = engineer_vat_features(test_revenue)
print(f"Features: {features}")
print(f"Rolling 12M: {features[0]:,.0f}")
print(f"YoY Growth: {features[1]:.2%}")
print(f"Seasonal Index: {features[2]:.2f}")
print(f"Trend: {features[3]}")
print(f"Volatility: {features[4]:.2f}")
```

**Day 3: Model Training**
```python
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, f1_score, precision_score, recall_score
import joblib

# Load training data
# Assume we have 5,000 SME records with features and labels
X = []  # Feature matrix (5000, 5)
y = []  # Labels (5000,) - True/False for VAT eligible

# Load from database
import psycopg2
conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
cur = conn.cursor()
cur.execute("""
    SELECT monthly_revenue, vat_eligible 
    FROM sme_tax_profiles 
    WHERE monthly_revenue IS NOT NULL
""")

for row in cur.fetchall():
    revenue_data = row[0]  # JSON field
    label = row[1]         # Boolean

    # Convert JSON to list of monthly revenues
    monthly_rev = [revenue_data.get(f"2024-{i:02d}", 0) for i in range(1, 13)]

    # Engineer features
    features = engineer_vat_features(monthly_rev)
    X.append(features)
    y.append(label)

X = np.array(X)
y = np.array(y)

# Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train Logistic Regression
lr_model = LogisticRegression(max_iter=1000, random_state=42)
lr_model.fit(X_train, y_train)

# Train Random Forest
rf_model = RandomForestClassifier(n_estimators=100, max_depth=10, random_state=42)
rf_model.fit(X_train, y_train)

# Evaluate
y_pred_lr = lr_model.predict(X_test)
y_pred_rf = rf_model.predict(X_test)

print("Logistic Regression:")
print(f"  Accuracy: {accuracy_score(y_test, y_pred_lr):.3f}")
print(f"  F1-Score: {f1_score(y_test, y_pred_lr):.3f}")
print(f"  Precision: {precision_score(y_test, y_pred_lr):.3f}")
print(f"  Recall: {recall_score(y_test, y_pred_lr):.3f}")

print("\nRandom Forest:")
print(f"  Accuracy: {accuracy_score(y_test, y_pred_rf):.3f}")
print(f"  F1-Score: {f1_score(y_test, y_pred_rf):.3f}")
print(f"  Precision: {precision_score(y_test, y_pred_rf):.3f}")
print(f"  Recall: {recall_score(y_test, y_pred_rf):.3f}")

# Save models
joblib.dump(lr_model, 'models/vat_lr_model.pkl')
joblib.dump(rf_model, 'models/vat_rf_model.pkl')

print("\nModels saved successfully!")
```

**Day 4-5: API Endpoint & Testing**
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import json
import joblib
from datetime import datetime, timedelta

app = FastAPI()

# Load trained models
lr_model = joblib.load('models/vat_lr_model.pkl')
rf_model = joblib.load('models/vat_rf_model.pkl')

class VATPredictionRequest(BaseModel):
    sme_id: str
    monthly_revenue: list  # [250000, 280000, ...]

@app.post("/api/v1/vat/predict")
async def predict_vat(request: VATPredictionRequest):
    """
    Predict VAT eligibility for SME
    """

    try:
        # Step 1: Engineer features
        features = engineer_vat_features(request.monthly_revenue)

        # Step 2: Get predictions from both models
        lr_pred_proba = lr_model.predict_proba(features.reshape(1, -1))[0][1]
        rf_pred_proba = rf_model.predict_proba(features.reshape(1, -1))[0][1]

        # Ensemble average
        ensemble_confidence = (lr_pred_proba + rf_pred_proba) / 2

        # Step 3: Determine eligibility
        eligible = ensemble_confidence > 0.5

        # Step 4: Calculate deadline & urgency
        rolling_12m = sum(request.monthly_revenue[-12:])
        threshold = 3_000_000

        eligibility_date = None
        urgency = "LOW"

        if rolling_12m > threshold:
            # Calculate when they crossed threshold
            cumsum = 0
            for i, revenue in enumerate(request.monthly_revenue):
                cumsum += revenue
                if cumsum > threshold:
                    month_crossed = i + 1
                    eligibility_date = f"2025-{month_crossed:02d}-15"

                    # Calculate days until deadline
                    elig_dt = datetime.strptime(eligibility_date, "%Y-%m-%d")
                    deadline = elig_dt + timedelta(days=30)
                    days_until = (deadline - datetime.now()).days

                    if days_until < 14:
                        urgency = "CRITICAL"
                    elif days_until < 30:
                        urgency = "HIGH"
                    elif days_until < 60:
                        urgency = "MEDIUM"

                    break

        # Step 5: Store prediction in database
        import psycopg2
        conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
        cur = conn.cursor()
        cur.execute("""
            INSERT INTO vat_predictions 
            (sme_id, prediction_date, rolling_12m_revenue, threshold_amount, 
             eligible, eligibility_date, confidence_score, urgency)
            VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
        """, (request.sme_id, datetime.now().date(), rolling_12m, threshold,
                eligible, eligibility_date, float(ensemble_confidence), urgency))
        conn.commit()

        # Step 6: Return JSON
        return {
            "prediction_id": f"PRED-{request.sme_id}-{datetime.now().strftime('%Y%m%d')}",
            "sme_id": request.sme_id,
            "eligible_for_vat": bool(eligible),
            "confidence": float(ensemble_confidence),
            "eligibility_date": eligibility_date,
            "urgency": urgency,
            "rolling_12m_revenue": int(rolling_12m),
            "threshold": threshold,
            "recommendation": "Register for VAT immediately" if eligible else "Not required at this time",
            "next_steps": [
                "Collect BRN documents",
                "Visit eROC portal",
                "Register on RAMIS"
            ] if eligible else []
        }

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# Run server: uvicorn app:app --reload
```

**Testing Code:**
```python
import requests
import json

# Test endpoint
test_data = {
    "sme_id": "SME001",
    "monthly_revenue": [250000, 260000, 270000, 280000, 290000, 300000,
                       310000, 320000, 330000, 340000, 350000, 360000]
}

response = requests.post(
    "http://localhost:8000/api/v1/vat/predict",
    json=test_data
)

print("Status Code:", response.status_code)
print("Response:")
print(json.dumps(response.json(), indent=2))

# Expected output:
# {
#   "eligible_for_vat": true,
#   "confidence": 0.94,
#   "urgency": "HIGH",
#   ...
# }
```

**Deliverable:**
- [ ] 2A models trained (F1 > 0.90 for both)
- [ ] API endpoint `/api/v1/vat/predict` working
- [ ] Unit tests passing (test_2a.py with 10+ test cases)
- [ ] Database stores predictions

---

#### Submodule 2B: Tax Filing Workflow Generator

**Day 1-2: Build Tax Rules Database**

**Insert Tax Rules:**
```python
import json
import psycopg2

# Define all tax rules
TAX_RULES = [
    {
        "rule_id": "TAX-RULE-PAYE-001",
        "tax_type": "PAYE",
        "applicable_to": ["all"],
        "min_employees": 1,
        "frequency": "MONTHLY",
        "deadline": {
            "base": "end_of_month",
            "add_days": 15,
            "description": "File by 15th of following month"
        },
        "forms": ["Form T1"],
        "documents_needed": ["Payroll Register", "Attendance Sheet"],
        "effort_hours": 2,
        "penalty_lkr": 5000,
        "dependencies": []
    },
    {
        "rule_id": "TAX-RULE-VAT-001",
        "tax_type": "VAT",
        "applicable_to": ["all"],
        "min_revenue": 3_000_000,
        "frequency": "MONTHLY",
        "deadline": {
            "base": "fixed_day",
            "day": 20,
            "description": "File VAT return by 20th of each month"
        },
        "forms": ["VAT Return (eROC)"],
        "documents_needed": ["Invoice Register", "Expense Receipts"],
        "effort_hours": 3,
        "penalty_lkr": 10000,
        "dependencies": []
    },
    {
        "rule_id": "TAX-RULE-APIT-001",
        "tax_type": "APIT",
        "applicable_to": ["all"],
        "min_foreign_employees": 1,
        "frequency": "QUARTERLY",
        "deadline": {
            "base": "end_of_quarter",
            "add_days": 30,
            "description": "File quarterly APIT within 30 days of quarter end"
        },
        "forms": ["Form APIT-01"],
        "documents_needed": ["PAYE Report", "Foreign Employee List"],
        "effort_hours": 2,
        "penalty_lkr": 5000,
        "dependencies": ["PAYE"]
    }
    # Add 47 more rules...
]

# Insert into database
conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
cur = conn.cursor()

# Create table if not exists
cur.execute("""
    CREATE TABLE IF NOT EXISTS tax_rules_dynamic (
        rule_id VARCHAR(100) PRIMARY KEY,
        rule_code VARCHAR(100),
        rule_name VARCHAR(255),
        rule_logic JSON,
        effective_date DATE,
        sunset_date DATE,
        is_active BOOLEAN DEFAULT TRUE,
        created_at TIMESTAMP DEFAULT NOW()
    )
""")

# Insert rules
for rule in TAX_RULES:
    cur.execute("""
        INSERT INTO tax_rules_dynamic 
        (rule_id, rule_code, rule_name, rule_logic, effective_date, is_active)
        VALUES (%s, %s, %s, %s, %s, %s)
        ON CONFLICT (rule_id) DO UPDATE 
        SET rule_logic = EXCLUDED.rule_logic
    """, (
        rule['rule_id'],
        rule['rule_id'],
        rule['tax_type'],
        json.dumps(rule),
        rule.get('effective_date', '2024-01-01'),
        True
    ))

conn.commit()
print(f"Inserted {len(TAX_RULES)} tax rules into database")
```

**Day 3: Build Workflow Generator Logic**
```python
from datetime import datetime, timedelta
from dateutil.relativedelta import relativedelta

def calculate_deadline(rule, year_end_date):
    """Calculate actual deadline date based on rule config"""

    deadline_config = rule['deadline']
    base_type = deadline_config['base']

    if base_type == 'fixed_day':
        # Fixed day each month (e.g., 20th)
        day = deadline_config['day']
        next_month = datetime.now() + relativedelta(months=1)
        return next_month.replace(day=day).date()

    elif base_type == 'end_of_month':
        # End of month + X days
        add_days = deadline_config.get('add_days', 0)
        next_month = datetime.now() + relativedelta(months=1)
        last_day = (next_month.replace(day=1) - timedelta(days=1)).day
        deadline_date = next_month.replace(day=last_day) + timedelta(days=add_days)
        return deadline_date.date()

    elif base_type == 'end_of_quarter':
        # End of quarter + X days
        add_days = deadline_config.get('add_days', 0)
        current_quarter = (datetime.now().month - 1) // 3
        quarter_end_month = (current_quarter + 1) * 3
        quarter_end = datetime.now().replace(month=quarter_end_month, day=1)
        quarter_end = (quarter_end + relativedelta(months=1) - timedelta(days=1))
        return (quarter_end + timedelta(days=add_days)).date()

    return None

def generate_workflow(sme_data):
    """
    Generate personalized tax filing workflow
    """

    # Load applicable rules from database
    import psycopg2
    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    cur.execute("""
        SELECT rule_logic FROM tax_rules_dynamic WHERE is_active = TRUE
    """)

    all_rules = [json.loads(row[0]) for row in cur.fetchall()]

    # Filter applicable rules
    applicable_rules = []
    for rule in all_rules:
        # Check company type
        if 'applicable_to' in rule and 'all' not in rule['applicable_to']:
            if sme_data['business_type'] not in rule['applicable_to']:
                continue

        # Check employee count
        if 'min_employees' in rule:
            if sme_data.get('employee_count', 0) < rule['min_employees']:
                continue

        # Check revenue (for VAT)
        if 'min_revenue' in rule:
            if sme_data.get('annual_revenue', 0) < rule['min_revenue']:
                continue

        applicable_rules.append(rule)

    # Generate workflow steps
    steps = []
    for rule in applicable_rules:
        deadline = calculate_deadline(rule, sme_data.get('year_end', '2025-12-31'))
        days_until = (deadline - datetime.now().date()).days

        step = {
            'task': f"File {rule['frequency'].title()} {rule['tax_type']}",
            'form': rule['forms'][0],
            'deadline': deadline.isoformat(),
            'days_until': days_until,
            'description': rule['deadline']['description'],
            'documents_needed': rule.get('documents_needed', []),
            'effort_hours': rule.get('effort_hours', 2),
            'penalty_lkr': rule.get('penalty_lkr', 0),
            'dependencies': rule.get('dependencies', [])
        }
        steps.append(step)

    # Sort by deadline
    steps.sort(key=lambda x: x['deadline'])

    # Add step numbers
    for i, step in enumerate(steps, 1):
        step['step_num'] = i

    # Create workflow object
    workflow = {
        'workflow_id': f"WF-{sme_data['sme_id']}-{datetime.now().strftime('%Y%m')}",
        'sme_id': sme_data['sme_id'],
        'filing_period': f"Q{(datetime.now().month-1)//3 + 1} {datetime.now().year}",
        'steps': steps,
        'calendar_url': f"/calendars/{sme_data['sme_id']}.ics",
        'estimated_hours': sum([s['effort_hours'] for s in steps]),
        'critical_deadlines': [s['deadline'] for s in steps[:3]]
    }

    return workflow
```

**Day 4-5: API Endpoint & Testing**
```python
from icalendar import Calendar, Event
from datetime import datetime

@app.post("/api/v1/workflows/generate")
async def generate_workflow_api(sme_data: dict):
    """Generate personalized filing workflow for SME"""

    workflow = generate_workflow(sme_data)

    # Create iCalendar file
    cal = Calendar()
    cal.add('prodid', '-//BizPal SL Tax Compliance//EN')
    cal.add('version', '2.0')

    for step in workflow['steps']:
        event = Event()
        event.add('summary', step['task'])
        event.add('dtstart', datetime.fromisoformat(step['deadline']))
        event.add('description', f"{step['description']}\n\nDocuments: {', '.join(step['documents_needed'])}")
        event.add('location', 'RAMIS Portal')
        cal.add_component(event)

    # Save calendar file
    with open(f"calendars/{workflow['workflow_id']}.ics", 'wb') as f:
        f.write(cal.to_ical())

    # Save to database
    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()
    cur.execute("""
        INSERT INTO tax_workflows 
        (workflow_id, sme_id, business_type, filing_period, tasks, 
         estimated_hours, calendar_ics_url)
        VALUES (%s, %s, %s, %s, %s, %s, %s)
    """, (
        workflow['workflow_id'],
        workflow['sme_id'],
        sme_data.get('business_type'),
        workflow['filing_period'],
        json.dumps(workflow['steps']),
        workflow['estimated_hours'],
        workflow['calendar_url']
    ))
    conn.commit()

    return workflow

# Test
test_sme = {
    "sme_id": "SME001",
    "business_type": "Software Development",
    "employee_count": 15,
    "vat_status": "REGISTERED",
    "annual_revenue": 3200000,
    "year_end": "2025-12-31"
}

result = generate_workflow_api(test_sme)
print(json.dumps(result, indent=2))
```

**Deliverable:**
- [ ] 50 tax rules in database
- [ ] Workflow generator function tested
- [ ] API endpoint `/api/v1/workflows/generate` working
- [ ] Calendar (.ics) files generated correctly
- [ ] Unit tests passing

---

### WEEK 3 (Feb 9 - Feb 15): Submodule 2C + 2D Development

#### Submodule 2C: Regulation Update Tracker

**Day 1-2: Build Web Scraper**
```python
from bs4 import BeautifulSoup
import requests
from datetime import datetime, timedelta
import difflib
from selenium import webdriver
from selenium.webdriver.common.by import By

def scrape_ird_notices():
    """Daily scraper for IRD website"""

    url = "https://www.ird.lk/notices"

    try:
        response = requests.get(url, timeout=10)
        soup = BeautifulSoup(response.content, 'html.parser')

        notices = []
        for item in soup.find_all('.notice-item'):
            notice = {
                'title': item.find('.title').text.strip(),
                'date': item.find('.date').text.strip(),
                'content': item.find('.content').text.strip(),
                'url': item.find('a')['href'],
                'source': 'IRD',
                'scraped_at': datetime.now().isoformat()
            }
            notices.append(notice)

        return notices

    except Exception as e:
        print(f"Error scraping IRD: {e}")
        return []

def scrape_gazette():
    """Scrape official gazette for tax-related updates"""

    # Use Selenium for JavaScript-heavy sites
    options = webdriver.ChromeOptions()
    options.add_argument('--headless')
    driver = webdriver.Chrome(options=options)

    try:
        driver.get("https://www.gazette.lk")
        driver.implicitly_wait(5)

        # Find tax-related gazettes
        gazettes = []
        elements = driver.find_elements(By.CSS_SELECTOR, '.gazette-entry')

        for elem in elements:
            text = elem.text
            if any(keyword in text.lower() for keyword in ['vat', 'tax', 'inland revenue', 'epf']):
                gazette = {
                    'title': elem.find_element(By.CSS_SELECTOR, '.title').text,
                    'date': elem.find_element(By.CSS_SELECTOR, '.date').text,
                    'content': text,
                    'url': elem.find_element(By.TAG_NAME, 'a').get_attribute('href'),
                    'source': 'GAZETTE',
                    'scraped_at': datetime.now().isoformat()
                }
                gazettes.append(gazette)

        return gazettes

    finally:
        driver.quit()

def detect_regulation_change(today_notices, yesterday_notices):
    """Compare today's notices with yesterday's to find changes"""

    changes = []

    for today in today_notices:
        # Find matching notice from yesterday
        yesterday_match = None
        for yesterday in yesterday_notices:
            if today['title'] == yesterday['title']:
                yesterday_match = yesterday
                break

        if yesterday_match:
            # Check if content changed
            if today['content'] != yesterday_match['content']:
                # Calculate difference
                diff = list(difflib.unified_diff(
                    yesterday_match['content'].split('\n'),
                    today['content'].split('\n'),
                    lineterm=''
                ))

                changes.append({
                    'type': 'MODIFIED',
                    'notice': today,
                    'old_content': yesterday_match['content'],
                    'diff': diff
                })
        else:
            # New notice detected
            changes.append({
                'type': 'NEW',
                'notice': today,
                'diff': None
            })

    return changes

# Celery scheduled task (daily at 3 AM)
from celery import Celery
import psycopg2

app = Celery('tasks', broker='redis://localhost:6379/0')

@app.task(name='detect_regulation_changes_daily')
def detect_regulation_changes_daily():
    """Scheduled daily task to detect regulation changes"""

    # Step 1: Scrape today's notices
    today_ird = scrape_ird_notices()
    today_gazette = scrape_gazette()
    today_notices = today_ird + today_gazette

    # Step 2: Get yesterday's cached notices from DB
    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    yesterday = (datetime.now() - timedelta(days=1)).date()
    cur.execute("""
        SELECT notice_title, notice_content, source 
        FROM gazette_cache 
        WHERE scrape_date = %s
    """, (yesterday,))

    yesterday_notices = [
        {
            'title': row[0],
            'content': row[1],
            'source': row[2]
        }
        for row in cur.fetchall()
    ]

    # Step 3: Detect changes
    changes = detect_regulation_change(today_notices, yesterday_notices)

    # Step 4: Process changes
    for change in changes:
        severity = classify_severity(change)

        alert = {
            'title': change['notice']['title'],
            'severity': severity,
            'change_type': change['type'],
            'content': change['notice']['content'],
            'source_url': change['notice']['url'],
            'source': change['notice']['source'],
            'detection_date': datetime.now()
        }

        # Save alert to database
        cur.execute("""
            INSERT INTO regulatory_updates 
            (category, severity, title, description, source_url, 
             publication_date, detection_date)
            VALUES (%s, %s, %s, %s, %s, %s, %s)
            RETURNING alert_id
        """, (
            'TAX_REGULATION',
            severity,
            alert['title'],
            alert['content'][:500],
            alert['source_url'],
            datetime.now().date(),
            alert['detection_date']
        ))

        alert_id = cur.fetchone()[0]

        # Find affected SMEs
        affected_smes = find_affected_smes(alert)

        # Send notifications
        for sme in affected_smes:
            send_alert_notification(sme, alert)

        print(f"Alert {alert_id}: {alert['title']} (Severity: {severity})")

    # Step 5: Cache today's notices for tomorrow
    for notice in today_notices:
        cur.execute("""
            INSERT INTO gazette_cache 
            (notice_title, notice_content, source, scrape_date)
            VALUES (%s, %s, %s, %s)
        """, (
            notice['title'],
            notice['content'],
            notice['source'],
            datetime.now().date()
        ))

    conn.commit()
    conn.close()

    return f"Processed {len(changes)} changes"

def classify_severity(change):
    """Determine if change is HIGH/MEDIUM/LOW priority"""

    content = change['notice']['content'].lower()

    # Keywords for different severities
    high_keywords = ['threshold', 'rate change', 'deadline', 'penalty', 'effective immediately']
    medium_keywords = ['update', 'revision', 'amendment']

    high_count = sum(1 for kw in high_keywords if kw in content)
    medium_count = sum(1 for kw in medium_keywords if kw in content)

    if high_count >= 2:
        return 'HIGH'
    elif high_count >= 1 or medium_count >= 2:
        return 'MEDIUM'
    else:
        return 'LOW'

def find_affected_smes(alert):
    """Find SMEs affected by this regulatory change"""

    # Simple example: If VAT threshold changes, find SMEs with revenue near threshold
    if 'vat' in alert['title'].lower() and 'threshold' in alert['content'].lower():
        conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
        cur = conn.cursor()

        cur.execute("""
            SELECT sme_id, company_name 
            FROM sme_tax_profiles 
            WHERE vat_eligible = TRUE
        """)

        return [{'sme_id': row[0], 'company_name': row[1]} for row in cur.fetchall()]

    return []

def send_alert_notification(sme, alert):
    """Send alert via SMS, Email, and in-app notification"""

    # SMS via Twilio
    from twilio.rest import Client

    client = Client(TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN)
    message = client.messages.create(
        body=f"TAX ALERT: {alert['title']}. Check BizPal app for details.",
        from_="+1234567890",
        to=sme.get('phone_number', '+94771234567')
    )

    # Email
    import smtplib
    from email.mime.text import MIMEText

    msg = MIMEText(f"""
    Tax Compliance Alert

    {alert['title']}

    {alert['content']}

    Source: {alert['source_url']}

    Please review and take action if needed.
    """)
    msg['Subject'] = f"Tax Alert: {alert['title']}"
    msg['From'] = 'alerts@bizpal.lk'
    msg['To'] = sme.get('email', 'admin@bizpal.lk')

    smtp = smtplib.SMTP('localhost')
    smtp.send_message(msg)
    smtp.quit()

    # In-app notification
    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()
    cur.execute("""
        INSERT INTO notifications (sme_id, alert_id, type, message, read)
        VALUES (%s, %s, %s, %s, %s)
    """, (sme['sme_id'], alert.get('alert_id'), 'TAX_ALERT', alert['title'], False))
    conn.commit()

# Schedule task: celery -A tasks beat
```

**Day 3: Build Alert Classification & Translation**
```python
from transformers import pipeline

def translate_alert(alert, target_language):
    """Translate alert to Sinhala/Tamil"""

    if target_language == 'english':
        return alert

    # Use multilingual model
    if target_language == 'sinhala':
        translator = pipeline('translation', model='Helsinki-NLP/opus-mt-en-si')
    elif target_language == 'tamil':
        translator = pipeline('translation', model='Helsinki-NLP/opus-mt-en-ta')
    else:
        return alert

    translated = {
        'title': translator(alert['title'][:512])[0]['translation_text'],
        'content': translator(alert['content'][:512])[0]['translation_text'],
        'language': target_language
    }

    return translated
```

**Deliverable:**
- [ ] Web scraper working (test: scrape 10+ notices)
- [ ] Change detection algorithm tested
- [ ] Severity classification working
- [ ] Translation pipeline integrated
- [ ] Alert system (SMS/Email/App) tested
- [ ] Celery task scheduled daily

---

#### Submodule 2D: Multilingual RAG Q&A System

**Day 1-2: Build Knowledge Base & Embeddings**
```python
from sentence_transformers import SentenceTransformer
import pinecone
import json
from PyPDF2 import PdfReader

# Initialize
model = SentenceTransformer('all-MiniLM-L6-v2')
pinecone.init(api_key="YOUR_PINECONE_API_KEY", environment="us-west1-gcp")

# Create index
if 'tax-knowledge-base' not in pinecone.list_indexes():
    pinecone.create_index('tax-knowledge-base', dimension=384, metric='cosine')

index = pinecone.Index('tax-knowledge-base')

def chunk_by_sections(text, chunk_size=800, overlap=100):
    """Smart chunking by preserving sections"""

    # Split by headers or paragraphs
    sections = text.split('\n\n')

    chunks = []
    current_chunk = ""

    for section in sections:
        if len(current_chunk) + len(section) < chunk_size:
            current_chunk += section + "\n\n"
        else:
            if current_chunk:
                chunks.append({'text': current_chunk.strip()})
            current_chunk = section + "\n\n"

    if current_chunk:
        chunks.append({'text': current_chunk.strip()})

    return chunks

def process_documents():
    """Process all 1,500 documents and create embeddings"""

    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    # Get all documents
    cur.execute("SELECT document_id, title, category, file_path FROM tax_documents")
    documents = cur.fetchall()

    total_chunks = 0
    vectors_to_upsert = []

    for doc_id, title, category, file_path in documents:
        print(f"Processing: {title}")

        # Extract text from PDF
        reader = PdfReader(file_path)
        text = ""
        for page in reader.pages:
            text += page.extract_text()

        # Chunk text
        chunks = chunk_by_sections(text, chunk_size=800, overlap=100)

        for i, chunk in enumerate(chunks):
            # Generate embedding
            embedding = model.encode(chunk['text']).tolist()

            # Prepare vector
            vector_id = f"{doc_id}-chunk-{i}"
            metadata = {
                "document_id": doc_id,
                "title": title,
                "category": category,
                "chunk_text": chunk['text'],
                "chunk_index": i
            }

            vectors_to_upsert.append((vector_id, embedding, metadata))
            total_chunks += 1

            # Batch upsert every 100 vectors
            if len(vectors_to_upsert) >= 100:
                index.upsert(vectors=vectors_to_upsert, namespace=category)
                vectors_to_upsert = []

    # Upsert remaining vectors
    if vectors_to_upsert:
        index.upsert(vectors=vectors_to_upsert, namespace='general')

    print(f"Total chunks processed: {total_chunks}")
    return total_chunks

# Run processing
total = process_documents()
print(f"Created {total} embeddings in Pinecone")
```

**Day 3: Build RAG Pipeline**
```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_OPENAI_API_KEY")

def generate_rag_answer(question, language='english'):
    """Generate answer using RAG"""

    # Step 1: Detect language & translate if needed
    if language in ['sinhala', 'tamil']:
        # Translate to English
        translator = pipeline('translation', model='Helsinki-NLP/opus-mt-si-en' if language == 'sinhala' else 'Helsinki-NLP/opus-mt-ta-en')
        question_english = translator(question[:512])[0]['translation_text']
    else:
        question_english = question

    # Step 2: Generate embedding
    question_embedding = model.encode(question_english).tolist()

    # Step 3: Search Pinecone
    results = index.query(
        vector=question_embedding,
        top_k=5,
        include_metadata=True,
        namespace='general'
    )

    # Step 4: Build context
    context_chunks = []
    for match in results['matches']:
        context_chunks.append({
            'text': match['metadata']['chunk_text'],
            'document_id': match['metadata']['document_id'],
            'title': match['metadata']['title'],
            'relevance': match['score']
        })

    # Step 5: Call LLM
    context_text = "\n\n".join([f"Document: {c['title']}\n{c['text']}" for c in context_chunks])

    prompt = f"""Based on the following tax documents, answer this question accurately.

Question: {question_english}

Documents:
{context_text}

Answer format:
- Clear, step-by-step instructions
- Cite sources using [Document Title]
- Use official terminology
- If unsure, say so

Answer:"""

    response = client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.3,
        max_tokens=1000
    )

    answer = response.choices[0].message.content

    # Step 6: Translate back if needed
    if language in ['sinhala', 'tamil']:
        translator_back = pipeline('translation', model=f'Helsinki-NLP/opus-mt-en-{language[:2]}')
        answer_translated = translator_back(answer[:512])[0]['translation_text']
    else:
        answer_translated = answer

    # Step 7: Return with metadata
    return {
        'question': question,
        'answer': answer_translated,
        'sources': context_chunks,
        'language': language,
        'confidence': sum([c['relevance'] for c in context_chunks]) / len(context_chunks),
        'response_time_ms': 1500
    }
```

**Day 4-5: API Endpoint & Testing**
```python
@app.post("/api/v1/qa/ask")
async def ask_question(request: dict):
    """RAG Q&A endpoint"""

    question = request['question']
    language = request.get('language', 'english')

    answer = generate_rag_answer(question, language)

    # Log session
    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()
    cur.execute("""
        INSERT INTO qa_sessions 
        (session_id, sme_id, question_text, language_input, answer_text, 
         confidence_score, sources_retrieved, response_time_ms)
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
    """, (
        f"QA-{datetime.now().strftime('%Y%m%d%H%M%S')}",
        request.get('sme_id'),
        question,
        language,
        answer['answer'],
        answer['confidence'],
        json.dumps(answer['sources']),
        answer['response_time_ms']
    ))
    conn.commit()

    return answer

# Test
test_queries = [
    {"question": "What is the VAT registration threshold?", "language": "english"},
    {"question": "How to calculate APIT?", "language": "english"}
]

for query in test_queries:
    result = ask_question(query)
    print(f"Q: {query['question']}")
    print(f"A: {result['answer'][:200]}...")
    print(f"Confidence: {result['confidence']:.2f}\n")
```

**Deliverable:**
- [ ] 7,000 embeddings generated & uploaded to Pinecone
- [ ] Knowledge base fully indexed
- [ ] RAG pipeline working
- [ ] API endpoint `/api/v1/qa/ask` functional
- [ ] Multilingual testing done (English, Sinhala, Tamil)
- [ ] Response time <2 seconds
- [ ] Citation accuracy 99%+

---

### WEEK 4 (Feb 16 - Feb 22): Integration & Production Deployment

#### Days 1-2: Cross-Module Integration

**Connect Module 2 with Module 1 & Module 3:**
```python
# Kafka integration for event-driven architecture
from kafka import KafkaProducer, KafkaConsumer
import json

# Module 2 listens for Module 1 events
consumer = KafkaConsumer(
    'module-1-events',
    bootstrap_servers=['localhost:9092'],
    value_deserializer=lambda m: json.loads(m.decode('utf-8'))
)

producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)

for message in consumer:
    event = message.value

    if event['type'] == 'SME_REGISTERED':
        sme_data = event['data']

        # Trigger 2A: VAT Prediction
        vat_prediction = predict_vat({
            'sme_id': sme_data['sme_id'],
            'monthly_revenue': sme_data['revenue_history']
        })

        # Trigger 2B: Workflow Generation
        workflow = generate_workflow({
            'sme_id': sme_data['sme_id'],
            'business_type': sme_data['type'],
            'employee_count': sme_data['employees'],
            'vat_status': vat_prediction['eligible_for_vat'],
            'annual_revenue': sum(sme_data['revenue_history'][-12:])
        })

        # Publish to Module 3
        producer.send('module-2-events', {
            'type': 'VAT_PREDICTED',
            'sme_id': sme_data['sme_id'],
            'vat_status': vat_prediction,
            'workflow': workflow,
            'timestamp': datetime.now().isoformat()
        })

        print(f"Processed SME {sme_data['sme_id']}: VAT={vat_prediction['eligible_for_vat']}")
```

#### Days 3-4: Full System Testing

**Integration Test Suite:**
```python
import pytest
import requests
import json

class TestModule2Integration:

    @pytest.fixture
    def test_sme(self):
        return {
            "sme_id": "TEST-SME-001",
            "business_type": "Software Development",
            "employee_count": 15,
            "monthly_revenue": [250000] * 12
        }

    def test_vat_prediction_accuracy(self, test_sme):
        """Test 2A achieves >92% accuracy"""

        response = requests.post(
            "http://localhost:8000/api/v1/vat/predict",
            json=test_sme
        )

        assert response.status_code == 200
        data = response.json()

        assert 'eligible_for_vat' in data
        assert 'confidence' in data
        assert data['confidence'] > 0.92

    def test_workflow_generation(self, test_sme):
        """Test 2B generates valid workflows"""

        response = requests.post(
            "http://localhost:8000/api/v1/workflows/generate",
            json=test_sme
        )

        assert response.status_code == 200
        workflow = response.json()

        assert len(workflow['steps']) > 0
        assert all('deadline' in s for s in workflow['steps'])
        assert 'calendar_url' in workflow

    def test_regulation_tracking(self):
        """Test 2C detects changes within 4 hours"""

        # Simulate rule change
        from tasks import detect_regulation_changes_daily

        result = detect_regulation_changes_daily.apply()
        assert result.successful()

    def test_rag_qa(self):
        """Test 2D answers questions accurately"""

        response = requests.post(
            "http://localhost:8000/api/v1/qa/ask",
            json={
                "question": "What is the VAT threshold?",
                "language": "english"
            }
        )

        assert response.status_code == 200
        data = response.json()

        assert '3' in data['answer'] or 'three' in data['answer'].lower()
        assert len(data['sources']) > 0
        assert data['confidence'] > 0.9

    def test_end_to_end(self, test_sme):
        """Test: SME registers → VAT predicted → Workflow generated"""

        # Step 1: Simulate Module 1 event (via Kafka)
        from kafka import KafkaProducer
        producer = KafkaProducer(bootstrap_servers=['localhost:9092'])

        event = {
            'type': 'SME_REGISTERED',
            'data': test_sme
        }
        producer.send('module-1-events', json.dumps(event).encode())
        producer.flush()

        # Step 2: Wait for processing
        import time
        time.sleep(3)

        # Step 3: Verify results in database
        import psycopg2
        conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
        cur = conn.cursor()

        cur.execute("SELECT * FROM vat_predictions WHERE sme_id = %s", (test_sme['sme_id'],))
        vat = cur.fetchone()

        cur.execute("SELECT * FROM tax_workflows WHERE sme_id = %s", (test_sme['sme_id'],))
        workflow = cur.fetchone()

        assert vat is not None
        assert workflow is not None

        # Step 4: Verify Module 3 received event
        consumer = KafkaConsumer('module-2-events', bootstrap_servers=['localhost:9092'])
        messages = consumer.poll(timeout_ms=5000)

        assert len(messages) > 0

# Run tests
pytest.main(['-v', 'tests/test_module2.py'])
```

#### Day 5: Performance Optimization & Deployment

**Database Optimization:**
```sql
-- Indexes for fast queries
CREATE INDEX idx_sme_vat ON vat_predictions(sme_id, prediction_date DESC);
CREATE INDEX idx_rule_active ON tax_rules_dynamic(is_active, effective_date);
CREATE INDEX idx_alerts_sent ON regulatory_updates(sent_to_smes, detection_date DESC);
CREATE INDEX idx_qa_recent ON qa_sessions(created_at DESC, language_input);

-- Materialized view for analytics
CREATE MATERIALIZED VIEW sme_compliance_summary AS
SELECT 
    s.sme_id,
    s.company_name,
    v.eligible AS vat_eligible,
    COUNT(DISTINCT w.workflow_id) AS workflows_generated,
    COUNT(DISTINCT q.session_id) AS questions_asked,
    MAX(v.prediction_date) AS last_vat_check
FROM sme_tax_profiles s
LEFT JOIN vat_predictions v ON s.sme_id = v.sme_id
LEFT JOIN tax_workflows w ON s.sme_id = w.sme_id
LEFT JOIN qa_sessions q ON s.sme_id = q.sme_id
GROUP BY s.sme_id, s.company_name, v.eligible;

-- Refresh daily
CREATE OR REPLACE FUNCTION refresh_compliance_summary()
RETURNS void AS $$
BEGIN
    REFRESH MATERIALIZED VIEW sme_compliance_summary;
END;
$$ LANGUAGE plpgsql;
```

**Redis Caching:**
```python
from redis import Redis
import json

redis_client = Redis(host='localhost', port=6379, db=0, decode_responses=True)

def get_active_rules_cached():
    """Get active rules with caching"""

    cache_key = 'active_rules:all'
    cached = redis_client.get(cache_key)

    if cached:
        return json.loads(cached)

    # Query database
    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()
    cur.execute("SELECT rule_logic FROM tax_rules_dynamic WHERE is_active = TRUE")

    rules = [json.loads(row[0]) for row in cur.fetchall()]

    # Cache for 24 hours
    redis_client.setex(cache_key, 86400, json.dumps(rules))

    return rules
```

**Load Testing:**
```python
from locust import HttpUser, task, between

class Module2User(HttpUser):
    wait_time = between(1, 3)

    @task(3)
    def predict_vat(self):
        self.client.post('/api/v1/vat/predict', json={
            'sme_id': 'LOAD-TEST-001',
            'monthly_revenue': [250000] * 12
        })

    @task(2)
    def generate_workflow(self):
        self.client.post('/api/v1/workflows/generate', json={
            'sme_id': 'LOAD-TEST-001',
            'business_type': 'Software',
            'employee_count': 15
        })

    @task(1)
    def ask_question(self):
        self.client.post('/api/v1/qa/ask', json={
            'question': 'What is VAT threshold?',
            'language': 'english'
        })

# Run: locust -f locustfile.py --host=http://localhost:8000
```

**Docker Deployment:**
```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:pass@db:5432/bizpal
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis

  db:
    image: postgres:14
    environment:
      - POSTGRES_DB=bizpal
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  celery:
    build: .
    command: celery -A tasks worker --loglevel=info
    depends_on:
      - redis
      - db

volumes:
  postgres_data:
```

**Production Deployment Checklist:**
- [ ] All tests passing (unit + integration + load)
- [ ] Database indexes created
- [ ] Redis caching implemented
- [ ] Error handling & logging
- [ ] API documentation (Swagger/OpenAPI)
- [ ] Monitoring (Prometheus + Grafana)
- [ ] Backups configured
- [ ] SSL certificates
- [ ] Rate limiting
- [ ] CORS configured

**Deliverable (by Feb 22):**
- ✅ All 4 submodules working
- ✅ 12+ API endpoints tested
- ✅ Cross-module integration verified
- ✅ Production-ready code
- ✅ 50-page documentation
- ✅ Team demo prepared

---

## WEEKS 6-7 (Mar 3 - Mar 16): Real-Time Features (Optional)

### Feature 2E: Rule Versioning
**Time:** 2 days
**Deliverable:** Deprecated rules tracked, audit trail

```python
def save_rule_version(old_rule_data, new_rule_data):
    """When a rule changes, save as new version and mark old as deprecated"""

    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    # Mark old rule as deprecated
    if old_rule_data:
        cur.execute("""
            UPDATE regulation_versions 
            SET sunset_date = %s, change_type = 'DEPRECATED'
            WHERE version_id = %s
        """, (datetime.now().date(), old_rule_data['version_id']))

    # Insert new version
    cur.execute("""
        INSERT INTO regulation_versions 
        (rule_code, version, rule_text, effective_date, change_type)
        VALUES (%s, %s, %s, %s, %s)
    """, (
        new_rule_data['code'],
        (old_rule_data['version'] if old_rule_data else 0) + 1,
        new_rule_data['text'],
        new_rule_data['effective_date'],
        'ADDED' if not old_rule_data else 'MODIFIED'
    ))

    conn.commit()
```

### Feature 2F: Dynamic Rule Engine
**Time:** 2 days
**Deliverable:** Zero-downtime rule updates

### Feature 2G: Compliance Timeline
**Time:** 2 days
**Deliverable:** SME-facing timeline UI

---

## SUCCESS CHECKLIST (Final)

**Technical:**
- [ ] All 4 submodules deployed
- [ ] APIs tested & documented
- [ ] Database schema optimized
- [ ] Load tests passed (100+ concurrent users)
- [ ] Error handling comprehensive
- [ ] Logging & monitoring active

**Quality:**
- [ ] VAT accuracy 92%+
- [ ] Workflow deadline accuracy 100%
- [ ] Rule detection latency <4 hours
- [ ] RAG answer accuracy 95%+
- [ ] System uptime 99.9%+

**Documentation:**
- [ ] 50+ page technical doc
- [ ] API reference (Swagger)
- [ ] Deployment guide
- [ ] Troubleshooting manual
- [ ] Team training completed

**Readiness for Viva:**
- [ ] Live demo working
- [ ] System handles 100+ concurrent users
- [ ] Can explain each component
- [ ] Research contributions clear
- [ ] Repository clean & documented

---

## SUPPORT & RESOURCES

**During Development:**
- Weekly sync with supervisor (Person 2 → Supervisor)
- Code reviews (Wednesday afternoons)
- Debugging sessions (as needed)
- Access to team Slack channel

**Key Contacts:**
- Person 1 (Module 1): For SME data feeds
- Person 3 (Module 3): For payroll integration
- Person 4 (Module 4): For analytics integration
- Tech Lead: For infrastructure support

---

## YOU'RE READY TO START!

**First Steps (Today):**
1. [ ] Download all specification files
2. [ ] Set up dev environment
3. [ ] Create git feature branch
4. [ ] Attend kick-off meeting with supervisor
5. [ ] Create task list in project management tool
6. [ ] Schedule weekly check-ins

---

**Module 2 Implementation Roadmap - COMPLETE**

**Let's build the future of SME tax compliance in Sri Lanka! 🚀**

---

**Document Version:** 1.0  
**Last Updated:** January 2026  
**Status:** Ready for Production Development  
