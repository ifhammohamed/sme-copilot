# Module 2 v2.0: Real-Time Integration Guide
## Advanced Features for Dynamic Compliance Management

**Target Audience:** Person 2 (Module 2 Lead)  
**Implementation Window:** Week 6-7 (March 3-16, 2026)  
**Prerequisites:** Core Module 2 (2A, 2B, 2C, 2D) completed  
**Status:** Advanced Features - Production Enhancement  

---

## OVERVIEW: WHAT IS "REAL-TIME" IN MODULE 2?

### The Problem with v1.0 (Static Approach)

**Current State (Weeks 1-4):**
- Tax rules **hard-coded** in Python files
- SMEs see **only current** rules (no history)
- Rule changes require **code deployment** (30 min downtime)
- No **live notifications** when regulations update
- Compliance timeline is **static** (batch-updated daily)

**Impact:**
- When IRD changes VAT threshold (3M to 3.5M), system requires code update
- SMEs miss real-time regulatory changes
- No audit trail of old rules
- Cannot show "what was rule on date X?"

---

### The v2.0 Solution (Real-Time Approach)

**Enhanced State (Weeks 6-7):**
- Tax rules stored in **database** (dynamic, zero-downtime updates)
- SMEs see **past, current, and future** rules (timeline view)
- Rule changes **auto-applied** instantly (no code deployment)
- **WebSocket push** notifications when regulations update
- Compliance timeline updates in **real-time** (live dashboard)

**Impact:**
- When IRD changes VAT threshold, update takes **2 seconds** (edit DB row)
- SMEs get **instant push notification** on mobile/web
- Complete **audit trail** (regulatory compliance proof)
- Answer questions like "What was VAT threshold on Jan 1, 2024?"

---

## ARCHITECTURE: 3 NEW FEATURES

| Feature | Purpose | Technology | Complexity | Impact |
|---------|---------|------------|------------|--------|
| **2E: Rule Versioning** | Track historical rules | PostgreSQL + triggers | Low | Audit compliance |
| **2F: Dynamic Engine** | Rules in DB (not code) | JSON + Redis cache | Medium | Zero-downtime updates |
| **2G: Timeline UI** | Show SME past/current/future | React + WebSocket | Medium | SME transparency |

---

## FEATURE 2E: RULE VERSIONING SYSTEM

### What Problem Does This Solve?

**Scenario:**
1. Jan 1, 2025: VAT threshold = LKR 3,000,000
2. Jun 1, 2025: Government changes to LKR 3,500,000
3. SME asks in Nov 2025: "Was I supposed to register for VAT in March 2025?"

**Without Versioning:** 
- System only knows current rule (3.5M)
- Cannot answer historical questions
- No proof for tax audits

**With Versioning:**
- System tracks: "Jan 1 - May 31: threshold = 3M" + "Jun 1 onwards: threshold = 3.5M"
- Can answer: "In March 2025, threshold was 3M, you needed to register"
- Complete audit trail for compliance proof

---

### Database Schema: Regulation Versions

```sql
-- Table to store all rule versions
CREATE TABLE regulation_versions (
  version_id SERIAL PRIMARY KEY,

  -- Rule identification
  rule_code VARCHAR(100) NOT NULL,
  rule_category VARCHAR(50),
  version_number INT NOT NULL,

  -- Rule content
  rule_title VARCHAR(255),
  rule_description TEXT,
  rule_logic JSON,

  -- Temporal validity
  effective_date DATE NOT NULL,
  sunset_date DATE,

  -- Metadata
  change_type VARCHAR(20),
  change_reason TEXT,
  gazette_reference VARCHAR(100),
  ird_circular_ref VARCHAR(100),

  -- Source tracking
  source_url TEXT,
  source_document_id VARCHAR(100),

  -- Timestamps
  created_at TIMESTAMP DEFAULT NOW(),
  created_by VARCHAR(100),

  -- Constraints
  CHECK (sunset_date IS NULL OR sunset_date > effective_date),
  CHECK (change_type IN ('ADDED', 'MODIFIED', 'DEPRECATED', 'REPLACED'))
);

-- Indexes for fast queries
CREATE INDEX idx_rule_code ON regulation_versions(rule_code, effective_date DESC);
CREATE INDEX idx_effective_date ON regulation_versions(effective_date);
CREATE INDEX idx_active_rules ON regulation_versions(sunset_date) 
  WHERE sunset_date IS NULL;

-- Unique constraint: one active version per rule at any time
CREATE UNIQUE INDEX idx_one_active_version 
  ON regulation_versions(rule_code, effective_date) 
  WHERE sunset_date IS NULL;
```

---

### Implementation: Automatic Versioning Trigger

```sql
-- Trigger: When a rule changes, auto-create new version
CREATE OR REPLACE FUNCTION create_rule_version()
RETURNS TRIGGER AS $$
BEGIN
  -- When updating a rule, mark old version as deprecated
  IF TG_OP = 'UPDATE' THEN
    -- Sunset the old version
    UPDATE regulation_versions
    SET sunset_date = NEW.effective_date - INTERVAL '1 day',
        change_type = 'DEPRECATED'
    WHERE rule_code = NEW.rule_code
      AND sunset_date IS NULL
      AND version_id != NEW.version_id;

    -- Increment version number
    NEW.version_number := (
      SELECT COALESCE(MAX(version_number), 0) + 1
      FROM regulation_versions
      WHERE rule_code = NEW.rule_code
    );
  END IF;

  -- Log change
  INSERT INTO rule_change_audit_log
    (rule_code, old_version, new_version, change_date, change_type)
  VALUES
    (NEW.rule_code, OLD.version_number, NEW.version_number, NOW(), TG_OP);

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger
CREATE TRIGGER rule_versioning_trigger
  BEFORE INSERT OR UPDATE ON regulation_versions
  FOR EACH ROW
  EXECUTE FUNCTION create_rule_version();
```

---

### Python API: Query Historical Rules

```python
from datetime import datetime, date
import psycopg2
import json

def get_rule_at_date(rule_code: str, target_date: date):
    # Get the rule that was active on a specific date
    # Example: get_rule_at_date('VAT-THRESHOLD', date(2025, 3, 15))
    # Returns: VAT threshold = 3M (since 3.5M not effective until June)

    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    cur.execute("""
        SELECT 
            version_id,
            rule_code,
            rule_title,
            rule_logic,
            effective_date,
            sunset_date,
            version_number,
            gazette_reference
        FROM regulation_versions
        WHERE rule_code = %s
          AND effective_date <= %s
          AND (sunset_date IS NULL OR sunset_date >= %s)
        ORDER BY effective_date DESC
        LIMIT 1
    """, (rule_code, target_date, target_date))

    row = cur.fetchone()

    if not row:
        return None

    return {
        'version_id': row[0],
        'rule_code': row[1],
        'title': row[2],
        'logic': json.loads(row[3]) if row[3] else None,
        'effective_date': row[4].isoformat(),
        'sunset_date': row[5].isoformat() if row[5] else None,
        'version': row[6],
        'gazette_ref': row[7]
    }

def get_rule_timeline(rule_code: str):
    # Get complete history of a rule (all versions)
    # Returns timeline: [v1 (Jan-May), v2 (Jun-Dec), v3 (Jan onwards)]

    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    cur.execute("""
        SELECT 
            version_number,
            rule_title,
            rule_logic,
            effective_date,
            sunset_date,
            change_type,
            gazette_reference
        FROM regulation_versions
        WHERE rule_code = %s
        ORDER BY effective_date ASC
    """, (rule_code,))

    timeline = []
    for row in cur.fetchall():
        timeline.append({
            'version': row[0],
            'title': row[1],
            'logic': json.loads(row[2]) if row[2] else None,
            'effective_from': row[3].isoformat(),
            'effective_until': row[4].isoformat() if row[4] else 'Present',
            'change_type': row[5],
            'gazette_ref': row[6]
        })

    return timeline

# Test
vat_on_march_2025 = get_rule_at_date('VAT-THRESHOLD', date(2025, 3, 15))
print(f"VAT Threshold on Mar 15, 2025: {vat_on_march_2025['logic']['threshold']}")

vat_timeline = get_rule_timeline('VAT-THRESHOLD')
print(f"VAT Threshold History ({len(vat_timeline)} versions):")
for v in vat_timeline:
    print(f"  v{v['version']}: {v['effective_from']} to {v['effective_until']}")
```

---

### FastAPI Endpoint: Historical Queries

```python
from fastapi import FastAPI, Query
from datetime import date
from typing import Optional

app = FastAPI()

@app.get("/api/v2/rules/{rule_code}/history")
async def get_rule_history(rule_code: str):
    # Get complete timeline of a rule
    timeline = get_rule_timeline(rule_code)
    return {
        'rule_code': rule_code,
        'total_versions': len(timeline),
        'timeline': timeline
    }

@app.get("/api/v2/rules/{rule_code}/at-date")
async def get_rule_on_date(
    rule_code: str, 
    date: str = Query(..., description="Date in YYYY-MM-DD format")
):
    # Get rule as it was on a specific date
    target_date = datetime.strptime(date, "%Y-%m-%d").date()
    rule = get_rule_at_date(rule_code, target_date)

    if not rule:
        return {"error": "Rule not found for this date"}

    return rule

@app.get("/api/v2/rules/{rule_code}/current")
async def get_current_rule(rule_code: str):
    # Get currently active rule
    return get_rule_at_date(rule_code, datetime.now().date())

# Test endpoints:
# GET /api/v2/rules/VAT-THRESHOLD/history
# GET /api/v2/rules/VAT-THRESHOLD/at-date?date=2025-03-15
# GET /api/v2/rules/VAT-THRESHOLD/current
```

---

## FEATURE 2F: DYNAMIC RULE ENGINE

### What Problem Does This Solve?

**Without Dynamic Engine (v1.0):**
```python
# Hard-coded in module_2a.py
VAT_THRESHOLD = 3_000_000

# When IRD changes threshold to 3.5M:
# 1. Developer edits code: VAT_THRESHOLD = 3_500_000
# 2. Test locally (10 min)
# 3. Deploy to production (20 min)
# 4. System downtime during deployment
# 5. Risk of bugs in new deployment
```

**With Dynamic Engine (v2.0):**
```sql
-- Just update database (2 seconds, zero downtime)
UPDATE regulation_versions 
SET sunset_date = '2025-05-31'
WHERE rule_code = 'VAT-THRESHOLD' AND version_number = 1;

INSERT INTO regulation_versions 
  (rule_code, rule_logic, effective_date, version_number)
VALUES 
  ('VAT-THRESHOLD', '{"threshold": 3500000}', '2025-06-01', 2);

-- Next API call automatically uses new value (no code change!)
```

---

### Implementation: Dynamic Rule Loader

```python
from functools import lru_cache
from redis import Redis
import json

redis_client = Redis(host='localhost', port=6379, db=0, decode_responses=True)

@lru_cache(maxsize=1000)
def get_active_rule_cached(rule_code: str, cache_ttl: int = 3600):
    # Load rule from database with Redis caching
    # Cache invalidates:
    #   1. After 1 hour (cache_ttl)
    #   2. When rule is manually updated (via invalidate_cache)

    cache_key = f"rule:{rule_code}:active"

    # Try cache first
    cached = redis_client.get(cache_key)
    if cached:
        return json.loads(cached)

    # Load from database
    rule = get_rule_at_date(rule_code, datetime.now().date())

    if rule:
        # Cache for 1 hour
        redis_client.setex(cache_key, cache_ttl, json.dumps(rule))

    return rule

def invalidate_rule_cache(rule_code: str):
    # Force cache refresh when rule is updated
    cache_key = f"rule:{rule_code}:active"
    redis_client.delete(cache_key)

# Usage in Module 2A (VAT Prediction)
def predict_vat_dynamic(sme_data):
    # VAT prediction using dynamic threshold from database

    # Load current VAT threshold from DB (not hard-coded!)
    vat_rule = get_active_rule_cached('VAT-THRESHOLD')
    threshold = vat_rule['logic']['threshold']

    # Calculate rolling 12M revenue
    rolling_12m = sum(sme_data['monthly_revenue'][-12:])

    # Predict
    eligible = rolling_12m >= threshold

    return {
        'eligible': eligible,
        'rolling_12m': rolling_12m,
        'threshold_used': threshold,
        'rule_version': vat_rule['version'],
        'effective_date': vat_rule['effective_date']
    }

# Test: Threshold changes, prediction auto-updates
result = predict_vat_dynamic({'monthly_revenue': [250000] * 12})
print(f"Eligible: {result['eligible']}")
print(f"Threshold used: {result['threshold_used']:,}")
print(f"Rule version: v{result['rule_version']}")
```

---

### Benefits Comparison

| Aspect | v1.0 (Hard-coded) | v2.0 (Dynamic) |
|--------|-------------------|----------------|
| Update time | 30 minutes | 2 seconds |
| Downtime | 5-10 minutes | 0 seconds |
| Risk of bugs | High (full deployment) | Low (data change only) |
| Rollback | Difficult (redeploy) | Easy (1 SQL UPDATE) |
| Audit trail | None | Complete (all versions) |
| Testing required | Full regression | Minimal (config change) |

---

## FEATURE 2G: COMPLIANCE TIMELINE (SME-FACING UI)

### What Problem Does This Solve?

**SME Confusion:**
- "Do I need to register for VAT now?"
- "When did the threshold change?"
- "What rules will change next month?"

**Solution: Visual Timeline**

Shows three categories:
1. **PAST** (Expired Rules) - marked with X
2. **CURRENT** (Active Now) - marked with checkmark
3. **FUTURE** (Coming Soon) - marked with clock icon

---

### Backend API: Generate Timeline

```python
@app.get("/api/v2/sme/{sme_id}/compliance-timeline")
async def get_sme_compliance_timeline(sme_id: str):
    # Generate personalized compliance timeline for SME
    # Shows: Past rules, Current rules, Future rules

    conn = psycopg2.connect("dbname=bizpal user=postgres password=pass")
    cur = conn.cursor()

    # Get SME data
    cur.execute("""
        SELECT annual_revenue, employee_count, business_type, vat_status
        FROM sme_tax_profiles WHERE sme_id = %s
    """, (sme_id,))
    sme_data = cur.fetchone()

    if not sme_data:
        raise HTTPException(status_code=404, detail="SME not found")

    annual_revenue, employees, biz_type, vat_status = sme_data

    # Get all relevant rules
    cur.execute("""
        SELECT rule_code, rule_title, rule_logic, effective_date, 
               sunset_date, version_number, change_type
        FROM regulation_versions
        ORDER BY effective_date ASC
    """)

    all_rules = cur.fetchall()

    today = datetime.now().date()

    timeline = {
        'sme_id': sme_id,
        'generated_at': datetime.now().isoformat(),
        'past_rules': [],
        'current_rules': [],
        'future_rules': []
    }

    for rule_code, title, logic_json, eff_date, sunset_date, version, change_type in all_rules:
        logic = json.loads(logic_json) if logic_json else {}

        # Determine category
        if sunset_date and sunset_date < today:
            category = 'past_rules'
            status = 'EXPIRED'
        elif eff_date <= today and (not sunset_date or sunset_date >= today):
            category = 'current_rules'
            status = 'ACTIVE'
        elif eff_date > today:
            category = 'future_rules'
            status = 'SCHEDULED'
            days_until = (eff_date - today).days
        else:
            continue

        # Calculate impact on this SME
        impact = calculate_rule_impact(rule_code, logic, annual_revenue, employees, biz_type)

        rule_entry = {
            'rule_code': rule_code,
            'title': title,
            'version': version,
            'effective_from': eff_date.isoformat(),
            'effective_until': sunset_date.isoformat() if sunset_date else 'Present',
            'status': status,
            'impact': impact,
            'change_type': change_type
        }

        if status == 'SCHEDULED':
            rule_entry['days_until_effective'] = days_until

        timeline[category].append(rule_entry)

    return timeline

def calculate_rule_impact(rule_code, logic, revenue, employees, biz_type):
    # Calculate how this rule impacts specific SME

    if rule_code == 'VAT-THRESHOLD':
        threshold = logic.get('threshold', 3000000)
        if revenue >= threshold:
            return f"Revenue LKR {revenue:,} > threshold LKR {threshold:,} - MUST register"
        else:
            return f"Revenue LKR {revenue:,} < threshold LKR {threshold:,} - Not required"

    elif rule_code == 'PAYE-MONTHLY':
        if employees >= 1:
            return f"You have {employees} employees - Must file PAYE monthly"
        else:
            return "No employees - Not applicable"

    else:
        return "Applicable to your business type"
```

---

## REAL-TIME NOTIFICATIONS: WEBSOCKET INTEGRATION

### WebSocket Server (Python)

```python
from fastapi import WebSocket, WebSocketDisconnect
from typing import Dict, List

class ConnectionManager:
    def __init__(self):
        self.active_connections: Dict[str, List[WebSocket]] = {}

    async def connect(self, websocket: WebSocket, sme_id: str):
        await websocket.accept()
        if sme_id not in self.active_connections:
            self.active_connections[sme_id] = []
        self.active_connections[sme_id].append(websocket)

    def disconnect(self, websocket: WebSocket, sme_id: str):
        self.active_connections[sme_id].remove(websocket)

    async def send_personal_message(self, message: str, sme_id: str):
        if sme_id in self.active_connections:
            for connection in self.active_connections[sme_id]:
                await connection.send_json(message)

manager = ConnectionManager()

@app.websocket("/ws/{sme_id}")
async def websocket_endpoint(websocket: WebSocket, sme_id: str):
    await manager.connect(websocket, sme_id)
    try:
        while True:
            data = await websocket.receive_text()
            # Keep connection alive (heartbeat)
    except WebSocketDisconnect:
        manager.disconnect(websocket, sme_id)

# When rule changes, push notification
async def notify_rule_change(rule_code, new_logic, effective_date):
    # Push notification to affected SMEs when rule changes

    # Find affected SMEs
    affected_smes = find_affected_smes_for_rule(rule_code, new_logic)

    for sme_id in affected_smes:
        notification = {
            'type': 'RULE_CHANGE',
            'rule_code': rule_code,
            'title': f'Tax Rule Updated: {rule_code}',
            'message': f'New rule effective from {effective_date}',
            'new_logic': new_logic,
            'action_required': True,
            'timestamp': datetime.now().isoformat()
        }

        # Push via WebSocket
        await manager.send_personal_message(notification, sme_id)
```

---

## TESTING STRATEGY

### Unit Tests

```python
import pytest
from datetime import date

def test_rule_versioning():
    # Test versioning creates correct timeline

    # Create v1
    create_rule('VAT-THRESHOLD', {'threshold': 3000000}, date(2025, 1, 1))

    # Create v2
    create_rule('VAT-THRESHOLD', {'threshold': 3500000}, date(2025, 6, 1))

    # Query March (should get v1)
    rule_march = get_rule_at_date('VAT-THRESHOLD', date(2025, 3, 1))
    assert rule_march['logic']['threshold'] == 3000000

    # Query July (should get v2)
    rule_july = get_rule_at_date('VAT-THRESHOLD', date(2025, 7, 1))
    assert rule_july['logic']['threshold'] == 3500000

def test_dynamic_engine():
    # Test rules load from DB (not hard-coded)

    # Update rule in DB
    update_rule_dynamic('VAT-THRESHOLD', {'threshold': 4000000}, date.today())

    # Next prediction should use new threshold
    prediction = predict_vat_dynamic({'monthly_revenue': [350000] * 12})
    assert prediction['threshold_used'] == 4000000

def test_timeline_generation():
    # Test timeline shows past/current/future correctly

    timeline = get_sme_compliance_timeline('SME001')

    assert 'past_rules' in timeline
    assert 'current_rules' in timeline
    assert 'future_rules' in timeline
    assert len(timeline['current_rules']) > 0
```

---

## DEPLOYMENT CHECKLIST

**Week 6 (Feature 2E + 2F):**
- [ ] Database migrations run
- [ ] Triggers created & tested
- [ ] Dynamic rule loader implemented
- [ ] Redis caching working
- [ ] Admin API secured (auth required)
- [ ] Cache invalidation tested

**Week 7 (Feature 2G + WebSocket):**
- [ ] Timeline API endpoint working
- [ ] React UI component built
- [ ] WebSocket server deployed
- [ ] Push notifications tested
- [ ] Load testing (100+ concurrent connections)
- [ ] Production monitoring

---

## SUCCESS METRICS

| Metric | Target | Measurement |
|--------|--------|-------------|
| Rule update time | <2 seconds | Manual test |
| Cache hit rate | >90% | Redis metrics |
| WebSocket uptime | 99.9%+ | Monitoring |
| Timeline load time | <500ms | API response time |
| Notification delivery | <1 second | Latency monitoring |

---

**Real-Time Integration Guide Complete!**

**Next Steps:**
1. Implement Feature 2E (versioning) - 2 days
2. Implement Feature 2F (dynamic engine) - 2 days
3. Implement Feature 2G (timeline UI) - 2 days
4. Integration testing - 1 day
5. Production deployment - 1 day

**Total: 8 days (Week 6-7)**
