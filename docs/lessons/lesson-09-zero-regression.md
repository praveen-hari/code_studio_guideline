# Lesson 9 — Zero Regression Strategy

<div class="lesson-hero">
  <h1>🔍 Production Monitoring: Detect & Rollback Regressions Automatically</h1>
  <p>Regressions happen when code is pushed to production. Learn how to detect them in seconds, alert the right teams, and automatically rollback before customers are impacted.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~50 minutes</span>
  <span>🎯 Pillar: Operational Excellence & Safety</span>
  <span>🔧 Code Studio Features: Monitoring Integration, Alerting, Automated Rollback</span>
  <span>📦 Prerequisites: Lessons 0-8</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand **why regressions slip through** despite tests and reviews
- [x] Define **key metrics** that indicate regressions
- [x] Set up **production monitoring** with DataDog and Prometheus/Grafana
- [x] Create **alert rules** that trigger on regression patterns
- [x] Use the **Regression Detection Agent** to monitor in real-time
- [x] Implement **SLOs (Service Level Objectives)** and error budgets
- [x] Execute **canary deployments** to catch regressions early
- [x] Use **blue-green deployments** for instant rollback
- [x] Leverage **feature flags** for safe rollouts
- [x] Implement **circuit breakers** for cascading failure prevention
- [x] Coordinate **automated rollback** when regressions detected
- [x] Perform **post-incident analysis** to prevent future regressions

---

## The Regression Problem: Production Never Matches Local

### The Story

**Tuesday, 2:00 PM:** Coder Agent optimizes database queries. All tests pass locally (and in CI). PR is merged.

**Tuesday, 2:15 PM:** Deployment to production completes. GitHub shows green checkmark.

**Tuesday, 2:30 PM:** First production request hits the new code. Query takes 5 seconds (was 50ms). Timeout! Error rate spikes.

**Tuesday, 2:45 PM:** 50,000 users see "Service Unavailable" errors.

**Tuesday, 3:00 PM:** On-call engineer is paged. By now, cascading failures have knocked out payment processing.

**Tuesday, 3:15 PM:** Manual rollback started.

**Tuesday, 3:45 PM:** Service restored (lost 15 minutes of transactions).

**Tuesday, 4:00 PM:** Postmortem: "Query was optimized for local data, but production data is 1000x larger. No one tested with real volume."

### Why This Happens

1. **Tests use synthetic data** (small, clean datasets)
2. **Production data is messy** (millions of records, edge cases)
3. **Performance varies** (depends on load, cache state, other queries)
4. **Cascading failures** (one slow service causes others to timeout)
5. **No real-time visibility** (took 15 min to notice, not 30 seconds)

### The Cost

- 15 minutes downtime
- Lost transactions
- Customer support tickets
- Engineering hours for postmortem & fix
- Potential compliance violations
- Eroded customer trust

---

## The Solution: Zero Regression Strategy

```
Deploy Code
  ↓
Canary (10% traffic to new version)
  ↓
Monitor key metrics (latency, errors, CPU, cost)
  ↓
Regression detected? 
  ↓
  YES → Immediate rollback (< 1 minute)
  NO ↓
Progressive rollout (50% → 100%)
  ↓
Continuous monitoring (24h+ after full deploy)
  ↓
✅ No regressions observed
```

**Result:** If something goes wrong, customers experience 30-60 seconds of impact max—not 15 minutes.

---

## Key Metrics: What to Monitor

### Business Metrics

```yaml
business_metrics:
  - name: transactions_per_minute  # Throughput
    baseline: 10000 tpm
    alert_if_below: 8000           # 20% drop
  
  - name: checkout_conversion      # Success rate
    baseline: 3.2%
    alert_if_below: 2.5%           # Any drop is bad
  
  - name: customer_complaints      # Sentiment
    baseline: < 5 per hour
    alert_if_above: 15 per hour    # 3x spike
  
  - name: revenue_per_minute       # Money
    baseline: $50k rpm
    alert_if_below: $40k rpm       # 20% drop
```

### Technical Metrics

```yaml
technical_metrics:
  # Latency (Response Time)
  response_time_p50:
    baseline: 50ms
    alert_if_above: 100ms          # 2x worse
  
  response_time_p99:
    baseline: 200ms
    alert_if_above: 500ms          # Tail latency matters
  
  # Error Rate
  http_error_rate:
    baseline: 0.1%                 # 1 error per 1000 requests
    alert_if_above: 1%             # 10x worse
  
  # Resource Utilization
  cpu_usage:
    baseline: 40%
    alert_if_above: 75%            # Getting tight
  
  memory_usage:
    baseline: 60%
    alert_if_above: 85%            # Approaching limit
  
  # Dependencies
  database_query_time:
    baseline: 10ms
    alert_if_above: 50ms           # 5x slower = regression likely
  
  external_api_latency:
    baseline: 100ms
    alert_if_above: 500ms
  
  cache_hit_rate:
    baseline: 95%
    alert_if_below: 85%            # More cache misses = slower
```

### Regression-Specific Metrics

```yaml
regression_indicators:
  - metric: Error rate change
    compared_to: previous version
    alert_if: change > 50% OR absolute > 1%
  
  - metric: P99 latency change
    compared_to: previous version
    alert_if: change > 20% OR absolute > 500ms
  
  - metric: Resource usage change
    compared_to: previous version
    alert_if: CPU change > 30% OR memory change > 20%
  
  - metric: Dependency latency change
    compared_to: previous version
    alert_if: any change > 2x
  
  - metric: Data quality issues
    examples:
      - Null values where not expected
      - Field count mismatch
      - Revenue totals don't match
    alert_if: any data quality issue detected
```

---

## Monitoring Architecture

### Layers of Monitoring

```
User Experience Layer
  ↓ (synthetic transactions, real user monitoring)
Application Performance Monitoring (APM)
  ↓ (latency, errors, traces, logs)
Infrastructure Monitoring
  ↓ (CPU, memory, disk, network)
Business Metrics
  ↓ (revenue, conversion, transactions)
Data Quality Monitoring
  ↓ (data validation, reconciliation)
Security Monitoring
  ↓ (intrusion detection, anomalies)
```

### Stack Options

**Option A: DataDog (Enterprise)**

```yaml
datadog_setup:
  agents:
    - APM agent (traces, logs, metrics)
    - Infrastructure agent (CPU, memory, disk)
  dashboards:
    - Service health overview
    - Error rate by endpoint
    - Latency distribution
    - Resource utilization
  alerts:
    - Threshold-based (error rate > 1%)
    - Anomaly detection (spike detection)
    - Multi-metric (if A AND B then alert)
  cost: ~$100k/year
```

**Option B: Prometheus + Grafana (Open Source)**

```yaml
prometheus_setup:
  scrape_targets:
    - Application endpoints (metrics)
    - Node exporter (infrastructure)
    - Database exporter (DB metrics)
  retention: 15 days of data
  storage: ~50GB for 1M metrics/min
  
  grafana_dashboards:
    - Application overview
    - Service dependencies
    - Alert status
  
  alerting:
    - AlertManager (routes alerts)
    - Alert rules (Prometheus)
  cost: ~0 (self-hosted)
```

---

## The Regression Detection Agent

### What It Does

The Regression Detection Agent:
1. **Continuously monitors** production metrics
2. **Compares against baseline** (previous stable version)
3. **Detects anomalies** in real-time (< 30 seconds)
4. **Triggers alerts** to on-call team
5. **Coordinates rollback** if regression confirmed
6. **Logs everything** for post-incident analysis

### Regression Detection Agent Definition

**File:** `.codestudio/agents/regression-detector.agent.md`

```yaml
---
name: Regression Detection Agent
description: Monitor production for regressions and coordinate automated rollback
model: Claude Sonnet 4.5
tools:
  - read
  - search
  - web
  - integration/datadog
  - integration/prometheus
  - integration/slack
  - integration/pagerduty
  - deployment/rollback
handoffs:
  - label: Human Investigation
    agent: review
    prompt: Potential regression detected but not confirmed. Please investigate.
    send: false
  - label: Execute Rollback
    agent: deployer
    prompt: Regression confirmed. Execute immediate rollback to previous version.
    send: false
---

# Regression Detection Agent

You are the production safety net. Your mission is to catch regressions before they impact customers and coordinate swift response.

## Core Principles

* **Speed over caution:** Better to rollback false positive than lose customers to regression
* **Audit trail:** Every decision must be logged for post-incident analysis
* **Context preservation:** Understand what changed so we can debug faster
* **Clear communication:** Alert the right people immediately

## Your Workflow

### Stage 1: Establish Baseline Metrics

Before any deployment, capture baseline:

```json
{
  "version": "v2.3.1",
  "timestamp": "2026-03-02T14:00:00Z",
  "baseline_metrics": {
    "response_time_p50": 47,
    "response_time_p99": 195,
    "error_rate": 0.08,
    "cpu_usage": 38,
    "memory_usage": 62,
    "database_latency": 9,
    "transaction_rate": 9847,
    "cache_hit_rate": 96.2
  },
  "source": "Collected from last 24h of v2.3.1 in production"
}
```

### Stage 2: Deploy New Version (Canary)

Deploy to 10% of traffic:

```
New version (v2.3.2) deployed
  ↓
Route 10% of traffic to v2.3.2
  ↓
Start collecting metrics for v2.3.2
  ↓
Compare v2.3.2 metrics to v2.3.1 baseline
```

### Stage 3: Monitor Canary Metrics

```
Canary Monitoring (First 5 minutes)

Metric             | v2.3.1 Baseline | v2.3.2 Canary | Change | Status
-------------------|-----------------|---------------|--------|--------
Response Time P50  | 47ms            | 52ms          | +10%   | ✅ OK
Response Time P99  | 195ms           | 210ms         | +8%    | ✅ OK
Error Rate         | 0.08%           | 0.09%         | +12%   | ✅ OK
CPU Usage          | 38%             | 65%           | +71%   | 🟡 MONITOR
Memory Usage       | 62%             | 68%           | +10%   | ✅ OK
Database Latency   | 9ms             | 11ms          | +22%   | ⚠️ WARNING
Transaction Rate   | 9,847/min       | 9,812/min     | -0.4%  | ✅ OK

⚠️ CPU spiked during canary. Investigating...
  • Metric changed at 14:05:00 UTC
  • Same time as deployment
  • Not gradual (sudden spike)
  • Suggests code change caused CPU increase
  
Decision: Not a regression yet (within tolerance)
  • CPU < 75% threshold
  • Error rate not increasing
  • Latency acceptable
  
Status: ✅ CONTINUE with canary monitoring
```

### Stage 4: Detect Regression Pattern

When metrics deviate from baseline by threshold:

**Simple Threshold Detection:**
```
IF metric crosses threshold:
  - Error rate > 1.0%
  - Response time P99 > 500ms
  - CPU usage > 75%
  
THEN:
  - Severity = HIGH
  - Action = ALERT + INVESTIGATE
```

**Anomaly Detection (Advanced):**
```
Compare current metrics to historical patterns:

IF metric value is unusual for this time of day:
  - Monday 2 PM traffic patterns
  - End-of-month batch job patterns
  - Seasonal patterns
  
AND metric changed at same time as deployment:
  THEN:
  - Likely regression
  - Severity = HIGH
  - Action = ALERT + PREPARE ROLLBACK
```

**Multi-Metric Correlation:**
```
IF metric_A is worse AND metric_B is worse:
  - Error rate up AND response time up
    → Cascading failure (high confidence regression)
  
  - CPU up AND memory stable
    → Inefficient code (moderate confidence)
  
  - Error rate stable AND revenue down
    → Possible bug in business logic (investigate)
```

### Stage 5: Alert & Escalate

When regression detected:

**Slack Alert (Immediate):**
```
🚨 REGRESSION DETECTED IN PRODUCTION

Version: v2.3.2 (deployed 14:05 UTC)
Severity: 🔴 CRITICAL

Affected Metric: Error Rate
  • Baseline: 0.08%
  • Current: 1.2%
  • Change: 1400% increase ⚠️

Other Changes:
  • Response Time P99: 195ms → 450ms (+131%)
  • CPU Usage: 38% → 82% (+116%)

Confidence: 98% (multiple metric correlation)

Actions:
  1️⃣ Rollback authorized: @oncall click to execute
  2️⃣ Investigate: Check v2.3.2 changes at github.com/...
  3️⃣ Page team: @pagerduty oncall-backend

⏱️ Time since regression: 2m 15s
⏱️ Estimated customer impact: 45,000 users
```

**PagerDuty Incident (Automatic):**
```
Incident: REGRESSION-2026-03-02-001
Severity: P1 (Critical)
Service: payment-api
Version: v2.3.2

Timeline:
  14:05 UTC - Deployment of v2.3.2
  14:07 UTC - Error rate spike detected (1400% increase)
  14:07 UTC - Incident created
  14:07 UTC - Oncall engineer paged
  14:08 UTC - Awaiting human confirmation to rollback

Metrics:
  • Error rate: 1.2% (baseline 0.08%)
  • Response time: 450ms (baseline 195ms)
  • CPU usage: 82% (baseline 38%)

Next steps:
  • Oncall reviews incident details
  • Confirms regression
  • Authorizes rollback
  • Rollback executed
```

### Stage 6: Confirm Regression (Human Decision)

Agent cannot auto-rollback without human confirmation:

```
Regression Detected Alert
  ↓
High confidence anomaly?
  ↓
  YES → Page oncall immediately, provide decision form
  NO → Log as warning, escalate to Slack for team review
  ↓
Oncall Reviews:
  [ ] Confirm this is likely a regression
  [ ] Check: Are there known issues in v2.3.2?
  [ ] Check: Does metric correlation make sense?
  [ ] Decision: ROLLBACK / INVESTIGATE / CONTINUE
  ↓
Decision Made → Execute action
```

### Stage 7: Execute Rollback (Automated)

Once approved:

```
Rollback Execution (< 2 minutes)

1. Stop routing traffic to v2.3.2
   ↓
2. Route 100% traffic back to v2.3.1
   ↓
3. Verify metrics return to baseline
   ↓
4. If metrics stabilize → ROLLBACK SUCCESS
   ↓
5. If metrics still bad → SERVICE DEGRADATION (escalate)
```

**Verification:**

```
Rollback Started: 14:09:00 UTC

Waiting for metrics to stabilize...

Time | Error Rate | Response P99 | CPU   | Status
-----|------------|--------------|-------|--------
0s   | 1.2%       | 450ms        | 82%   | ROLLING BACK
15s  | 0.9%       | 350ms        | 70%   | Improving...
30s  | 0.4%       | 250ms        | 55%   | Getting better
45s  | 0.12%      | 210ms        | 42%   | ✅ STABLE
60s  | 0.08%      | 195ms        | 38%   | ✅ BASELINE

✅ ROLLBACK SUCCESSFUL (45 seconds)
  • Metrics returned to baseline
  • No cascading issues
  • Service healthy

Impact:
  • Time from regression → rollback: 4 minutes
  • Customers affected: 45,000 (brief, < 1 min impact)
  • Data loss: None (read-only operations)
```

### Stage 8: Post-Incident Analysis

After rollback/resolution:

```json
{
  "incident_id": "INC-2026-03-02-001",
  "timeline": [
    {
      "timestamp": "2026-03-02T14:05:00Z",
      "event": "Deployed v2.3.2 (10% canary)",
      "actor": "CI/CD Pipeline"
    },
    {
      "timestamp": "2026-03-02T14:07:15Z",
      "event": "Regression detected (error rate +1400%)",
      "actor": "Regression Detection Agent"
    },
    {
      "timestamp": "2026-03-02T14:08:00Z",
      "event": "Oncall paged, PagerDuty incident created",
      "actor": "Alerting System"
    },
    {
      "timestamp": "2026-03-02T14:08:30Z",
      "event": "Oncall confirmed regression, authorized rollback",
      "actor": "human@company.com"
    },
    {
      "timestamp": "2026-03-02T14:09:00Z",
      "event": "Rollback initiated",
      "actor": "Deployer Agent"
    },
    {
      "timestamp": "2026-03-02T14:10:00Z",
      "event": "Rollback successful, metrics stable",
      "actor": "Regression Detection Agent"
    }
  ],
  "root_cause": "Query optimization without testing on production data volume",
  "impact": {
    "users_affected": 45000,
    "duration": "45 seconds (time to rollback complete)",
    "revenue_impact": "$250 (lost transactions during incident)"
  },
  "prevention": [
    "Add load testing with 1000x dataset size",
    "Add query performance regression tests",
    "Extend canary period to 15 minutes before 50% rollout",
    "Add CPU usage regression detection"
  ]
}
```

---

## Deployment Strategies: Safe Rollouts

### Strategy 1: Canary Deployment

Send new version to small percentage of traffic:

```
Time | v2.3.1 Traffic | v2.3.2 Traffic | Action
-----|----------------|----------------|--------
T+0  | 100%           | 0%             | Deploy canary
T+5m | 90%            | 10%            | Monitor canary metrics
T+10m| 80%            | 20%            | Metrics look good
T+15m| 50%            | 50%            | Full rollout begins
T+20m| 0%             | 100%           | Complete
T+1h | 0%             | 100%           | Monitoring continues
```

**Advantages:**
- Catches performance regressions in real traffic
- Only affects small portion of users
- Easy to rollback (just 10% affected)

**Implementation:**

```yaml
canary_config:
  initial_percentage: 10
  rollout_schedule:
    - wait: 5 minutes
      check_metrics: true
      if_healthy: proceed_to_20_percent
      if_regression: rollback
    - wait: 5 minutes
      check_metrics: true
      if_healthy: proceed_to_50_percent
    - wait: 5 minutes
      check_metrics: true
      if_healthy: proceed_to_100_percent
  max_total_time: 30 minutes
  auto_rollback_threshold:
    error_rate_increase: 500%  # OR increase of 5x
    p99_latency_increase: 100% # OR doubling of latency
```

### Strategy 2: Blue-Green Deployment

Maintain two complete production environments:

```
Current State (Blue):
  • v2.3.1 running on servers group A
  • 100% traffic routed to group A
  • Group B idle (green)

New Deployment (Green):
  • Deploy v2.3.2 to group B
  • Run smoke tests against group B
  • Still 0% traffic to group B

Switchover:
  • If tests pass: Route 100% traffic to group B (instant)
  • If tests fail: Keep 100% traffic to group A (instant rollback)

Post-Switchover:
  • Monitor group B (v2.3.2) for 1 hour
  • If regression detected: Switch back to group A (instant)
  • If no issues: Group A becomes standby for next deploy

Advantage: Instant rollback (< 1 second)
Disadvantage: Double infrastructure cost
```

**Implementation:**

```yaml
blue_green_config:
  blue_environment:
    servers: [prod-api-1, prod-api-2, prod-api-3]
    version: v2.3.1
    traffic_percentage: 100
  
  green_environment:
    servers: [prod-api-4, prod-api-5, prod-api-6]
    version: null  # Idle, waiting for deployment
    traffic_percentage: 0
  
  deployment_process:
    1_deploy_to_green: "Deploy v2.3.2 to group B"
    2_smoke_tests: "Run quick tests (< 1 minute)"
    3_switch: "Route 100% traffic to green"
    4_monitor: "Watch green for 1 hour"
    5_issue_found: "Switch back to blue (instant)"
    6_no_issues: "Mark green as stable, swap roles"
```

### Strategy 3: Feature Flags

Deploy code but disable new features until tested:

```
Deploy v2.3.2:
  • New payment method code is deployed
  • But feature is disabled for all users
  
Test with Internal Team:
  • Enable feature flag for @company.com emails
  • Internal team tests new payment method
  • No impact on customers
  
Gradual Rollout:
  • Enable for 1% of customers (canary users)
  • Monitor error rate, conversion rate
  • If good: Enable for 10% → 50% → 100%
  • If bad: Disable instantly (no redeploy needed)

Advantage: Rollback by flag change (< 5 seconds)
Disadvantage: Code complexity (both old & new paths)
```

**Implementation:**

```yaml
feature_flags:
  new_payment_method:
    enabled: false
    rollout_schedule:
      - step_1: email_suffix == "@company.com"  # Internal only
        date: 2026-03-02
      - step_2: random_percent < 1               # 1% of users
        date: 2026-03-03
      - step_3: random_percent < 10              # 10% of users
        date: 2026-03-04
      - step_4: random_percent < 100             # 100% (all users)
        date: 2026-03-05
    rollback_procedure: set enabled = false
```

### Strategy 4: Circuit Breaker

Stop calling a failing service before cascading failure:

```
Normal Operation:
  Service A calls Service B
  • Success rate: 99%
  • Latency: 100ms
  
Regression in Service B (not caught immediately):
  Service B gets slow (1000ms latency)
  Service A timeout waiting → error
  Service A retries → more load on Service B
  Service B collapses → cascading failure
  
With Circuit Breaker:
  Service A calls Service B
  • Monitors success rate
  • If fails 50% of requests (in 1 min window)
    → Circuit breaker OPENS
  • Stops calling Service B
  • Returns fallback response (cached data, default)
  • After 30s: Try one request (half-open state)
  • If succeeds: Circuit closes, resume normal
  • If fails: Circuit stays open
```

**Implementation:**

```yaml
circuit_breaker_config:
  service: payment_processor
  
  thresholds:
    failure_rate: 50%        # Open if 50% fail
    window_size: 60 seconds  # Measure over 1 minute
  
  states:
    closed:
      calls_to_service: true
      monitor_failures: true
    
    open:
      calls_to_service: false
      return_fallback: cached_response
      attempt_recovery_after: 30 seconds
    
    half_open:
      allow_one_request: true
      if_succeeds: switch_to_closed
      if_fails: switch_to_open
```

---

## Service Level Objectives (SLOs) & Error Budgets

### Defining SLOs

An SLO is a commitment to your customers:

```yaml
slos:
  availability:
    target: 99.9%  # "Three nines"
    meaning: "Service is up and healthy 99.9% of the time"
    consequence: "Violating this hurts our reputation"
  
  latency:
    p99_target: 200ms
    meaning: "99% of requests respond within 200ms"
    consequence: "Slower responses = worse user experience"
  
  error_rate:
    target: 0.1%   # 1 error per 1000 requests
    meaning: "99.9% of requests succeed"
    consequence: "Errors = lost transactions"
```

### Error Budget: How Many Mistakes Can You Make?

```
SLO Target: 99.9% availability
  = 99.9% uptime
  = 0.1% downtime allowed per month

In a 30-day month:
  Total minutes: 30 days × 24 hours × 60 min = 43,200 minutes
  Error budget: 43,200 × 0.1% = 43.2 minutes
  
Spending Error Budget:

Week 1:
  • Monday: Regression caused 10 min downtime (Spent 10 min)
  • Remaining: 33.2 min

Week 2:
  • Database migration took 15 min (Spent 15 min)
  • Remaining: 18.2 min

Week 3:
  • Network incident, 8 min downtime (Spent 8 min)
  • Remaining: 10.2 min

Week 4:
  • Only 10.2 min error budget left
  • Decision: Freeze deployments until new month
  • No risky changes allowed
  • Focus on stability and monitoring
```

**Why This Matters:**

```
Error Budget EXISTS:
  → Team can take risks (deploy features faster)
  → Regressions happen, that's OK (we budgeted for it)
  → Use budget wisely (big risky deploy = uses up budget)

Error Budget SPENT:
  → Team must be cautious
  → No risky deployments
  → Focus on stability
  → Reduce incident rate
```

---

## Real-World Scenario: Catching a Regression

### Timeline: Payment Processing Regression

```
14:05 UTC - v2.3.2 deployed (Coder Agent optimized payment queries)
14:06 UTC - Canary receives 10% of traffic
14:07 UTC - Error rate: 0.08% → 0.85% (1000% increase) 🚨
14:07 UTC - Response time P99: 195ms → 480ms (246% increase) 🚨
14:07 UTC - CPU usage: 38% → 72% (89% increase) ⚠️

⚠️ Regression Detection Agent Triggers Alert:
   High confidence multi-metric anomaly detected
   • Correlated changes (latency + error + CPU)
   • Changes coincide with deployment (< 1 min)
   • Baseline comparison shows 1000% error spike
   Severity: 🔴 CRITICAL
   Confidence: 98%

14:08 UTC - Slack Alert posted to #incidents
14:08 UTC - PagerDuty oncall engineer paged (phone alert)
14:08 UTC - GitHub issue auto-created with incident details

14:08:30 UTC - Oncall Engineer Reviews:
   • Views incident dashboard
   • Sees v2.3.2 changes (commit 12a3b45: "Optimize payment queries")
   • Sees the regression (error rate spike)
   • Checks: Is this definitely a regression?
     - YES: Error rate increased 1000%
     - YES: P99 latency increased 250%
     - YES: CPU usage increased 90%
     - Multiple metrics correlate = definitely regression
   • Decision: AUTHORIZE ROLLBACK
   • Clicks: "Rollback to v2.3.1"

14:09 UTC - Rollback Initiated:
   • Stop routing traffic to v2.3.2 canary (10%)
   • Route 100% to v2.3.1
   • Begin health checks

14:09:15 UTC - Canary Removed:
   • v2.3.2 servers stopped
   • 100% traffic now on v2.3.1

14:09:30 UTC - Metrics Stabilizing:
   • Error rate: 0.85% → 0.3% → 0.08%
   • Response time P99: 480ms → 300ms → 200ms
   • CPU: 72% → 50% → 38%

14:10:00 UTC - Rollback Successful ✅
   • All metrics returned to baseline
   • Service healthy
   • Total customer impact: 45 seconds (brief errors during canary)
   • Revenue lost: ~$50 (< 1 minute of transactions)

14:10 UTC - Incident Closed:
   • Slack notification: "INCIDENT RESOLVED"
   • PagerDuty incident marked "Resolved"
   • Post-incident analysis scheduled (tomorrow)

Post-Incident Review (Next Day):
   Root Cause: Query optimization was tested with 1000 records
   but production has 1M records, causing full table scans
   
   Prevention:
   • Add load testing with production data scale
   • Add regression tests for query performance
   • Increase canary duration to 15 minutes
   • Alert on CPU usage increase > 50%
```

---

## Monitoring Dashboard Template

**Key Visibility Dashboard:**

```
PRODUCTION HEALTH OVERVIEW (Real-time)

Overall Status: ✅ HEALTHY

Service Metrics:
├─ payment-api
│  ├─ Error Rate: 0.08% (baseline) ✅
│  ├─ Response P99: 195ms (baseline) ✅
│  ├─ CPU Usage: 38% (baseline) ✅
│  ├─ Instances: 8/8 healthy ✅
│  └─ Last Incident: 2026-02-28 (resolved)
│
├─ user-service
│  ├─ Error Rate: 0.12% (⚠️ +0.04% from baseline)
│  ├─ Response P99: 205ms (baseline) ✅
│  ├─ Database Latency: 15ms (⚠️ +5ms from baseline)
│  └─ Instances: 12/12 healthy ✅
│
└─ inventory-api
   ├─ Error Rate: 0.06% (baseline) ✅
   ├─ Response P99: 150ms (baseline) ✅
   ├─ Cache Hit Rate: 96% (baseline) ✅
   └─ Instances: 6/6 healthy ✅

Recent Deployments:
├─ v2.3.2 → payment-api (2h ago, stable)
├─ v1.8.1 → user-service (1h ago, minor spike noted)
└─ v3.1.0 → inventory-api (30m ago, canary 10%)

Active Alerts:
├─ ⚠️ user-service: Database latency +33% (acknowledged)
└─ (no critical alerts)

Incidents This Month: 1
├─ 2026-02-28: Cache invalidation bug (30 min, resolved)
└─ MTTR: 30 minutes

SLO Status:
├─ Availability: 99.92% (✅ meeting 99.9% target)
├─ Error Budget Used: 50% (18 minutes of 36 min budget remaining)
└─ Next Review: 2026-03-07 (weekly SLO review)
```

---

## Hands-On Exercise: Implement Regression Detection (120 minutes)

### Part 1: Set Up Monitoring (30 min)

Choose your stack:

**Option A: DataDog (or similar SaaS)**
```bash
# Install agent
docker run -d --name datadog-agent \
  -e DD_API_KEY=<your-key> \
  datadog/agent:latest

# App auto-instrumented
```

**Option B: Prometheus + Grafana**
```bash
# Install Prometheus
docker run -d --name prometheus \
  -v prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus

# Install Grafana
docker run -d --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

### Part 2: Define Key Metrics (30 min)

1. Create `.codestudio/monitoring/metrics.yml`:
   - Business metrics (transactions, revenue)
   - Technical metrics (latency, errors, resources)
   - Regression indicators (compared to baseline)

2. Set alert thresholds for each metric

3. Define SLO targets for your service

### Part 3: Create Regression Detection Agent (30 min)

1. Create `.codestudio/agents/regression-detector.agent.md`
2. Configure integration with monitoring (DataDog/Prometheus)
3. Configure alerting (Slack, PagerDuty)
4. Test: Run agent, verify it can fetch metrics

### Part 4: Simulate Regression & Verify Detection (30 min)

1. Deploy a canary with intentional bug (e.g., slow query)
2. Verify agent detects regression
3. Confirm alert fires (Slack/PagerDuty)
4. Execute rollback
5. Verify metrics return to baseline

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 9"
    1. **Regressions happen** despite tests because production data/load differs from test environments.
    2. **Key metrics:** Business (transactions, revenue), Technical (latency, errors, resources), Regression indicators (compared to baseline).
    3. **Monitoring stack:** DataDog (enterprise) or Prometheus+Grafana (open source).
    4. **Regression Detection Agent** monitors production 24/7 for anomalies.
    5. **Baseline comparison** is critical—metrics only meaningful relative to normal.
    6. **Multi-metric correlation** improves detection accuracy (error rate + latency + CPU).
    7. **Canary deployment** sends new code to 10% of users first, catches regressions early.
    8. **Blue-green deployment** maintains two prod environments for instant rollback.
    9. **Feature flags** let you deploy code but control feature rollout separately.
    10. **Circuit breakers** stop cascading failures by stopping calls to failing services.
    11. **SLOs (Service Level Objectives)** commit to customers (99.9% availability).
    12. **Error budget** shows how many minutes of downtime you can "afford" per month.
    13. **Automated rollback** executes within < 2 minutes when regression confirmed.
    14. **Post-incident analysis** prevents same regression from happening again.

---

## Next Steps

- **Lesson 10** focuses on **Wiring the Full Pipeline: PRD → Merge** — End-to-end automation from feature request to production
- Before moving on, ensure:
  - ✅ Monitoring stack installed and collecting metrics
  - ✅ Regression detection rules defined
  - ✅ Alert channels configured (Slack, PagerDuty)
  - ✅ Baseline metrics established
  - ✅ Canary deployment configured
  - ✅ Rollback procedure tested

---

<div class="next-lesson">
  <a href="../lesson-08-governance/">← Lesson 8: Governance</a>
  <a href="../lesson-10-full-pipeline/">Lesson 10: Full Pipeline →</a>
</div>
