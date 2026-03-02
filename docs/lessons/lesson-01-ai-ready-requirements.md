# Lesson 1 — Writing AI-Ready Requirements

<div class="lesson-hero">
  <h1>📋 Backlog Quality: The Foundation Everything Else Depends On</h1>
  <p>Learn how to write requirements, user stories, and tasks that AI agents can understand, plan, and execute without ambiguity.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~20 minutes</span>
  <span>🎯 Pillar: Backlog Quality</span>
  <span>🔧 Code Studio Features: Plan Mode, Ask Mode, Add Context</span>
  <span>📦 Prerequisites: Lesson 0</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand why standard user stories fail when given to AI agents
- [x] Write requirements using the AI-Ready ticket anatomy
- [x] Define crisp acceptance criteria in a format Plan Mode can execute
- [x] Use Code Studio's **Plan Mode** to validate your requirements before coding begins
- [x] Use **Ask Mode** to clarify requirements against your existing codebase
- [x] Build a reusable ticket template your whole team can follow

---

## The Core Problem: AI Cannot Guess Intent

When a human developer reads a vague ticket like:

> *"Improve the dashboard performance"*

…they ask questions in stand-up, look at Slack history, recall past conversations, and fill the gaps with context they've accumulated over months. They carry **implicit knowledge**.

AI agents carry only what you give them. No Slack history. No hallway conversations. No institutional memory. When the requirement is vague:

- The agent **makes assumptions** — and those assumptions may not match your intent
- The agent **over-engineers** — adding features you didn't want
- The agent **under-delivers** — changing only one thing when the ticket meant something broader
- The agent **asks too many clarifying questions** — slowing down the automation benefit

!!! warning "The Rule"
    **Garbage in = Garbage out.**  
    The quality of AI-generated code is a direct reflection of the quality of the requirement given to the agent.

The good news: writing AI-ready requirements is a skill, not a talent. It follows a repeatable structure.

---

## What Makes a Requirement "AI-Ready"?

A requirement is AI-ready when an agent reading it for the first time can answer all five questions:

| Question | Agent needs to know |
|----------|-------------------|
| **What?** | Exactly what must be built, changed, or fixed |
| **Why?** | The business reason — helps the agent make better decisions on details |
| **Where?** | Which files, modules, components, or APIs are in scope |
| **How do I know it's done?** | Specific, testable acceptance criteria |
| **What is out of scope?** | Explicit boundaries so the agent doesn't over-build |

---

## The AI-Ready Ticket Anatomy

Every ticket — whether it lives in Jira, GitHub Issues, Linear, or a Markdown file — should follow this structure:

```markdown
## [TICKET-ID] Title: Short, action-oriented description

### Context
One to three sentences explaining WHY this change is needed.
What problem does it solve? What user impact does it have?

### Scope
- Module / component / file(s) affected: [list them]
- API endpoints affected: [list them or "none"]
- Database changes: [yes/no — if yes, describe]
- UI changes: [yes/no — if yes, describe the screens]

### Acceptance Criteria
Each criterion must be independently testable.

- [ ] AC1: [Specific, measurable outcome]
- [ ] AC2: [Specific, measurable outcome]
- [ ] AC3: [Specific, measurable outcome]

### Out of Scope
- [Thing that might seem related but is NOT part of this ticket]
- [Another boundary]

### Technical Notes (Optional)
- Preferred approach, constraints, or patterns to follow
- Links to relevant ADRs, design docs, or previous PRs
- Known edge cases to handle

### Definition of Done
- [ ] All acceptance criteria pass
- [ ] Unit tests written and passing
- [ ] No regressions in existing tests
- [ ] PR reviewed and approved
```

---

## Bad vs Good: Side-by-Side Examples

### Example 1 — Authentication Feature

=== "❌ Bad Ticket (AI will struggle)"

    ```
    Title: Fix login

    We've been having issues with the login page.
    Users are complaining. Please fix it.
    ```

    **Why this fails:**
    - "Issues" is undefined — is it a bug? A UX problem? A performance issue?
    - "Users are complaining" gives no data
    - No scope — which file, which function?
    - No acceptance criteria — how do you know it's fixed?
    - The agent will either guess, or ask 10 follow-up questions

=== "✅ Good Ticket (AI can execute)"

    ```markdown
    ## [AUTH-042] Fix: Login fails silently when email contains uppercase letters

    ### Context
    Users with email addresses containing uppercase letters (e.g., John@Example.com)
    cannot log in. The login form submits successfully (200 OK) but no session is
    created. This affects ~12% of users based on support tickets filed this week.

    ### Scope
    - File: `src/auth/login.service.ts` — `validateCredentials()` function
    - File: `src/auth/login.controller.ts` — POST `/api/auth/login` endpoint
    - No UI changes required
    - No database schema changes

    ### Acceptance Criteria
    - [ ] AC1: Login succeeds when email is provided in any case combination
            (e.g., USER@EXAMPLE.COM, user@example.com, User@Example.com)
    - [ ] AC2: Email comparison is case-insensitive in `validateCredentials()`
    - [ ] AC3: Existing users with lowercase emails continue to work unchanged
    - [ ] AC4: Unit test added for `validateCredentials()` covering 3 case variants
    - [ ] AC5: No change to password validation behaviour

    ### Out of Scope
    - Password reset flow (separate ticket AUTH-043)
    - OAuth / SSO providers
    - Email normalization at registration time

    ### Technical Notes
    - Use `.toLowerCase()` before database lookup, not at storage time
    - See ADR-012 for our email handling policy
    ```

---

### Example 2 — Performance Improvement

=== "❌ Bad Ticket (AI will over-engineer)"

    ```
    Title: Dashboard is slow

    The dashboard takes too long to load.
    Make it faster.
    ```

    **Why this fails:**
    - "Too long" is not measurable — 3s? 30s?
    - "Make it faster" could mean anything: caching, query optimization,
      pagination, lazy loading, CDN, code splitting...
    - The agent may rewrite the entire dashboard when only one query needs fixing

=== "✅ Good Ticket (AI knows exactly what to do)"

    ```markdown
    ## [PERF-017] Optimise: Dashboard initial load exceeds 4s due to N+1 query

    ### Context
    The main dashboard (`/dashboard`) currently loads in 4.2s on average (P50).
    Profiling shows the bottleneck is a N+1 query in `DashboardService.getWidgets()`.
    Target: reduce to under 1.5s (P50) without changing the UI or data displayed.

    ### Scope
    - File: `src/dashboard/dashboard.service.ts` — `getWidgets()` method
    - File: `src/dashboard/dashboard.repository.ts` — related query methods
    - No UI changes
    - No API contract changes (same response shape)

    ### Acceptance Criteria
    - [ ] AC1: `getWidgets()` issues a maximum of 2 database queries
            (currently issues 1 + N queries where N = widget count)
    - [ ] AC2: Dashboard load time is under 1.5s (P50) measured via
            existing Lighthouse CI script
    - [ ] AC3: Response payload is identical to current (same fields, same order)
    - [ ] AC4: Existing integration test `dashboard.service.spec.ts` passes unchanged
    - [ ] AC5: A new unit test covers the optimised query method

    ### Out of Scope
    - Other dashboard pages or widgets not in `getWidgets()`
    - Frontend rendering performance
    - Caching layer (planned for PERF-020)

    ### Technical Notes
    - Use eager loading / JOIN instead of lazy loading
    - ORM: TypeORM — see `src/database/typeorm.config.ts`
    ```

---

### Example 3 — New Feature

=== "❌ Bad Ticket"

    ```
    Title: Add export to CSV

    Users want to export data.
    Add a CSV export button somewhere.
    ```

=== "✅ Good Ticket"

    ```markdown
    ## [FEAT-089] Add: CSV export for the Reports table

    ### Context
    Finance team needs to export the Reports table data to Excel for monthly
    analysis. CSV format is sufficient. This is a manual, on-demand action.

    ### Scope
    - Page: `src/pages/reports/ReportsPage.tsx`
    - New utility: `src/utils/exportToCsv.ts`
    - No backend changes — export uses data already in the table (client-side)
    - No new API endpoints

    ### Acceptance Criteria
    - [ ] AC1: "Export CSV" button appears in the top-right of the Reports table header
    - [ ] AC2: Clicking the button downloads a `.csv` file named
            `reports-YYYY-MM-DD.csv` using today's date
    - [ ] AC3: CSV columns match the visible table columns in the same order
    - [ ] AC4: All currently filtered/sorted rows are included (not just the
            visible page if pagination is active)
    - [ ] AC5: Empty table exports a CSV with headers only (no data rows)
    - [ ] AC6: Button is accessible (keyboard navigable, ARIA label present)
    - [ ] AC7: Unit tests written for `exportToCsv.ts`

    ### Out of Scope
    - Excel (`.xlsx`) format — future ticket
    - Server-side export for large datasets — future ticket
    - Other tables or pages

    ### Technical Notes
    - Use native browser `Blob` + `URL.createObjectURL()` — no library needed
    - Follow existing button patterns in `src/components/ui/Button.tsx`
    ```

---

## Using Plan Mode to Validate Requirements

Before your agent writes a single line of code, run your requirement through **Plan Mode**. This is one of the highest-leverage habits you can build.

**Plan Mode is read-only** — it researches your codebase and produces a step-by-step implementation plan without modifying any files. This is your opportunity to catch problems in the requirement *before* they become problems in the code.

### Step-by-Step: Validating a Ticket with Plan Mode

**Step 1 — Open Code Studio and switch to Plan Mode**

Open the Chat panel, click the mode dropdown, and select **Plan**.

**Step 2 — Paste your ticket directly into the chat**

You don't need to rewrite it. Paste the full ticket as your prompt:

```
[FEAT-089] Add: CSV export for the Reports table

Context: Finance team needs to export the Reports table data...
[full ticket text]
```

**Step 3 — Read the plan output carefully**

Plan Mode will produce:

- A summary of what it understood
- A step-by-step breakdown of changes
- Questions it needs answered before proceeding
- Files it identified as relevant

**Step 4 — Check the plan against your intention**

Ask yourself:

| Check | Question |
|-------|----------|
| ✅ Scope | Does the plan only touch the files listed in your ticket? |
| ✅ Steps | Do the steps match what you expected? |
| ✅ Questions | Are the agent's clarifying questions things you forgot to specify? |
| ✅ Omissions | Did the plan miss anything from your acceptance criteria? |
| ✅ Over-build | Is the plan doing more than you asked? |

**Step 5 — Refine your ticket based on what you learn**

If Plan Mode asks questions, those questions are gaps in your requirement. Answer them in the ticket *before* handing it to the Agent for execution.

!!! tip "Pro Tip: Plan Mode as a Requirements Review"
    Use Plan Mode's output as the first step in your team's ticket review process.  
    If the plan doesn't match the ticket author's intent — the ticket needs work.  
    This catches misunderstandings in minutes rather than after hours of AI coding.

---

## Using Ask Mode to Clarify Against Your Codebase

Before writing a ticket, you often need to understand the current state of the code. **Ask Mode** is designed exactly for this.

Ask Mode is optimised for answering questions about your codebase without making changes. Use it to gather context that feeds directly into your ticket.

### Useful Ask Mode Prompts for Requirement Writing

```
Where is the login authentication logic currently implemented?
Which files would be affected if I change the user session handling?
```

```
How does the current dashboard data fetching work?
Show me the query flow from the API controller to the database.
```

```
What's the current pattern for adding new table actions in the Reports page?
Show me an existing example I should follow.
```

```
Are there any existing CSV or export utilities in this codebase?
```

### Adding Codebase Context

When using Ask Mode for requirement research, attach relevant context to get precise answers:

- Type `#` in the chat to attach specific files or folders
- Right-click any file in the explorer → **Add File to Chat**
- Use `@workspace` for broad project-structure questions

This gives Ask Mode the exact files it needs to answer accurately — avoiding generic answers that don't fit your codebase.

---

## Building a Reusable Ticket Template

Once your team agrees on the format, create a reusable template. In Code Studio, you can store this as a **Custom Prompt file** (`.prompt.md`) so any team member can invoke it instantly.

Create `.codestudio/prompts/new-ticket.prompt.md` in your repo:

```markdown
---
name: New AI-Ready Ticket
description: Template for writing tickets that AI agents can execute
---

Generate an AI-ready ticket for the following task:

[DESCRIBE YOUR TASK HERE]

Use this structure:

## [TICKET-ID] Title: Short, action-oriented description

### Context
Why is this needed? What user problem does it solve?

### Scope
- Files/modules affected:
- API changes:
- Database changes:
- UI changes:

### Acceptance Criteria
- [ ] AC1: 
- [ ] AC2:
- [ ] AC3:

### Out of Scope
- 

### Technical Notes
- 

### Definition of Done
- [ ] All acceptance criteria pass
- [ ] Unit tests written and passing
- [ ] No regressions in existing tests
- [ ] PR reviewed and approved
```

Team members can then invoke this via the **Custom Prompts** menu in Code Studio to generate a draft ticket for any feature.

---

## The 5-Point Acceptance Criteria Checklist

Before finalising any acceptance criterion, run it through this checklist:

| # | Criterion Property | Test |
|---|-------------------|------|
| 1 | **Specific** | Would two developers reading this independently arrive at the same implementation? |
| 2 | **Measurable** | Can you write an automated test that proves this criterion passes? |
| 3 | **Bounded** | Does it say what is *not* included, not just what is? |
| 4 | **Independent** | Can it be verified without depending on another AC passing first? |
| 5 | **Unambiguous** | Does it avoid words like "fast", "user-friendly", "clean", "good"? |

!!! danger "Words to Eliminate from Acceptance Criteria"
    These words make criteria untestable. Replace them with numbers or specific behaviours.

    | ❌ Vague | ✅ Specific |
    |---------|-----------|
    | "fast" | "loads in under 1.5s (P50)" |
    | "user-friendly" | "passes WCAG 2.1 AA accessibility audit" |
    | "properly formatted" | "matches the output of `formatCurrency(value, 'USD')`" |
    | "handles errors" | "displays error message X when condition Y occurs" |
    | "works correctly" | "returns HTTP 200 with body `{status: 'ok'}` when..." |
    | "clean code" | "passes ESLint with zero warnings" |

---

## Anatomy of a Well-Scoped Ticket: Summary

```mermaid
graph LR
    A["📋 Ticket"] --> B["Context\nWhy it's needed"]
    A --> C["Scope\nExactly what files/modules"]
    A --> D["Acceptance Criteria\nTestable, specific outcomes"]
    A --> E["Out of Scope\nExplicit boundaries"]
    A --> F["Tech Notes\nConstraints & patterns"]

    D --> G["Plan Mode validates"]
    G --> H{"Plan matches\nintent?"}
    H -->|Yes| I["✅ Hand to Agent Mode"]
    H -->|No| J["🔄 Refine ticket"]
    J --> G

    style I fill:#c8e6c9,stroke:#388e3c
    style J fill:#fff3e0,stroke:#f57c00
```

---

## Common Mistakes to Avoid

!!! failure "Mistake 1 — Combining multiple features in one ticket"
    **Problem:** AI agents work best with focused, single-responsibility tasks.  
    **Fix:** Split compound tickets. One ticket = one deliverable.

!!! failure "Mistake 2 — Writing acceptance criteria as user actions, not system behaviours"
    **Problem:** *"User can export CSV"* is a user story, not a testable criterion.  
    **Fix:** *"Clicking Export CSV downloads a file named `reports-YYYY-MM-DD.csv`"*

!!! failure "Mistake 3 — Omitting the out-of-scope section"
    **Problem:** Without boundaries, agents may expand scope into related areas.  
    **Fix:** Always list at least 2–3 explicit "this is NOT included" items.

!!! failure "Mistake 4 — Not specifying which files are in scope"
    **Problem:** Agents may find multiple ways to implement something — and pick the wrong module.  
    **Fix:** Name the files. If you don't know yet, use Ask Mode first.

!!! failure "Mistake 5 — Skipping Plan Mode validation"
    **Problem:** Discovering the plan doesn't match intent *after* Agent Mode has written code is expensive.  
    **Fix:** Always run Plan Mode on the ticket *before* switching to Agent Mode.

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 1"
    1. **AI agents have no implicit knowledge** — every piece of context they need must be written in the ticket.
    2. A good ticket answers five questions: What, Why, Where, How do I know it's done, What's excluded.
    3. **Acceptance criteria must be testable** — no vague words, only measurable outcomes.
    4. **Plan Mode is your validation gate** — run every ticket through it before execution. If the plan doesn't match intent, fix the ticket.
    5. **Ask Mode is your research tool** — use it to understand the current codebase before writing scope and technical notes.
    6. A reusable ticket template stored as a Custom Prompt eliminates inconsistency across the team.

---

## Practice Exercise

Take any ticket currently in your backlog. Rewrite it using the AI-Ready Ticket Anatomy above. Then:

1. Open Code Studio → switch to **Plan Mode**
2. Paste the rewritten ticket into the chat
3. Read the plan output — note any questions the agent raises
4. Update the ticket to answer those questions
5. Re-run Plan Mode — the second plan should have zero clarifying questions

If you reach step 5 with no questions from the agent, your ticket is AI-ready.

---

<div class="next-lesson">
  <a href="../lesson-00-overview/">← Lesson 0: Overview & Vision</a>
  <a href="../lesson-02-repo-structure/">Lesson 2: Repo Structure for AI →</a>
</div>
