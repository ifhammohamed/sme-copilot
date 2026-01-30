# Module 2: Tax Compliance & Regulatory Intelligence System
## Enhanced Version with Real-Time Updates & Dynamic Rule Management
### BizPal SL Capstone Project

**Version:** 2.0 (Enhanced)  
**Created:** January 13, 2026  
**Module Lead:** Person 2  

---

## EXECUTIVE SUMMARY: WHAT'S NEW IN v2.0

### Enhanced Capabilities
1. ✅ **Real-Time Regulation Tracking** - Daily monitoring of IRD gazettes, changes, updates
2. ✅ **Dynamic Rule Engine** - Automatically incorporate new laws without code changes
3. ✅ **Regulatory Change Detection** - Flag deprecated laws, mark updates, migrate rules
4. ✅ **Time-Series Rule Evolution** - Track when rules changed, maintain historical versions
5. ✅ **Auto-Alert System** - Notify SMEs when regulation changes affect them
6. ✅ **Compliance Timeline** - Show SMEs which rules apply at specific dates
7. ✅ **Legacy Rule Archival** - Preserve old rules with sunset dates for audit trail

---

## PART 1: CORE MODULE STRUCTURE (REFRESHER)

### 4 Submodules + 3 New Real-Time Features

| Component | Function | Status |
|-----------|----------|--------|
| **2A: VAT Wizard** | Predict VAT eligibility | Core (unchanged) |
| **2B: Filing Workflow** | Generate tax filing tasks | Core (unchanged) |
| **2C: Regulation Tracker** | Monitor IRD updates | Core (enhanced) |
| **2D: Multilingual RAG Q&A** | Answer tax questions | Core (unchanged) |
| **🆕 2E: Regulation Versioning** | Track rule changes over time | New |
| **🆕 2F: Dynamic Rule Engine** | Auto-update models from new rules | New |
| **🆕 2G: Compliance Timeline** | Show applicable rules by date | New |

---

## PART 2: PROBLEM STATEMENT (EXPANDED)

### Original Issues + New Gaps

**Original Issues (Unchanged):**
- 65% of Sri Lankan SMEs file taxes late
- LKR 50K-100K annual compliance errors per SME
- Tax guidance fragmented across IRD, RAMIS, gazettes
- No multilingual support

**NEW ISSUES (What v2.0 Solves):**

| Issue | Impact | Current Solution | v2.0 Enhancement |
|-------|--------|------------------|-----------------|
| **Outdated Rules** | SMEs use old VAT threshold (2.5M) even after update to 3M | Requires manual PDF review | Auto-detect change, flag old models |
| **Regulation Lag** | 2-3 week delay before SMEs know about new rules | Email alerts (unreliable) | Real-time scraping + instant notification |
| **Rule Evolution** | No way to track when rules changed or why | Accountant memory | Version control for all rules with timestamps |
| **Compliance Uncertainty** | SMEs don't know which rules apply to them TODAY | Manual rule lookup | Timeline shows "this rule applies Jan-May 2026" |
| **Audit Trail** | Impossible to prove which law applied when decision was made | No documentation | Historical rule versions stored with effective dates |
| **Cross-Module Impact** | Module 2 updates don't propagate to Module 3 (payroll) | Manual sync | Automatic dependency updates across all modules |
| **Predictive Compliance** | SMEs only react to changes | Too late | Pre-emptive alerts: "Rule changing Feb 1, prepare now" |

---

## PART 3: THE 3 NEW REAL-TIME FEATURES

## 🆕 FEATURE 1: REGULATION VERSIONING SYSTEM (2E)

### Purpose
Track every regulation change, maintain historical versions, flag obsolete rules.

### How It Works

**Step 1: Daily IRD Gazette Monitoring**
```
Celery Task (Runs 8 AM Daily):
  1. Check https://ird.lk/gazettes for new notices
  2. Download PDFs
  3. Extract text (OCR if needed)
  4. Parse for regulatory keywords
  5. Compare with cached version (Git-style diff)
  6. Identify changes: ADDED, MODIFIED, DEPRECATED
  7. Extract effective date & sunset date (if any)
  8. Store version in PostgreSQL
```

**Step 2: Change Detection & Extraction**

Example: VAT Threshold Change
```
OLD RULE (Valid: 2019-01-01 to 2024-12-31):
├─ Rule ID: VAT-THRESHOLD-001
├─ Text: "VAT registration mandatory for annual revenue > LKR 2.5 million"
├─ Effective Date: 2019-01-01
└─ Sunset Date: 2024-12-31

NEW RULE (Valid: 2025-01-01 onwards):
├─ Rule ID: VAT-THRESHOLD-001-v2
├─ Text: "VAT registration mandatory for annual revenue > LKR 3.0 million"
├─ Effective Date: 2025-01-01
├─ Sunset Date: null (still active)
├─ Changed Fields: threshold_amount (2.5M → 3M)
└─ Change Type: THRESHOLD_INCREASE

Gazette Reference:
├─ Gazette No: 2334
├─ Publication Date: 2024-12-15
├─ Effective Date: 2025-01-01
└─ IRD Notice URL: https://ird.lk/gazette/2334
```

### Database Schema: Regulation Versioning

```sql
-- Table: regulation_versions
-- Stores complete history of all rules with timestamps
CREATE TABLE regulation_versions (
  rule_version_id SERIAL PRIMARY KEY,
  rule_code VARCHAR(100),  -- VAT-THRESHOLD-001
  version_number INT,      -- 1, 2, 3, ... (auto-incrementing)
  
  -- Rule Content
  rule_text TEXT,          -- Full rule description
  rule_category VARCHAR(50),  -- VAT, PAYE, APIT, INCOME_TAX
  rule_type VARCHAR(50),   -- THRESHOLD, DEADLINE, RATE, ELIGIBILITY
  
  -- Validity Timeline
  effective_date DATE,     -- When this version becomes active
  sunset_date DATE,        -- When this version expires (null = still active)
  publication_date DATE,   -- When rule was published
  
  -- Change Tracking
  change_type ENUM('ADDED', 'MODIFIED', 'DEPRECATED', 'REVIVED'),
  changed_from_id INT,     -- Foreign key to previous version
  change_reason TEXT,      -- "VAT threshold increased to boost revenue"
  
  -- Source
  gazette_number VARCHAR(50),
  gazette_url VARCHAR(255),
  gazette_notification_id VARCHAR(100),
  
  -- Impact Assessment
  affected_module_codes JSON,  -- ['MODULE2A', 'MODULE3', 'MODULE4']
  smes_affected_count INT,     -- Est. 5,000 SMEs affected
  impact_severity ENUM('LOW', 'MEDIUM', 'HIGH', 'CRITICAL'),
  
  -- Status & Flags
  status ENUM('DRAFT', 'PUBLISHED', 'SUPERSEDED', 'ARCHIVED'),
  is_retroactive BOOLEAN,      -- Does it apply to past transactions?
  requires_manual_review BOOLEAN,  -- Flag for complex rules
  
  -- Metadata
  extracted_by VARCHAR(100),   -- 'regex_parser', 'manual_entry', 'ocr_engine'
  confidence_score FLOAT,      -- 0.95 = high confidence extraction
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  
  UNIQUE(rule_code, version_number),
  INDEX(effective_date, sunset_date),
  INDEX(rule_category, rule_type)
);

-- Table: regulation_changes (changelog/audit log)
CREATE TABLE regulation_changes (
  change_id SERIAL PRIMARY KEY,
  rule_version_id INT FOREIGN KEY,
  
  -- What Changed
  field_name VARCHAR(100),     -- 'threshold_amount', 'deadline_day'
  old_value VARCHAR(255),      -- "2500000"
  new_value VARCHAR(255),      -- "3000000"
  
  -- When & How
  detection_timestamp TIMESTAMP,
  detected_by_system VARCHAR(50),  -- 'gazette_scraper'
  
  -- Notification Status
  alert_sent BOOLEAN,
  alert_sent_timestamp TIMESTAMP,
  smes_notified_count INT,
  
  created_at TIMESTAMP
);

-- Table: deprecated_rules (archive)
CREATE TABLE deprecated_rules (
  deprecated_rule_id SERIAL PRIMARY KEY,
  rule_version_id INT FOREIGN KEY,
  
  -- Deprecation Info
  deprecated_date DATE,
  replaced_by_rule_id INT FOREIGN KEY,
  
  -- Reason for Deprecation
  deprecation_reason TEXT,  -- "Superseded by VAT-THRESHOLD-001-v3"
  
  -- Historical Preservation
  why_deprecated TEXT,      -- "VAT threshold increased again"
  last_active_date DATE,
  
  archived_at TIMESTAMP
);

-- Table: rule_references (cross-module impact)
CREATE TABLE rule_references (
  reference_id SERIAL PRIMARY KEY,
  from_rule_id INT,          -- Rule being referenced
  to_rule_id INT,            -- Rule that references it
  to_module_code VARCHAR(100),  -- 'MODULE2B', 'MODULE3', etc.
  relationship_type VARCHAR(50),  -- 'DEPENDS_ON', 'OVERRIDES', 'COMPLEMENTS'
  
  UNIQUE(from_rule_id, to_rule_id, to_module_code)
);
```

### Key Features of Versioning System

**1. Complete Change Tracking**
```
VAT-THRESHOLD-001:
├─ v1 (2019-01-01): 2.5M threshold
├─ v2 (2024-12-31): 3.0M threshold  ← CURRENT (effective 2025-01-01)
├─ v3 (2026-06-01): 3.5M threshold  ← FUTURE (scheduled)
└─ Archived versions: v1 preserved with sunset_date
```

**2. Automatic Impact Propagation**
```
When VAT-THRESHOLD-001 updates:
  ├─ Flag Module 2A: "Retrain VAT prediction model"
  ├─ Notify Module 3: "Payroll calculations may need update"
  ├─ Alert Module 4: "Invoice VAT validation changed"
  └─ Send SMS to SMEs: "VAT threshold changed effective 2025-01-01"
```

**3. Compliance Timeline (Show Users)**
```
Query: "Which VAT rule applies to my company TODAY?"
Response Timeline:
┌─────────────────────────────────────────────────────┐
│  PAST               NOW (Jan 13, 2026)    FUTURE    │
│   │                      │                   │       │
│  2019────────────2024────┼────2026───────2027│       │
│   ↑                       │                   ↑       │
│ v1: 2.5M             v2: 3.0M            v3: 3.5M   │
│  EXPIRED             CURRENT             SCHEDULED   │
│                   YOUR COMPANY            (6 mo)     │
└─────────────────────────────────────────────────────┘

YOUR STATUS:
✅ Current: VAT threshold 3.0M (expires 2026-05-31)
🔔 Alert: Threshold increasing to 3.5M on 2026-06-01
📋 Action: No change needed (you're below 3.5M)
```

---

## 🆕 FEATURE 2: DYNAMIC RULE ENGINE (2F)

### Purpose
Automatically incorporate new regulations without redeploying code. Rules stored as JSON configs.

### How It Works

**Traditional Approach (OLD):**
```python
# Hard-coded in Python
def check_vat_eligibility(annual_revenue):
    VAT_THRESHOLD = 3_000_000  # Hard-coded!
    return annual_revenue > VAT_THRESHOLD

# Problem: To change rule, need to:
# 1. Update code
# 2. Test
# 3. Deploy (restart service)
# 4. Minutes to hours of downtime
```

**Dynamic Approach (NEW):**
```json
{
  "rule_id": "VAT-THRESHOLD-001-v2",
  "rule_name": "VAT Registration Eligibility",
  "rule_type": "threshold_based",
  "logic": {
    "condition": "annual_revenue > threshold",
    "threshold": 3000000,
    "unit": "LKR",
    "effective_date": "2025-01-01"
  },
  "impact": {
    "affects_module": ["2A", "3", "4"],
    "affects_workflow": ["vat_registration", "payroll_deduction"]
  }
}
```

**Runtime Evaluation (NO CODE CHANGE NEEDED):**
```python
def check_vat_eligibility(annual_revenue, rule_config):
    # Rule loaded from database, not hard-coded
    threshold = rule_config['logic']['threshold']
    return annual_revenue > threshold

# To update:
# 1. Update rule in database
# 2. Instant propagation (no code change, no deploy, no downtime!)
```

### Database: Dynamic Rule Configuration

```sql
-- Table: tax_rules_dynamic (The Rule Engine)
CREATE TABLE tax_rules_dynamic (
  rule_id SERIAL PRIMARY KEY,
  rule_code VARCHAR(100) UNIQUE,  -- VAT-THRESHOLD-001
  
  -- Rule Definition
  rule_name VARCHAR(255),
  rule_description TEXT,
  rule_category ENUM('VAT', 'PAYE', 'APIT', 'INCOME_TAX'),
  rule_type ENUM('THRESHOLD', 'DEADLINE', 'RATE', 'ELIGIBILITY', 'CALCULATION'),
  
  -- Rule Logic (Stored as JSON for flexibility)
  rule_logic JSON,  -- Example structure below
  
  -- Timeline
  effective_date DATE,
  sunset_date DATE,
  
  -- Status & Flags
  is_active BOOLEAN,
  is_retroactive BOOLEAN,
  
  -- For Compliance
  gazette_reference VARCHAR(100),
  linked_gazette_id INT FOREIGN KEY,
  
  -- Metadata
  created_by VARCHAR(100),  -- 'IRD_Notice', 'Manual_Entry', 'API_Import'
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  version INT,
  
  INDEX(is_active, effective_date)
);

-- Table: rule_execution_log (Track which rule applies to each SME)
CREATE TABLE rule_execution_log (
  execution_id SERIAL PRIMARY KEY,
  sme_id VARCHAR(50),
  rule_code VARCHAR(100),
  evaluation_date DATE,
  
  -- Rule Applied
  result BOOLEAN,  -- true if rule applies, false otherwise
  confidence_score FLOAT,
  
  -- Audit Trail
  evaluated_at TIMESTAMP,
  evaluated_by VARCHAR(100),  -- 'MODULE2A', 'MODULE3', 'API'
  
  INDEX(sme_id, evaluation_date)
);
```

### Example Rule Configurations (JSON)

**Rule 1: VAT Threshold**
```json
{
  "rule_code": "VAT-THRESHOLD-001-v2",
  "rule_name": "VAT Registration Threshold",
  "rule_type": "threshold",
  "logic": {
    "type": "simple_comparison",
    "field": "annual_revenue_lkr",
    "operator": ">",
    "value": 3000000,
    "unit": "LKR",
    "calculation_period": "12_months_rolling"
  },
  "effective_date": "2025-01-01",
  "sunset_date": "2026-05-31",
  "action_if_true": {
    "requirement": "Must register for VAT",
    "deadline_days": 30
  }
}
```

**Rule 2: PAYE Filing Deadline**
```json
{
  "rule_code": "PAYE-DEADLINE-001",
  "rule_name": "PAYE Filing Deadline",
  "rule_type": "deadline",
  "logic": {
    "type": "date_calculation",
    "base_date": "end_of_month",
    "add_days": 15,
    "description": "File by 15th of following month"
  },
  "effective_date": "2024-01-01",
  "sunset_date": null,
  "applies_to": ["monthly_paye"],
  "penalty_if_late": {
    "amount_lkr": 5000,
    "escalates_after_days": 30
  }
}
```

**Rule 3: APIT Calculation**
```json
{
  "rule_code": "APIT-RATE-001",
  "rule_name": "APIT Rate for Foreign Nationals",
  "rule_type": "calculation",
  "logic": {
    "type": "percentage_calculation",
    "base": "gross_payment",
    "deductions": ["approved_allowances"],
    "tax_rate_percent": 10,
    "applies_to": ["foreign_nationals"],
    "exceptions": ["tax_treaty_eligible"]
  },
  "effective_date": "2024-01-01",
  "source_act": "Inland Revenue Act No. 11 of 2021",
  "footnotes": "Rate may increase to 12% if income exceeds LKR 500K"
}
```

### Rule Engine Runtime Evaluation

```python
class DynamicRuleEngine:
    def __init__(self, db_connection):
        self.db = db_connection
    
    def evaluate_rule(self, rule_code, sme_data, evaluation_date):
        """
        Evaluate a rule against SME data
        Returns: (result: bool, confidence: float, applicable_rule_version: dict)
        """
        
        # Step 1: Load current rule version (effective on evaluation_date)
        rule = self.db.query("""
            SELECT * FROM tax_rules_dynamic
            WHERE rule_code = %s
            AND effective_date <= %s
            AND (sunset_date IS NULL OR sunset_date >= %s)
            AND is_active = true
            ORDER BY effective_date DESC
            LIMIT 1
        """, (rule_code, evaluation_date, evaluation_date))
        
        if not rule:
            return False, 0.0, None
        
        # Step 2: Parse rule logic
        rule_logic = json.loads(rule['rule_logic'])
        
        # Step 3: Evaluate based on rule type
        if rule_logic['type'] == 'simple_comparison':
            result = self._evaluate_threshold(rule_logic, sme_data)
        elif rule_logic['type'] == 'date_calculation':
            result = self._evaluate_deadline(rule_logic, sme_data)
        elif rule_logic['type'] == 'percentage_calculation':
            result = self._evaluate_calculation(rule_logic, sme_data)
        else:
            result = False
        
        # Step 4: Log execution for audit trail
        self.db.insert('rule_execution_log', {
            'sme_id': sme_data['sme_id'],
            'rule_code': rule_code,
            'evaluation_date': evaluation_date,
            'result': result,
            'confidence_score': 0.95,  # Could be lower if rule ambiguous
            'evaluated_by': 'MODULE2A'
        })
        
        return result, 0.95, rule
    
    def _evaluate_threshold(self, logic, sme_data):
        field_value = sme_data.get(logic['field'], 0)
        threshold = logic['value']
        operator = logic['operator']
        
        if operator == '>':
            return field_value > threshold
        elif operator == '>=':
            return field_value >= threshold
        # ... etc
    
    def _evaluate_deadline(self, logic, sme_data):
        # Date-based rule logic
        pass
    
    def _evaluate_calculation(self, logic, sme_data):
        # Calculation-based rule logic
        pass
```

### Rule Update Workflow

```
Daily at 8 AM:
  1. Celery Task: Check IRD gazettes
  2. NLP Parser: Extract new rules
  3. Rule Mapper: Convert gazette text → JSON rule
  4. Validation: Check for conflicts with existing rules
  5. Insert into DB: tax_rules_dynamic (new version)
  6. Auto-notify Modules: "New rule added, please evaluate"
  7. Broadcast to SMEs: "New regulation detected, review required"

Example Alert:
┌──────────────────────────────────────────────────┐
│ 🔔 NEW REGULATION DETECTED                       │
├──────────────────────────────────────────────────┤
│ Rule: VAT Threshold Increase                     │
│ Effective: 2026-02-01                            │
│ Impact: Your VAT status will change in 18 days   │
│                                                   │
│ Current Rule:                                    │
│   Threshold: LKR 3.0M (until 2026-01-31)        │
│   Your Revenue: LKR 3.2M (VAT-REGISTERED)       │
│                                                   │
│ New Rule:                                        │
│   Threshold: LKR 3.5M (from 2026-02-01)         │
│   Your Revenue: LKR 3.2M (VAT-NOT-REQUIRED!)    │
│                                                   │
│ Action: You can de-register for VAT on 2026-02-01
│ [Learn More] [Set Reminder] [Dismiss]           │
└──────────────────────────────────────────────────┘
```

---

## 🆕 FEATURE 3: COMPLIANCE TIMELINE & RULE MIGRATION (2G)

### Purpose
Show SMEs which rules apply TODAY, which expired, which are coming. Help them prepare for changes.

### Compliance Timeline Display

```
USER QUERY: "Show me all tax rules that apply to my company"

RESPONSE (Timeline View):
┌─────────────────────────────────────────────────────────────────────────────┐
│                      YOUR COMPLIANCE TIMELINE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│ PAST (Expired Rules)          TODAY (Active Rules)    FUTURE (Scheduled)    │
│ ──────────────────            ──────────────────      ──────────────────    │
│                                                                              │
│ ❌ VAT-2.5M Rule              ✅ VAT-3.0M Rule        📅 VAT-3.5M (2026-06) │
│    Expired: 2024-12-31          Active: 2025-01-01       Starts: 2026-06-01│
│    (Saved for audit)            (Current standard)       (6 months away)    │
│                                                                              │
│ ❌ PAYE-10th Rule             ✅ PAYE-15th Deadline    📅 APIT-12% Rate     │
│    Expired: 2023-06-30          Active: 2024-01-01       Starts: 2026-04-01│
│    (Your company never used)     (File by 15th)          (Rate increase)    │
│                                                                              │
│                               ✅ APIT-10% Rate        📅 Income Tax Brackets│
│                                  Active: 2024-01-01       Revised: 2026-01-01
│                                  (Foreign nationals)      (Under review)     │
│                                                                              │
│                               ✅ EPF Contribution     │
│                                  Active: 2024-01-01       │
│                                  Rate: 12%               │
│                                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│ KEY ACTIONS FOR YOUR COMPANY:                                               │
│                                                                              │
│ 🔴 IMMEDIATE (Next 7 days)                                                  │
│    → VAT return due: 2026-01-20 (7 days)                                   │
│    → PAYE filing due: 2026-01-30 (17 days)                                 │
│                                                                              │
│ 🟡 UPCOMING (Next 30 days)                                                  │
│    → APIT calculation due: 2026-02-28 (46 days)                            │
│    → Income tax provisional: 2026-03-31 (77 days)                          │
│                                                                              │
│ 🟢 PREPARE (Next 90 days)                                                   │
│    → ⚠️ VAT threshold changing 2026-06-01 (139 days)                       │
│       Current: 3.0M | New: 3.5M | Your Revenue: 3.2M                      │
│       Impact: Will be below threshold → VAT de-registration possible      │
│       Prepare now: Gather documentation for de-registration               │
│                                                                              │
│    → APIT rate may increase to 12% in 2026-04                             │
│       Current: 10% | Proposed: 12% | Impact: Budget impact analysis       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Rule Deprecation & Migration System

```sql
-- Table: rule_deprecation_schedule
-- Tracks which rules are being phased out and replaced
CREATE TABLE rule_deprecation_schedule (
  deprecation_id SERIAL PRIMARY KEY,
  
  -- The Old Rule
  old_rule_code VARCHAR(100),
  old_rule_id INT FOREIGN KEY,
  
  -- The New Rule (Replacement)
  new_rule_code VARCHAR(100),
  new_rule_id INT FOREIGN KEY,
  
  -- Timeline
  deprecation_announced_date DATE,  -- When change was announced
  transition_start_date DATE,       -- When both rules apply
  transition_end_date DATE,         -- When old rule fully expires
  deprecation_date DATE,            -- Official sunset date
  
  -- Migration Details
  migration_type ENUM('SIMPLE_REPLACEMENT', 'COMPLEX_TRANSITION', 'PHASED_OUT'),
  migration_instructions TEXT,      -- How SMEs should adapt
  
  -- SME Communication
  sme_notification_sent BOOLEAN,
  sme_notification_date TIMESTAMP,
  affected_sme_count INT,
  
  -- Status
  status ENUM('PLANNED', 'IN_PROGRESS', 'COMPLETED', 'ROLLED_BACK'),
  
  created_at TIMESTAMP
);

-- Table: sme_rule_migration_status
-- Track which SMEs have adapted to new rules
CREATE TABLE sme_rule_migration_status (
  migration_status_id SERIAL PRIMARY KEY,
  
  sme_id VARCHAR(50),
  deprecation_id INT FOREIGN KEY,
  
  -- Old vs New Rule Application
  still_using_old_rule BOOLEAN,     -- FALSE = Migrated successfully
  migration_completed_date TIMESTAMP,
  migration_verified_by VARCHAR(100),  -- 'MODULE2A', 'MANUAL_VERIFICATION'
  
  -- Documentation
  migration_notes TEXT,
  
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### Smart Rule Migration Algorithm

```python
class RuleMigrationEngine:
    def __init__(self, db):
        self.db = db
    
    def process_rule_deprecation(self, old_rule_code, new_rule_code):
        """
        When a rule is deprecated:
        1. Flag all SMEs currently using old rule
        2. Calculate impact for each SME
        3. Generate migration guide
        4. Create audit trail
        """
        
        # Step 1: Find all SMEs affected by old rule
        affected_smes = self.db.query("""
            SELECT DISTINCT sme_id 
            FROM rule_execution_log
            WHERE rule_code = %s
            AND result = true
            AND evaluation_date = CURDATE()
        """, (old_rule_code,))
        
        # Step 2: For each SME, evaluate new rule
        for sme in affected_smes:
            # Check: Does new rule apply?
            sme_data = self.db.query_sme(sme['sme_id'])
            new_applies, confidence, _ = self.evaluate_rule(
                new_rule_code, 
                sme_data,
                datetime.now().date()
            )
            
            # Step 3: Compare outcomes
            impact = self._assess_impact(
                old_rule_code, 
                new_rule_code,
                sme_data,
                applied_before=True,
                applies_now=new_applies
            )
            
            # Step 4: Send personalized alert
            self._send_migration_alert(sme['sme_id'], impact)
            
            # Step 5: Log migration status
            self.db.insert('sme_rule_migration_status', {
                'sme_id': sme['sme_id'],
                'old_rule_code': old_rule_code,
                'new_rule_code': new_rule_code,
                'impact_level': impact['severity'],
                'requires_action': impact['requires_action']
            })
    
    def _assess_impact(self, old_rule, new_rule, sme_data, applied_before, applies_now):
        """
        Compare old rule outcome vs new rule outcome
        """
        
        if applied_before and applies_now:
            return {
                'severity': 'LOW',
                'type': 'RULE_UNCHANGED',
                'requires_action': False,
                'message': 'No change for your company'
            }
        
        elif applied_before and not applies_now:
            return {
                'severity': 'MEDIUM',
                'type': 'EXEMPTION_GAINED',
                'requires_action': True,
                'message': f'You are now exempt from {new_rule}. Action: De-register.'
            }
        
        elif not applied_before and applies_now:
            return {
                'severity': 'HIGH',
                'type': 'NEW_OBLIGATION',
                'requires_action': True,
                'message': f'You now fall under {new_rule}. Action: Register immediately.'
            }
        
        else:  # not applied before, still doesn't apply
            return {
                'severity': 'LOW',
                'type': 'NO_IMPACT',
                'requires_action': False,
                'message': 'No change for your company'
            }
    
    def _send_migration_alert(self, sme_id, impact):
        """Send personalized SMS/Email alert"""
        alert = {
            'sme_id': sme_id,
            'severity': impact['severity'],
            'message': impact['message'],
            'action_url': f'/migrate-rule/{sme_id}',
            'timestamp': datetime.now()
        }
        
        # Send via Twilio SMS + SendGrid Email
        self.notify(sme_id, alert)
```

### Example: VAT Threshold Migration

**Scenario:** VAT threshold increases from 3.0M to 3.5M on 2026-06-01

**Impact Assessment:**
```
SME Company Profile:
├─ Annual Revenue: LKR 3.2M
├─ Current VAT Status: REGISTERED (under 3.0M rule)
└─ Employees: 10

OLD RULE (Until 2026-05-31):
├─ Threshold: 3.0M
├─ Company Status: MUST be VAT-registered ✅
└─ Filing: Monthly VAT returns required

NEW RULE (From 2026-06-01):
├─ Threshold: 3.5M  
├─ Company Status: NOT required (3.2M < 3.5M)
└─ Action Available: De-register from VAT

IMPACT FOR THIS COMPANY:
┌────────────────────────────────────────────┐
│ ✅ POSITIVE CHANGE                          │
├────────────────────────────────────────────┤
│ Before: Must file VAT monthly (4 hrs/month)│
│ After: VAT optional (save 4 hrs/month)     │
│ Annual time saved: 48 hours                │
│ Annual cost saved: ~LKR 100,000            │
├────────────────────────────────────────────┤
│ ⚠️ ACTION REQUIRED:                        │
│ De-register from VAT before 2026-06-01     │
│ Documents needed:                          │
│   - Last 12 months of accounts             │
│   - De-registration form (RAMIS-5)         │
│   - IRD approval                           │
└────────────────────────────────────────────┘

ALERT SENT TO COMPANY:
SMS: "VAT threshold increasing to 3.5M on 2026-06-01. 
     Your company (3.2M revenue) will be exempt. 
     De-register to save compliance costs. Learn more: [link]"

Email: Detailed guide with step-by-step de-registration process
```

---

## PART 4: REAL-TIME SYSTEM ARCHITECTURE

### New Data Flow with Real-Time Regulation Tracking

```
Daily Regulatory Intelligence Loop:

┌─────────────────────────────────────────────────────────────────┐
│ 8:00 AM - AUTOMATED DAILY CHECK                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Celery Task: regulation_tracker_daily()                       │
│  ├─ Check https://ird.lk/gazettes (last 24 hours)            │
│  ├─ Check https://ramis.ird.lk (updates)                     │
│  ├─ Check Parliament e-services (bills, amendments)           │
│  ├─ Check EPF/ETFB websites                                   │
│  └─ Download all new documents                                │
│                                                                  │
├─ OCR & Text Extraction                                         │
│  ├─ Convert PDFs to text (PyPDF2 + Tesseract)                 │
│  ├─ Clean OCR noise                                            │
│  └─ Segment into sections                                      │
│                                                                  │
├─ NLP Rule Extraction                                            │
│  ├─ Run spaCy pipeline on text                                │
│  ├─ Extract entities: amounts, dates, thresholds             │
│  ├─ Identify regulatory keywords                             │
│  │  ("threshold changed", "rate increased", "effective date")│
│  └─ Classify rule type: THRESHOLD, DEADLINE, RATE, etc.     │
│                                                                  │
├─ Change Detection (Git-style diff)                            │
│  ├─ Compare with cached previous version                      │
│  ├─ Identify ADDED, MODIFIED, DELETED sections             │
│  └─ Calculate confidence score for changes                   │
│                                                                  │
├─ Rule Versioning                                               │
│  ├─ Insert new rule version into tax_rules_dynamic           │
│  ├─ Mark old rule as deprecated (set sunset_date)           │
│  └─ Create changelog entry                                   │
│                                                                  │
├─ Impact Assessment                                             │
│  ├─ Query: Which SMEs affected by this change?              │
│  ├─ Query: Which modules need updates?                       │
│  └─ Assess: Severity (LOW/MEDIUM/HIGH/CRITICAL)            │
│                                                                  │
├─ Cross-Module Propagation                                      │
│  ├─ Trigger Module 2A retraining (if threshold changed)     │
│  ├─ Flag Module 3: "Payroll rates may need update"         │
│  ├─ Flag Module 4: "Invoice validation rules changed"       │
│  └─ Queue: Recalculate all affected SMEs                    │
│                                                                  │
├─ Notification System                                           │
│  ├─ Generate alerts for affected SMEs (Tier 1: HIGH impact)│
│  ├─ Send SMS: "New VAT rule effective 2026-02-01"          │
│  ├─ Send Email: Detailed guide with actions                 │
│  └─ Update in-app dashboard: "New regulation"               │
│                                                                  │
└─ Audit & Logging                                               │
   ├─ Log all detected changes                                  │
   ├─ Store gazette references & URLs                          │
   ├─ Maintain version history (never delete)                  │
   └─ Create compliance timeline for each SME
```

---

## PART 5: MODEL RETRAINING AUTOMATION

### Auto-Trigger Model Retraining When Rules Change

```python
class AutoRetrainingOrchestrator:
    """
    When regulatory rules change, automatically retrain affected models
    without manual intervention.
    """
    
    def on_rule_update(self, rule_code, change_type, old_rule, new_rule):
        """
        Called whenever a rule is updated in tax_rules_dynamic
        """
        
        if rule_code == 'VAT-THRESHOLD-001':
            # VAT threshold changed, retrain 2A model
            self.trigger_model_retraining(
                module='2A_vat_wizard',
                reason=f'VAT threshold changed: {old_rule} → {new_rule}',
                priority='HIGH',  # VAT is critical
                deadline_hours=24  # Must retrain within 24h
            )
        
        elif rule_code in ['PAYE-DEADLINE', 'VAT-DEADLINE', 'APIT-DEADLINE']:
            # Deadline changed, update 2B workflows
            self.trigger_workflow_regeneration(
                module='2B_filing_workflow',
                reason=f'Filing deadline changed',
                priority='MEDIUM',
                rebuild_cache=True
            )
        
        elif 'RATE' in rule_code:  # APIT-RATE, INCOME-TAX-RATE, etc.
            # Tax rate changed, update Module 3
            self.notify_module(
                module='3_employer_compliance',
                message=f'Tax rate updated: {rule_code}',
                action='recalculate_payroll'
            )
    
    def trigger_model_retraining(self, module, reason, priority, deadline_hours):
        """
        Queue async job to retrain model
        """
        job = {
            'module': module,
            'task': 'retrain_model',
            'reason': reason,
            'priority': priority,
            'deadline': datetime.now() + timedelta(hours=deadline_hours),
            'status': 'QUEUED',
            'created_at': datetime.now()
        }
        
        # Add to high-priority job queue
        self.queue_manager.enqueue(job, priority='high')
        
        # Log for audit trail
        self.audit_log.insert({
            'event': 'MODEL_RETRAINING_TRIGGERED',
            'module': module,
            'reason': reason,
            'job_id': job['id']
        })
    
    def auto_retrain_vat_model(self):
        """
        Async task: Retrain VAT prediction model with new rule
        """
        
        # Step 1: Load current rule
        current_rule = self.db.get_latest_rule('VAT-THRESHOLD-001')
        new_threshold = current_rule['logic']['value']
        
        # Step 2: Reload training data with new threshold
        training_data = self.load_vat_training_data()
        X, y = self.prepare_features(training_data, new_threshold)
        
        # Step 3: Train models
        model_lr = LogisticRegression()
        model_rf = RandomForestClassifier()
        
        model_lr.fit(X, y)
        model_rf.fit(X, y)
        
        # Step 4: Evaluate performance
        val_set = self.load_vat_validation_data()
        X_val, y_val = self.prepare_features(val_set, new_threshold)
        
        accuracy = model_rf.score(X_val, y_val)
        precision = precision_score(model_rf.predict(X_val), y_val)
        recall = recall_score(model_rf.predict(X_val), y_val)
        
        # Step 5: If performance acceptable, deploy
        if accuracy >= 0.93 and precision >= 0.95 and recall >= 0.90:
            self.deploy_model(model_rf, current_rule['version'])
            self.notify_stakeholders('VAT model retrained & deployed')
        else:
            self.alert_team('VAT model retraining failed QA checks')
        
        # Step 6: Audit & notify
        self.audit_log.insert({
            'event': 'MODEL_RETRAINED',
            'module': '2A',
            'accuracy': accuracy,
            'deployed': accuracy >= 0.93
        })
```

---

## PART 6: IMPLEMENTATION ENHANCEMENTS

### Week 6 Updated Tasks (With New Features)

**Day 1–2: Regulation Versioning (2E)**
- [ ] Create regulation_versions table (version history)
- [ ] Build gazette scraper with version comparison
- [ ] Implement deprecated_rules archival
- [ ] Create rule_references for cross-module dependencies

**Day 3–4: Dynamic Rule Engine (2F)**
- [ ] Design tax_rules_dynamic configuration table
- [ ] Build RuleEngine class for runtime evaluation
- [ ] Create rule_execution_log for audit trail
- [ ] Implement JSON rule parser (handle THRESHOLD, DEADLINE, RATE types)
- [ ] Auto-load rules from DB (no hard-coded values)

**Day 5–7: Compliance Timeline (2G)**
- [ ] Build timeline visualization API
- [ ] Create rule_deprecation_schedule table
- [ ] Implement RuleMigrationEngine class
- [ ] Generate SME-specific migration alerts
- [ ] Build before/after impact assessment reports

### New Success Metrics

| Metric | Target | Module |
|--------|--------|--------|
| **Rule Detection Latency** | <4 hours (within same business day) | 2E |
| **False Positive Rate** (in rule extraction) | <3% (99% accurate) | 2E |
| **Regulation Coverage** | 100% of IRD sources monitored | 2E |
| **Auto-Alert Accuracy** | 95%+ (correct SMEs notified) | 2G |
| **Model Retraining Time** | <2 hours (auto-trigger to deployment) | 2F |
| **Rule Update Propagation** | <10 minutes (rule DB → all modules) | 2F |
| **SME Migration Compliance** | 90%+ (SMEs adapt to new rules) | 2G |

---

## PART 7: COMPLETE SYSTEM DIAGRAM (v2.0)

```
┌──────────────────────────────────────────────────────────────────────────┐
│              BIZPAL SL MODULE 2 v2.0 - TAX COMPLIANCE SYSTEM             │
│                    WITH REAL-TIME REGULATION TRACKING                    │
└──────────────────────────────────────────────────────────────────────────┘

EXTERNAL SOURCES (Real-time Monitoring):
├─ IRD Website: https://ird.lk/gazettes
├─ RAMIS Portal: https://ramis.ird.lk
├─ Parliament e-Services: Bills & amendments
├─ EPF/ETFB: Contribution rates, regulations
└─ Media & Announcements (future enhancement)

                            ⬇️ DAILY PIPELINE

STEP 1: REGULATION COLLECTION & INTELLIGENCE (2C + 2E)
├─ Celery Task: Scrape IRD/RAMIS/Parliament (8 AM daily)
├─ PDF Extraction: Convert to text (OCR if needed)
├─ NLP Parsing: Extract regulatory entities & changes
├─ Change Detection: Compare with previous version (Git diff)
└─ → Output: New rule versions in tax_rules_dynamic

STEP 2: DYNAMIC RULE MANAGEMENT (2F)
├─ Insert into regulation_versions table
├─ Mark old rules as DEPRECATED (set sunset_date)
├─ Create changelog entries
├─ Assess affected modules: [2A, 3, 4]
└─ → Output: Rules ready for runtime evaluation

STEP 3: IMPACT ASSESSMENT & MIGRATION (2G)
├─ Query affected SMEs (from rule_execution_log)
├─ Calculate impact per SME (HIGH/MEDIUM/LOW)
├─ Generate compliance timelines
├─ Create migration guides
└─ → Output: Personalized alerts for each SME

STEP 4: AUTO-RETRAINING ORCHESTRATION (2F - New Models)
├─ IF threshold/rate changed → Trigger model retraining
├─ Load new rule from DB (no code change)
├─ Retrain affected models (2A, 3 payroll calculators)
├─ Evaluate performance (accuracy >93%, precision >95%)
├─ Auto-deploy if QA passed
└─ → Output: Updated models production-ready

STEP 5: SYSTEM PROPAGATION
├─ Update Module 2A: Use new VAT threshold
├─ Update Module 3: New payroll rates
├─ Update Module 4: New invoice validation rules
├─ Recalculate cache: All affected SME predictions
└─ → Output: All downstream systems synchronized

STEP 6: SME NOTIFICATION & COMPLIANCE
├─ Send SMS alerts (HIGH/CRITICAL impact)
├─ Send email guides (with migration steps)
├─ Update in-app dashboard (new regulation banner)
├─ Display timeline: Past rules → Current → Future
├─ Offer "Set Reminder" for upcoming changes
└─ → Output: SMEs informed & prepared

STEP 7: AUDIT & VERSIONING
├─ Log all detected changes (regulation_changes table)
├─ Store gazette references (for compliance audit)
├─ Maintain version history (never delete old rules)
├─ Create audit trail (who changed what, when)
└─ → Output: Complete compliance documentation

┌───────────────────────────────────────────────────────────────────────────┐
│                    DATABASE SCHEMA v2.0                                   │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  regulation_versions        (Table: Rule version history)                 │
│  ├─ rule_id, version_number, effective_date, sunset_date                │
│  ├─ changed_from_id (links to previous version)                         │
│  └─ gazette_reference, impact_severity                                   │
│                                                                            │
│  tax_rules_dynamic          (Table: Active rule configurations)           │
│  ├─ rule_code (VAT-THRESHOLD-001)                                       │
│  ├─ rule_logic (JSON: contains threshold/rate/deadline)                │
│  ├─ effective_date, sunset_date                                        │
│  └─ is_active, requires_manual_review                                 │
│                                                                            │
│  regulation_changes         (Table: Change audit log)                    │
│  ├─ rule_version_id, field_name, old_value, new_value                  │
│  ├─ detection_timestamp, detected_by_system                            │
│  └─ alert_sent, alert_sent_timestamp                                   │
│                                                                            │
│  rule_deprecation_schedule  (Table: Rule migration tracking)             │
│  ├─ old_rule_id, new_rule_id                                           │
│  ├─ transition_start_date, transition_end_date                         │
│  ├─ migration_type (SIMPLE, COMPLEX, PHASED)                          │
│  └─ status (PLANNED, IN_PROGRESS, COMPLETED)                          │
│                                                                            │
│  sme_rule_migration_status  (Table: Per-SME migration status)           │
│  ├─ sme_id, deprecation_id                                              │
│  ├─ still_using_old_rule, migration_completed_date                     │
│  └─ migration_verified_by, migration_notes                             │
│                                                                            │
│  rule_execution_log         (Table: Rule evaluation audit trail)        │
│  ├─ sme_id, rule_code, evaluation_date                                 │
│  ├─ result (true/false), confidence_score                              │
│  └─ evaluated_by (MODULE2A, MODULE3, etc.)                             │
│                                                                            │
└───────────────────────────────────────────────────────────────────────────┘

REAL-TIME DATA FLOWS:
├─ Regulation Change → Rule Version Created → Model Retraining Triggered
├─ Model Retraining → QA Passed → Auto-Deploy → Module Notification
├─ Module Updated → SME Predictions Recalculated → Affected SMEs Alerted
└─ SME Receives Alert → Sets Reminder → Prepares for Compliance

COMPLIANCE ARTIFACTS:
├─ Complete audit trail (every rule change documented)
├─ Historical rule versions (for disputes/reviews)
├─ SME migration status (who adapted to new rules)
├─ Change detection confidence scores (reproducible decisions)
└─ Compliance timeline per SME (transparency & planning)
```

---

## SUMMARY: MODULE 2 v2.0 CAPABILITIES

### 7 Submodules (4 Core + 3 New)

| # | Submodule | Capability | Impact |
|---|-----------|-----------|--------|
| **2A** | VAT Wizard | Predict eligibility | Core |
| **2B** | Filing Workflow | Generate tasks | Core |
| **2C** | Regulation Tracker | Monitor updates | Core (enhanced) |
| **2D** | Multilingual RAG Q&A | Answer questions | Core |
| **🆕 2E** | Regulation Versioning | Track rule history | Auto-audit trail |
| **🆕 2F** | Dynamic Rule Engine | No code changes needed | Instant updates |
| **🆕 2G** | Compliance Timeline | Show past/current/future rules | SME clarity |

### Key v2.0 Features

✅ **Real-Time Regulation Monitoring** - Daily IRD checks, instant updates  
✅ **Automatic Rule Detection** - NLP extracts new rules from gazettes  
✅ **Zero-Downtime Rule Updates** - JSON config, no code deployment  
✅ **Cross-Module Propagation** - Changes auto-sync to Modules 1, 3, 4  
✅ **Smart Model Retraining** - Automatically retrain when rules change  
✅ **Compliance Timeline** - Visual past/current/future rules for SMEs  
✅ **Rule Deprecation Handling** - Graceful migration for old→new rules  
✅ **Complete Audit Trail** - Every change documented & reversible  

---

**Module 2 v2.0 Specification Complete**

**Ready for Week 6–7 Implementation**
