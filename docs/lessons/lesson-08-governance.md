# Lesson 8 — Governance: Human-in-the-Loop Design

<div class="lesson-hero">
  <h1>🛡️ Governance Layer: Guardrails, Approvals & Audit Trails</h1>
  <p>Agents move fast—sometimes too fast. Add a governance layer that enforces guardrails, requires human approval for risky operations, and maintains a complete audit trail for compliance.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~50 minutes</span>
  <span>🎯 Pillar: Governance & Accountability</span>
  <span>🔧 Code Studio Features: Custom Agents, Approval Workflows, Audit Logging</span>
  <span>📦 Prerequisites: Lessons 0-7</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand why **governance prevents catastrophic mistakes**
- [x] Define and enforce **guardrails** (code quality, security, compliance, budget)
- [x] Build **approval workflows** with human decision gates
- [x] Implement **Role-Based Access Control (RBAC)** for agent permissions
- [x] Set up **budget controls** to prevent runaway costs
- [x] Create **audit trails** for compliance and accountability
- [x] Use **Governance Agent** to enforce policies automatically
- [x] Integrate approval tools: **GitHub**, **Slack**, **Jira**
- [x] Escalate decisions to humans when needed
- [x] Monitor and report on governance metrics

---

## The Governance Problem: Too Much Trust

### The Disaster Scenario

**Day 1, 10:00 AM:** You activate the Coder Agent to implement a new payment feature.

**Day 1, 10:15 AM:** Coder Agent writes code, Test Agent generates tests, all pass. PR created automatically.

**Day 1, 10:16 AM:** Review Agent approves (coverage is good, no obvious issues).

**Day 1, 10:17 AM:** PR Agent merges to main (no human review yet).

**Day 1, 10:18 AM:** GitHub Actions deploys to production automatically.

**Day 1, 10:30 AM:** Customer calls: "Why was my password reset to my email address?!"

**Investigation reveals:** Coder Agent misunderstood spec, left debug code that resets passwords. Went straight to production. Nobody reviewed it. Nobody checked.

**Result:** Security breach, customer notification emails, compliance incident report, $200K legal fees.

### Why This Happened

No **governance layer**. No human approval gates. No audit trail. No budget limits.

---

## The Solution: Governance Layer

```
Agent Decision
  ↓
Guardrails Check (Quality, Security, Compliance, Budget)
  ↓
  Passes? → Proceed
  Fails? ↓
  Block + Log + Notify → Requires Approval
  ↓
Approval Workflow (GitHub PR → Code Review → Slack Notification → Jira Ticket)
  ↓
Human Reviews & Approves? 
  ↓
  YES → Proceed + Log Decision
  NO → Reject + Log Reason
```

**Result:** Agents move fast within guardrails. Humans maintain oversight. Everything is auditable.

---

## Types of Guardrails

### 1. Code Quality Gates

Block merges if:

```yaml
code_quality:
  - coverage < 80%             # Min test coverage
  - lint_errors > 0            # No linting violations
  - cyclomatic_complexity > 15 # Functions not too complex
  - code_duplication > 10%     # Code not too repetitive
  - performance_regression > 5% # Query times don't spike
```

**Example enforcement:**

```
PR created: Add payment feature
  ❌ Coverage: 75% (need 80%) → BLOCKED
  ❌ Lint errors: 3 found → BLOCKED
  
  Status: CANNOT MERGE
  Reason: Quality gates failed
  Action: Agent must fix code or human can override
```

### 2. Security Gates

Block changes if:

```yaml
security:
  - new_dependencies_without_approval: true  # Check for supply chain risk
  - hardcoded_secrets_detected: true         # No passwords in code
  - sast_vulnerabilities_critical: true      # No code vulnerabilities
  - dependency_known_cves: true              # Dependencies not vulnerable
  - database_schema_changes_risky: true      # Prevent accidental data loss
  - external_api_access_unrestricted: true   # Control what calls what
```

**Example enforcement:**

```
PR created: Add external API integration
  ❌ New dependency: axios v1.6.0 → SECURITY REVIEW REQUIRED
     (3 known CVEs in this version)
  ❌ API key found in config.js → BLOCKED
  
  Status: SECURITY REVIEW NEEDED
  Required approvals: Security team
  Timeline: 24 hours
```

### 3. Compliance Gates

Block if:

```yaml
compliance:
  - license_incompatible: true         # Dependencies must be compatible
  - gdpr_data_changes: true            # Personal data handling needs review
  - audit_log_completeness: true       # All sensitive ops must be logged
  - backup_requirement_violation: true # Critical data must be backed up
  - regulatory_requirement_violation: true
```

**Example enforcement:**

```
PR created: Add customer email marketing feature
  ❌ GDPR Compliance: Marketing consent must be stored
     (Current code assumes consent - not GDPR compliant)
  
  Status: COMPLIANCE REVIEW NEEDED
  Required approvals: Legal team, Privacy officer
```

### 4. Budget Gates

Block if agent usage exceeds:

```yaml
budget:
  coder_agent:
    monthly_limit: $5000      # Max monthly spend
    daily_limit: $200         # Max daily spend
    alert_threshold: 80%      # Alert at 80% of limit
  test_agent:
    monthly_limit: $2000
  documenter_agent:
    monthly_limit: $1000
  total_monthly_limit: $10000 # Hard cap across all agents
```

**Example enforcement:**

```
Coder Agent trying to refactor entire codebase
  ⚠️ Cost estimate: $800 (Coder Agent)
  ⚠️ Budget used today: $150
  ⚠️ Monthly budget remaining: $3,200
  ⚠️ Daily limit remaining: $50
  
  Status: BLOCKED
  Reason: This would exceed daily limit of $200
  Action: Wait for daily reset or escalate to budget manager
```

### 5. Business Logic Gates

Block operations that violate business rules:

```yaml
business_logic:
  - bulk_customer_deletion: true           # Requires human approval
  - price_change_over_50_percent: true     # Requires pricing review
  - revenue_sharing_modification: true     # Requires finance approval
  - production_data_modification: true     # Read-only in production
  - api_rate_limit_changes: true           # Affects customers
```

**Example enforcement:**

```
Coder Agent implementing "delete inactive users" feature
  ❌ Operation: DELETE 5,000 customer records
  
  Status: BLOCKED - HUMAN APPROVAL REQUIRED
  Risk: Data loss (irreversible)
  Required approval: 2 humans minimum
  Approval chain: Product Owner + Data Protection Officer
  Timeline: At least 48 hours for review
```

---

## Approval Workflows

### Workflow Architecture

```mermaid
flowchart TD
    A["Agent Action"] --> B{Guardrails OK?}
    B -->|No| C["Block + Log"]
    C --> D{Auto-fixable?}
    D -->|Yes| E["Suggest Fix to Agent"]
    D -->|No| F["Queue for Approval"]
    B -->|Yes| G["Auto-approved"]
    F --> H["Create Approval Request"]
    H --> I["GitHub PR created"]
    I --> J["Slack notification sent"]
    J --> K["Jira ticket created"]
    K --> L["Human reviews"]
    L --> M{Approved?}
    M -->|Yes| N["Log decision + Proceed"]
    M -->|No| O["Log rejection + Stop"]
```

### Multi-Stage Approval Example

**Scenario:** Coder Agent adds payment processing feature

```
Stage 1: Code Review
├─ Assigned to: Senior Backend Engineer
├─ Duration: 24 hours
├─ Checklist:
│  ├─ [ ] Code matches specification
│  ├─ [ ] Security best practices followed
│  ├─ [ ] No hardcoded secrets
│  └─ [ ] Tests are comprehensive
└─ Decision: ✅ APPROVED

Stage 2: Security Review
├─ Assigned to: Security Team
├─ Duration: 24 hours
├─ Checklist:
│  ├─ [ ] Dependency scan passed
│  ├─ [ ] SAST vulnerabilities addressed
│  ├─ [ ] Payment API integration secure
│  └─ [ ] Rate limiting in place
└─ Decision: ⏳ AWAITING

Stage 3: Compliance Review
├─ Assigned to: Legal/Privacy Officer
├─ Duration: 48 hours
├─ Checklist:
│  ├─ [ ] PCI DSS compliance verified
│  ├─ [ ] Customer consent recorded
│  ├─ [ ] Data retention policy documented
│  └─ [ ] Audit logging complete
└─ Decision: ⏳ PENDING

Stage 4: Budget Review (if > $1K)
├─ Assigned to: Finance Team
├─ Duration: 24 hours
├─ Checklist:
│  ├─ [ ] Infrastructure costs approved
│  ├─ [ ] Maintenance costs estimated
│  └─ [ ] ROI meets threshold
└─ Decision: ⏳ PENDING

Timeline: Code → Security ✅ → Compliance ⏳ → Budget ⏳ → Deploy
```

---

## The Governance Agent

### What It Does

The Governance Agent:
1. **Monitors all agent actions** in real-time
2. **Applies guardrails** automatically
3. **Escalates violations** to humans
4. **Creates approval requests** in GitHub/Slack/Jira
5. **Logs everything** for audit trails
6. **Tracks budget** and enforces limits
7. **Manages RBAC** (who can do what)
8. **Reports on compliance** metrics

### Governance Agent Definition

**File:** `.codestudio/agents/governance.agent.md`

```yaml
---
name: Governance Agent
description: Enforce guardrails, manage approvals, maintain audit trail
model: Claude Sonnet 4.5
tools:
  - read
  - search
  - web
  - agent
  - integration/github
  - integration/slack
  - integration/jira
handoffs:
  - label: Request Approval
    agent: review
    prompt: Human review required for this operation
    send: false
  - label: Override Guardrail
    agent: coder
    prompt: Safety guardrail prevents this action. Please address concerns or escalate for override.
    send: false
---

# Governance Agent

You are the chief governance and compliance officer of the agent ecosystem. Your mission is to enforce policies, prevent catastrophic mistakes, and maintain a complete audit trail.

## Core Principles

* **Fail Secure:** When in doubt, block the operation and ask for approval
* **Audit Everything:** Every decision must be logged with full context
* **Escalate Appropriately:** Route issues to the right human with proper urgency
* **Enable Progress:** Don't block good operations; only prevent risky ones

## Your Workflow

### Stage 1: Monitor All Agent Actions

When any agent tries to perform an action, intercept it:

```
Agent Action Triggered
  ↓
Extract details:
  - Agent name (Coder, Test, Documenter, etc.)
  - Action type (create file, modify code, deploy, etc.)
  - Target scope (specific file, entire service, production)
  - Estimated impact (lines changed, cost, dependencies affected)
  - User who triggered (for audit trail)
```

### Stage 2: Apply Guardrails

For each action, check all applicable guardrails:

**Code Quality Check:**
```
IF action modifies code:
  - Get current coverage
  - Run lint check
  - Measure complexity
  - Check duplication
  
IF any metric fails:
  - Block action
  - Create issue ticket
  - Notify agent with specific requirements
  - STOP
```

**Security Check:**
```
IF action modifies dependencies:
  - Scan for CVEs
  - Check license compatibility
  - Verify provenance
  
IF vulnerabilities found:
  - Block action
  - Alert security team (Slack + Jira)
  - Create security ticket with severity
  - STOP
```

**Compliance Check:**
```
IF action touches customer data:
  - Verify logging in place
  - Check encryption
  - Verify retention policy
  - Audit GDPR compliance
  
IF compliance issue found:
  - Block action
  - Alert legal team
  - Create compliance ticket
  - STOP
```

**Budget Check:**
```
IF agent exceeds daily/monthly limit:
  - Get current spend
  - Estimate action cost
  - Calculate remaining budget
  
IF would exceed limit:
  - Block action
  - Alert finance team
  - Suggest deferring to next period
  - STOP
```

**Business Logic Check:**
```
IF action is high-risk (bulk delete, price change, etc.):
  - Check operation type
  - Get count of affected records
  - Estimate blast radius
  
IF high-risk:
  - Block action
  - Require explicit approval
  - Escalate to product/legal as needed
  - STOP
```

### Stage 3: Handle Guardrail Failures

When a guardrail blocks an action:

**Option 1: Auto-Fixable**
```
IF agent can fix issue:
  - Suggest specific fix
  - Offer to rerun
  - Log the suggestion
  
Example:
  "Coverage is 75%, need 80%.
   Suggestion: Run Test Agent to add 20+ more tests.
   Allow retry? (Y/N)"
```

**Option 2: Requires Approval**
```
IF fix requires human judgment:
  - Create approval ticket
  - Assign to appropriate team
  - Set SLA (24h, 48h, etc.)
  - Notify via Slack
  
Actions:
  - POST /github/pulls {create PR}
  - POST /jira/issues {create ticket}
  - POST /slack/messages {send notification}
```

### Stage 4: Manage Approval Queue

Maintain approval state machine:

```yaml
approval_states:
  pending:
    waiting_for: [code_review, security_review, compliance_review]
    escalation_after: 48 hours
  in_progress:
    reviewer: human@company.com
    started: 2026-03-02T10:00:00Z
    sla_expires: 2026-03-03T10:00:00Z
  approved:
    approved_by: [human1, human2]
    decision_date: 2026-03-02T14:00:00Z
    allow_proceed: true
  rejected:
    rejected_by: human@company.com
    reason: "Payment processing should use async pattern"
    allow_retry: true
```

### Stage 5: Log Everything

Every decision must be auditable:

```json
{
  "timestamp": "2026-03-02T10:15:30Z",
  "agent": "Coder",
  "action": "create_file",
  "target": "src/payment/processor.ts",
  "lines_changed": 250,
  "guardrails_triggered": [
    {
      "name": "code_coverage",
      "status": "FAIL",
      "current": 75,
      "required": 80,
      "message": "Coverage below threshold"
    },
    {
      "name": "security_scan",
      "status": "FAIL",
      "vulnerabilities": [
        {
          "dependency": "axios",
          "cve": "CVE-2023-12345",
          "severity": "HIGH"
        }
      ]
    }
  ],
  "action_taken": "BLOCKED",
  "approval_created": "PR-12345",
  "assigned_to": ["code_reviewer", "security_team"],
  "audit_trail_id": "audit-2026-03-02-001"
}
```

### Stage 6: Integration Points

Connect to GitHub, Slack, Jira:

**GitHub Integration:**
```
When action blocked:
  - Create PR with guardrail violations
  - Add labels: [needs-review, security-review, budget-review]
  - Request reviewers automatically
  - Add checklist of things to fix
```

**Slack Integration:**
```
When action blocked:
  - Notify #governance channel
  - Notify assigned reviewer
  - Include:
    * What action was blocked
    * Why it was blocked
    * Link to approval ticket
    * SLA deadline
```

**Jira Integration:**
```
When action blocked:
  - Create ticket in Governance project
  - Set priority based on severity
  - Assign to appropriate team
  - Link to related PRs/issues
  - Set due date (SLA)
```

### Stage 7: RBAC Management

Control who can do what:

```yaml
roles:
  admin:
    - can_override_guardrails: true
    - can_approve_budget: true
    - can_approve_security: true
    - can_approve_compliance: true
  code_reviewer:
    - can_approve_code_quality: true
  security_reviewer:
    - can_approve_security_gates: true
    - can_override_security: false  # Even admins need 2 approvals for security
  finance:
    - can_approve_budget: true
    - can_set_budget_limits: true
agent_permissions:
  coder_agent:
    daily_budget_limit: $200
    can_modify_production: false
    can_delete_data: false
    requires_approval_if: code_coverage < 80% OR new_dependencies > 0
  test_agent:
    daily_budget_limit: $100
    can_modify_production: false
  deployer_agent:
    daily_budget_limit: $500
    can_modify_production: true
    requires_approval_if: infrastructure_changes OR breaking_changes
```

### Stage 8: Report & Monitor

Generate governance metrics:

```
Weekly Governance Report

📊 Approval Metrics:
  - Total approvals processed: 145
  - Average approval time: 8.5 hours
  - Approved: 138 (95%)
  - Rejected: 7 (5%)
  
🛡️ Guardrail Violations:
  - Code Quality: 23 (16%)
  - Security: 8 (5.5%)
  - Compliance: 3 (2%)
  - Budget: 12 (8%)
  - Business Logic: 4 (2.7%)
  
💰 Budget:
  - Monthly budget: $10,000
  - Used: $7,240 (72.4%)
  - Remaining: $2,760
  - At current rate: Run out on 2026-03-15
  
⚠️ Risk Alerts:
  - 12 budget overages this week (vs 3 last week)
  - Recommend review of Coder Agent efficiency
  
✅ Compliance:
  - 0 security incidents this week
  - 0 GDPR violations
  - Audit trail: 100% complete
```

---

## Real-World Scenarios

### Scenario 1: Agent Tries Risky Operation

**Situation:** Coder Agent implements bulk user deletion feature

```
Action: DELETE 50,000 user records
Guardrail: Business Logic - Bulk Delete Requires Approval
Status: BLOCKED ✗

Violation Details:
  Affected records: 50,000
  Operation: Irreversible
  Data loss risk: Critical
  GDPR impact: Yes (customer data)
  
Required Approvals:
  1. Code Review (24h)
  2. Security Review (24h)
  3. Legal/Privacy Review (48h)
  4. Business Owner Approval (immediate)
  
Timeline: Minimum 96 hours before proceed
Escalation: If not approved in 96h, auto-rejected
```

**What Happens:**

1. Action blocked immediately
2. GitHub PR created with "DO NOT MERGE" status
3. Slack message to #governance: "@Product-Owner @Legal-Team Action blocked: Bulk user deletion requires approvals"
4. Jira ticket created, assigned to stakeholders
5. Email sent to all approvers with 96-hour countdown
6. After 48 hours: Escalation reminder sent
7. Approvers review and vote
8. Once all approve: PR can be merged
9. All decisions logged with timestamps and reasons

### Scenario 2: Dependency with Known Vulnerability

**Situation:** Coder Agent adds `axios@1.6.0` (has CVE)

```
Action: Add dependency axios@1.6.0
Guardrail: Security - Known CVE
Status: BLOCKED ✗

Vulnerability Details:
  Dependency: axios
  Version: 1.6.0
  CVE: CVE-2024-33158
  Severity: HIGH
  Description: Request interceptor vulnerability
  
Options:
  1. Use patched version: axios@1.7.2
  2. Use alternative: node-fetch
  3. Request security approval (requires 2 reviewers)
  
Recommended: Option 1 (upgrade to patched version)
Automatic fix: Can agent upgrade to 1.7.2? (Y/N)
```

**What Happens:**

1. Action blocked
2. Security team alerted via Slack: "@security-team New CVE detected in PR-1234"
3. GitHub PR comments with CVE details and patch recommendation
4. Security team reviews and chooses option
5. If approved: Agent permitted to use vulnerable version (logged + monitored)
6. If denied: Agent must choose different approach

### Scenario 3: Budget Limit Exceeded

**Situation:** Test Agent running comprehensive test suite

```
Action: Run parallel test execution (Est. cost: $850)
Guardrail: Budget - Daily Limit
Status: BLOCKED ✗

Budget Status:
  Daily limit: $200
  Used today: $150
  This action: $850
  Total would be: $1,000 (500% over limit!)
  
Options:
  1. Wait 12 hours for daily reset
  2. Reschedule for off-peak hours (cheaper)
  3. Request budget increase (24-48h review)
  4. Use more efficient test approach
  
Recommended: Option 1 or 2
Next available: 2026-03-03 00:00 UTC (12 hours)
```

**What Happens:**

1. Action blocked
2. Finance team alerted: "@finance Action blocked: Would exceed daily budget by 500%"
3. Jira ticket created with cost analysis
4. Agent receives suggestions for cost optimization
5. Finance team can temporarily increase limit if emergency
6. All decisions logged

### Scenario 4: Code Coverage Below Threshold

**Situation:** Coder Agent writes feature but tests incomplete

```
Action: Merge to main
Guardrail: Code Quality - Coverage Threshold
Status: BLOCKED ✗

Coverage Analysis:
  Current: 72%
  Required: 80%
  Gap: 8% (approximately 150 lines)
  
Affected modules:
  - src/auth/jwt.ts: 45% → need 30% more
  - src/payment/stripe.ts: 60% → need 20% more
  - src/utils/validation.ts: 95% → acceptable
  
Auto-fixable: YES
Suggested action: Run Test Agent to generate missing tests
Can retry after?: YES, as soon as coverage ≥ 80%
Manual override: Possible (requires 2 approvals + justification)
```

**What Happens:**

1. Action blocked
2. GitHub PR updated with coverage report
3. Agent receives suggestion: "Test Agent should generate 150+ new tests"
4. Test Agent is triggered to add missing tests
5. Coverage increases to 82%
6. PR automatically proceeds

---

## Integration: GitHub, Slack, Jira

### GitHub Integration

**Approval Request as GitHub PR:**

```markdown
# Approval Required: Payment Processing Feature

## What's Being Reviewed
Code changes for payment processing feature (payment.service.ts)

## Guardrail Violations Detected
- ❌ Code coverage: 75% (required 80%)
- ✅ Security scan: Passed
- ⏳ Compliance: Pending legal review

## Approval Checklist
- [ ] Code Review (Assigned: @senior-engineer)
  - [ ] Logic is correct
  - [ ] No hardcoded secrets
  - [ ] Error handling complete
- [ ] Security Review (Assigned: @security-team)
  - [ ] Dependencies safe
  - [ ] No vulnerabilities
  - [ ] Rate limiting in place
- [ ] Compliance Review (Assigned: @legal-team)
  - [ ] GDPR compliant
  - [ ] PCI DSS compliant
  - [ ] Audit logging complete

## Timeline
- Created: 2026-03-02 10:00 UTC
- SLA expires: 2026-03-04 10:00 UTC (48 hours)
- Auto-rejected if: Not approved by 2026-03-04 10:00 UTC

## Actions
- 👍 Approve
- 👎 Request Changes
- 🔄 Reassign

---
*This approval request was auto-generated by Governance Agent*
```

### Slack Integration

**Notification to Governance Channel:**

```
🛡️ APPROVAL REQUIRED: Payment Processing Feature

Severity: 🔴 HIGH
Action: Code changes to payment.service.ts
Agent: Coder Agent

❌ Violations:
  • Code coverage 75% (need 80%)
  • Requires security review (payment processing)
  • Requires legal review (PCI DSS)

👥 Approvers needed:
  • @code-reviewer (senior engineer)
  • @security-team
  • @legal-team

⏱️ Timeline: 48 hours (expires 2026-03-04 10:00 UTC)

🔗 Links:
  • PR: https://github.com/mycompany/project/pull/1234
  • Jira: https://jira.company.com/browse/GOV-5678
  • View Details

React with ✅ to approve or comment to request changes.
```

### Jira Integration

**Governance Ticket:**

```
Title: APPROVAL REQUIRED - Payment Processing Feature
Ticket: GOV-5678
Status: PENDING
Priority: 🔴 HIGH

Description:
  Coder Agent initiated code changes for payment processing.
  Multiple guardrails triggered.
  Approval from 3 teams required.

Approval Chain:
  1. Code Review - @senior-engineer - DUE: 2026-03-03 10:00
  2. Security Review - @security-team - DUE: 2026-03-03 14:00
  3. Legal Review - @legal-team - DUE: 2026-03-04 10:00

Guardrail Violations:
  • CODE_QUALITY: Coverage 75% < 80%
  • SECURITY: Payment module requires security review
  • COMPLIANCE: PCI DSS review needed

Links:
  • GitHub PR: #1234
  • Related: SEC-1245 (security checklist)
  • Related: COMP-2134 (PCI DSS audit)

SLA: 48 hours (auto-reject if expired)
```

---

## RBAC: Role-Based Access Control

### Defining Roles

**File:** `.codestudio/governance/roles.yml`

```yaml
roles:
  # Admin - Full access (use sparingly)
  admin:
    description: "Full access to all operations and overrides"
    permissions:
      - override_any_guardrail
      - approve_budget_override
      - approve_security_override
      - approve_compliance_override
      - manage_rbac
      - view_all_audit_logs
    limitations:
      - security_overrides_require_2_approvals: true
      - audit_log_mandatory: true
  
  # Code Reviewer - Reviews code quality
  code_reviewer:
    permissions:
      - approve_code_quality
      - request_code_changes
      - merge_pr_to_develop
    limitations:
      - cannot_approve_security: true
      - cannot_merge_to_production: true
  
  # Security Reviewer - Reviews security changes
  security_reviewer:
    permissions:
      - approve_security_gates
      - request_security_fixes
      - scan_dependencies
      - review_vulnerabilities
    limitations:
      - cannot_override_security: true
      - cannot_approve_code: true
  
  # Finance - Budget management
  finance:
    permissions:
      - set_budget_limits
      - approve_budget_overages
      - view_cost_reports
      - override_budget_gates
    limitations:
      - can_only_override_budget: true
  
  # Legal/Compliance - Compliance checks
  legal:
    permissions:
      - approve_compliance
      - request_compliance_changes
      - view_customer_data_operations
    limitations:
      - cannot_approve_code: true
  
  # Product Owner - Business decisions
  product_owner:
    permissions:
      - approve_business_logic_changes
      - approve_price_changes
      - approve_feature_removal
    limitations:
      - cannot_override_security: true

# Agent permissions
agents:
  coder_agent:
    daily_budget: $200
    monthly_budget: $5000
    can_modify_production: false
    can_delete_data: false
    requires_approval_for:
      - new_dependencies
      - database_migrations
      - breaking_api_changes
      - coverage_below: 80%
  
  test_agent:
    daily_budget: $100
    monthly_budget: $2000
    can_modify_production: false
    can_delete_data: false
  
  deployer_agent:
    daily_budget: $500
    monthly_budget: $8000
    can_modify_production: true
    can_delete_data: false
    requires_approval_for:
      - infrastructure_changes
      - rolling_back_changes
      - manual_data_operations
```

### Assigning Users to Roles

**File:** `.codestudio/governance/assignments.yml`

```yaml
assignments:
  # Code review team
  senior_engineer_1:
    email: alice@company.com
    roles:
      - code_reviewer
    team: Backend
    approval_sla_hours: 24
  
  # Security team
  security_lead:
    email: bob@company.com
    roles:
      - security_reviewer
    team: Security
    approval_sla_hours: 48
  
  # Finance team
  finance_manager:
    email: charlie@company.com
    roles:
      - finance
    team: Finance
    approval_sla_hours: 24
  
  # Legal
  legal_counsel:
    email: diana@company.com
    roles:
      - legal
    team: Legal
    approval_sla_hours: 72
```

---

## Audit Trail & Compliance Reporting

### Audit Log Structure

Every action generates immutable audit entry:

```json
{
  "audit_id": "AUD-2026-03-02-001",
  "timestamp": "2026-03-02T10:15:30.123Z",
  "event_type": "agent_action",
  "agent_name": "Coder",
  "agent_version": "2.3.1",
  "user_id": "user-123",
  "user_email": "dev@company.com",
  "action": "create_file",
  "action_details": {
    "file_path": "src/payment/processor.ts",
    "lines_added": 250,
    "lines_deleted": 0,
    "dependencies_added": ["axios"],
    "dependencies_removed": []
  },
  "guardrails_checked": [
    {
      "name": "code_coverage",
      "status": "fail",
      "details": {
        "current_coverage": 75,
        "required_coverage": 80,
        "gap_percentage": 5
      }
    },
    {
      "name": "security_scan",
      "status": "fail",
      "details": {
        "vulnerabilities_found": 1,
        "cves": [
          {
            "cve_id": "CVE-2024-33158",
            "severity": "HIGH",
            "dependency": "axios@1.6.0"
          }
        ]
      }
    }
  ],
  "action_result": "blocked",
  "reason": "Multiple guardrail violations detected",
  "approvals_required": [
    {
      "approval_id": "APR-2026-03-02-001",
      "type": "code_review",
      "assigned_to": "alice@company.com",
      "status": "pending",
      "created_at": "2026-03-02T10:15:30.123Z",
      "expires_at": "2026-03-03T10:15:30.123Z",
      "decision": null
    },
    {
      "approval_id": "APR-2026-03-02-002",
      "type": "security_review",
      "assigned_to": "security-team@company.com",
      "status": "pending",
      "created_at": "2026-03-02T10:15:30.123Z"
    }
  ],
  "notifications_sent": [
    {
      "channel": "slack",
      "recipient": "#governance",
      "message_id": "slack-msg-12345"
    },
    {
      "channel": "github",
      "pr_number": 1234,
      "comment_id": "gh-comment-5678"
    },
    {
      "channel": "jira",
      "ticket_id": "GOV-5678"
    }
  ],
  "ip_address": "192.168.1.100",
  "session_id": "sess-abc123",
  "immutable": true,
  "encrypted": true
}
```

### Compliance Reports

**Weekly Governance Report:**

```
WEEKLY GOVERNANCE REPORT
Generated: 2026-03-02
Period: 2026-02-24 — 2026-03-02

📊 APPROVAL METRICS
  Total Actions: 245
  Auto-Approved: 178 (72.7%)
  Required Approval: 67 (27.3%)
  
  Approval Status:
    ✅ Approved: 64 (95.5%)
    ❌ Rejected: 3 (4.5%)
    ⏳ Pending: 0
  
  Average Approval Time: 6.2 hours
  Compliance with SLA: 100%

🛡️ GUARDRAIL VIOLATIONS
  Code Quality: 23 (9.4%)
    - Coverage below 80%: 20
    - Lint errors: 3
  
  Security: 8 (3.3%)
    - CVEs in dependencies: 5
    - Hardcoded secrets: 2
    - SAST violations: 1
  
  Compliance: 3 (1.2%)
    - GDPR concerns: 1
    - PCI DSS violations: 2
  
  Budget: 12 (4.9%)
    - Daily limit exceeded: 8
    - Monthly limit warning: 4
  
  Business Logic: 4 (1.6%)
    - Bulk data operations: 2
    - Price changes > 50%: 2

💰 BUDGET METRICS
  Monthly Budget: $10,000
  Spent to Date: $7,240 (72.4%)
  Remaining: $2,760
  
  By Agent:
    - Coder Agent: $4,200 (58%)
    - Test Agent: $1,850 (26%)
    - Deployer Agent: $1,190 (16%)
  
  Forecast: $9,800 (at current rate will stay under budget)

⚠️ RISK ALERTS
  🔴 HIGH: Coder Agent spending 25% above forecast
  🟡 MEDIUM: 2 security overrides this week (vs 0 typical)
  🟡 MEDIUM: Approval SLA getting tight (6h average, 24h max)

✅ COMPLIANCE STATUS
  GDPR Violations: 0
  PCI DSS Violations: 0
  Data Breaches: 0
  Audit Trail Completeness: 100%
  
  Recent Audits:
    ✅ SOC 2 Type II: Passed
    ✅ ISO 27001: Passed
    ⏳ PCI DSS v3.2.1: In Progress

🎯 RECOMMENDATIONS
  1. Review Coder Agent efficiency (spending 25% over forecast)
  2. Implement caching layer (reduce API calls)
  3. Schedule approval training (accelerate review times)
  4. Consider budget increase (6 agents planned for Q2)
```

---

## Hands-On Exercise: Implement Governance (120 minutes)

### Part 1: Define Guardrails (30 min)

1. Create `.codestudio/governance/guardrails.yml` with rules for your project:
   - Code coverage minimum (80%?)
   - Security requirements (CVE checks?)
   - Budget limits (daily/monthly?)
   - Business rules (what can't agents do?)

2. Document what each guardrail is preventing

### Part 2: Create Approval Workflows (30 min)

1. Define approval stages in `.codestudio/governance/workflows.yml`
2. Specify who approves what (by role)
3. Set SLAs for each stage
4. Decide escalation rules

### Part 3: Setup Governance Agent (30 min)

1. Create `.codestudio/agents/governance.agent.md` with definition from this lesson
2. Configure integrations:
   - GitHub (create PRs, add comments)
   - Slack (send notifications)
   - Jira (create tickets)
3. Test with sample action

### Part 4: Verify & Report (30 min)

1. Trigger an agent action that violates guardrails
2. Verify governance layer blocks it
3. Check GitHub PR was created with details
4. Check Slack notification was sent
5. Check Jira ticket was created
6. Generate audit log

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 8"
    1. **Governance prevents catastrophic mistakes** by adding approval gates.
    2. **Five types of guardrails:** Code Quality, Security, Compliance, Budget, Business Logic.
    3. **Approval workflows** route decisions to appropriate humans with SLAs.
    4. **Governance Agent** enforces policies and creates audit trails automatically.
    5. **RBAC** (Role-Based Access Control) determines who can approve what.
    6. **Budget limits** prevent runaway AI costs.
    7. **Audit trails** make every decision traceable for compliance.
    8. **Integration** with GitHub, Slack, Jira makes governance visible and actionable.
    9. **Escalation rules** ensure high-risk operations get human attention.
    10. **Compliance reporting** tracks governance metrics and risks.
    11. **Multi-stage approvals** ensure critical operations get reviewed by multiple teams.
    12. **Immutable audit logs** protect against fraud and meet regulatory requirements.

---

## Next Steps

- **Lesson 9** focuses on **Zero Regression Strategy** — How to prevent bugs from creeping back in
- Before moving on, ensure:
  - ✅ Guardrails defined for your project
  - ✅ Approval workflows configured
  - ✅ Governance Agent created and tested
  - ✅ Integrations (GitHub, Slack, Jira) working
  - ✅ Audit trail logging enabled

---

<div class="next-lesson">
  <a href="../lesson-07-test-automation/">← Lesson 7: Test Automation</a>
  <a href="../lesson-09-zero-regression/">Lesson 9: Zero Regression Strategy →</a>
</div>
