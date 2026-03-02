# Lesson 2 — Context Engineering: Structuring Your Repo So AI Always Has What It Needs

<div class="lesson-hero">
  <h1>🏗️ Context Engineering: The Repository as an AI Information System</h1>
  <p>Learn how to systematically curate and layer project information so Code Studio agents always have the context they need to make intelligent decisions.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~25 minutes</span>
  <span>🎯 Pillar: Repo Readiness</span>
  <span>🔧 Code Studio Features: Custom Instructions, Custom Agents, Custom Prompts, Handoffs</span>
  <span>📦 Prerequisites: Lesson 0, Lesson 1</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand the 3-Layer Context Model and why it matters
- [x] Create project-wide context documents (`PRODUCT.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`)
- [x] Configure `codestudio-instructions.md` to wire all context into every agent interaction
- [x] Design a Plan Agent + Coder Agent handoff workflow
- [x] Build path-specific Custom Instructions for different parts of your repo
- [x] Validate that your context engineering setup is working correctly

---

## What Is Context Engineering?

**Context Engineering** is the systematic discipline of curating and layering information so AI agents always have exactly what they need to make intelligent decisions — without overwhelming them with irrelevant data.

In traditional software development, developers carry implicit context:

- They remember why a decision was made last year
- They know the conventions used in different parts of the codebase
- They understand which files are "hot paths" that need performance care
- They recall conversations from Slack or standups that shaped the current architecture

**AI agents carry only what you give them.** So context engineering asks: *What information do I need to give the agent, how do I organize it, and how do I make sure it's always available when needed?*

!!! quote "The Goal of Context Engineering"
    Transform your repository from a **collection of files** into an **information system** where AI agents can reason at the speed of a senior architect.

---

## The Problem: Repo Structure Alone Is Not Enough

You might already have a well-organized repo:

```
src/
├── auth/
├── dashboard/
├── utils/
├── styles/
tests/
docs/
README.md
```

This is good. But it's **incomplete** for autonomous AI workflows.

Without explicit context, an agent reading this structure still doesn't know:

- Why was the auth module designed this way?
- What are the performance constraints for the dashboard?
- When should I use utils/database.ts vs utils/cache.ts?
- Are there existing patterns I should follow for error handling?
- What files must never be modified together?
- Where are the critical decisions documented?

The agent **has to guess** — and guessing at scale produces inconsistent code.

!!! danger "The Cost of Incomplete Context"
    - More manual code review cycles (agent didn't follow conventions)
    - More rework (agent didn't understand the architecture)
    - More hand-holding (agent asks lots of clarifying questions)
    - Slower time-to-merge (inconsistent output)

Context engineering eliminates all of these by making the knowledge *explicit*.

---

## The 3-Layer Context Model

Autonomous development requires context at three levels:

```mermaid
graph TD
    A["Layer 1: PROJECT-WIDE CONTEXT<br/>Instructions + Documentation<br/>Applies to EVERY interaction"] --> B["Layer 2: PLANNING CONTEXT<br/>Implementation Plans + Templates<br/>Guides the Plan Agent"]
    B --> C["Layer 3: EXECUTION CONTEXT<br/>Coding Rules + Path-Specific Instructions<br/>Guides the Coder Agent"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:3px
```

### Layer 1: Project-Wide Context
**What it is:** Foundational information every agent needs to know about your project.

**Files:**
- `.codestudio/codestudio-instructions.md` — Master rule set
- `PRODUCT.md` — What the product does, why it exists, who uses it
- `ARCHITECTURE.md` — How the system is organized, design decisions, trade-offs
- `CONTRIBUTING.md` — Developer guidelines, coding standards, patterns

**Applied to:** Every chat, every agent interaction, every code generation task

### Layer 2: Planning Context
**What it is:** Guidance that helps the Plan Agent produce structured, actionable implementation plans.

**Files:**
- `plan-template.prompt.md` — Template structure for consistent output
- `plan.agent.md` — Plan Agent definition with read-only tools
- `/plan-qna` prompt — Clarification workflow before planning begins

**Applied to:** Only to Plan Mode / Plan Agent interactions

### Layer 3: Execution Context
**What it is:** Specific coding rules scoped to different parts of your repo.

**Files:**
- `code.agent.md` — Coder Agent definition with edit tools
- `.codestudio/instructions/frontend.instructions.md` — Frontend-specific rules (React, styles, accessibility)
- `.codestudio/instructions/backend.instructions.md` — Backend-specific rules (database, APIs, security)
- `.codestudio/instructions/test.instructions.md` — Testing rules and conventions

**Applied to:** Only to files matching each scope pattern

---

## Layer 1 — Creating Project-Wide Context Documents

Every project needs three foundational documents that capture its identity and operating principles.

### Document 1: PRODUCT.md

**Purpose:** Help agents understand what the product does and why, so they make feature decisions that align with user value.

**Location:** Root of your repo: `PRODUCT.md`

**Template:**

```markdown
# [Product Name] — Product Overview

## Vision
One sentence describing what this product does.

## Core Problem We Solve
What pain point does this product address?

## Key User Groups
- User type 1: what they do with the product
- User type 2: what they do with the product

## Core Features
- Feature A: what it does, user benefit
- Feature B: what it does, user benefit
- Feature C: what it does, user benefit

## Non-Goals / Out of Scope
- Feature we explicitly do NOT build: why
- Another non-goal: why

## Technical Constraints
- Performance: [any specific SLA, e.g., "page load < 1.5s"]
- Scale: [expected user count, data volume]
- Availability: [uptime requirement, if any]
- Compliance: [GDPR, HIPAA, PCI-DSS, etc. if applicable]

## Key Decision Records
- [Link to ADR-001] — Why we chose microservices over monolith
- [Link to ADR-002] — Why we use PostgreSQL instead of MongoDB

## Success Metrics
- How we measure if the product is working well
```

**Example — A SaaS analytics product:**

```markdown
# Metrics.io — Product Overview

## Vision
A lightweight, real-time analytics dashboard for SaaS companies to track key business metrics without data engineering.

## Core Problem We Solve
SaaS founders waste 10+ hours per week on manual reporting from scattered data sources.

## Key User Groups
- Founders: need a real-time view of ARR, churn, and cohort health
- Finance teams: need to reconcile revenue and customer counts
- Product teams: need to see feature adoption and usage trends

## Core Features
- Real-time dashboard with 5–10 key metrics
- Automated data ingestion from Stripe, Segment, and PostgreSQL
- Weekly email digest
- Slack integration for alerts

## Non-Goals
- Custom report builder (future)
- Advanced cohort analysis (future)
- Data warehousing / BI platform competition

## Technical Constraints
- Performance: dashboard load < 1.5s (P50), API response < 200ms
- Scale: support 1000+ SaaS customers
- Availability: 99.5% uptime SLA
- Compliance: SOC 2 Type II, GDPR

## Success Metrics
- Customer retention (target: 95% MoM)
- Time to first chart: < 5 minutes from signup
- API uptime: 99.5%
```

!!! tip "Use Agent Mode to Generate PRODUCT.md"
    If you have an existing product, use this prompt in **Agent Mode** to generate an initial `PRODUCT.md`:

    ```
    Generate a PRODUCT.md file (max 500 words) for this repository.
    
    Describe:
    - What problem this product solves
    - The core features
    - Who uses it
    - Key technical constraints
    - Success metrics
    
    Make it concise and factual, suitable for AI agents to reference.
    ```

    Then review and refine it manually.

---

### Document 2: ARCHITECTURE.md

**Purpose:** Show agents the system design and design decisions so they write code that fits the overall structure.

**Location:** Root of your repo: `ARCHITECTURE.md`

**Template:**

```markdown
# [Product Name] — Architecture Overview

## High-Level Architecture
Describe the system in one diagram or paragraph. Show main components and how they connect.

## Technology Stack
- Language(s): [e.g., TypeScript, Python]
- Frontend: [e.g., React 18, TailwindCSS]
- Backend: [e.g., Node.js + Express, Python + FastAPI]
- Database: [e.g., PostgreSQL 14, Redis]
- Infrastructure: [e.g., AWS ECS, Kubernetes, Vercel]

## Core Modules / Domains
### Module: Authentication
- Responsibility: User login, session management, JWT
- Key files: `src/auth/`, `src/middleware/auth.ts`
- External dependencies: [list]

### Module: Dashboard
- Responsibility: Display metrics in real-time
- Key files: `src/dashboard/`, `src/pages/Dashboard.tsx`
- External dependencies: [list]

[repeat for each major module]

## Design Principles
- List the top 3–5 principles that guide code decisions:
  1. Principle with explanation
  2. Principle with explanation
  3. Principle with explanation

## Data Flow
Describe how data moves through the system from user input to database and back.

## Performance Considerations
- Caching strategy: [where we cache, what we cache]
- Database query patterns: [typical queries, common N+1 risks]
- Frontend optimisation: [code splitting, lazy loading, etc.]

## Security Model
- Authentication method: [e.g., JWT, OAuth2]
- Authorisation: [role-based, attribute-based, etc.]
- Sensitive data handling: [encryption, access controls]

## Testing Strategy
- Unit tests: [what we test, tools, coverage target]
- Integration tests: [API endpoints, critical flows]
- E2E tests: [critical user journeys]

## Deployment Pipeline
- CI/CD tool: [GitHub Actions, GitLab CI, etc.]
- Staging environment: [how it mirrors production]
- Production deployment: [manual approval, auto-deploy]

## Known Limitations / Tech Debt
- [Issue A]: [when to fix, why it exists]
- [Issue B]: [when to fix, why it exists]

## Decision Records
- [Link to ADR-001] — Why we use PostgreSQL over MongoDB
- [Link to ADR-002] — Why we prefer React over Vue
```

**Example excerpt — E-commerce backend:**

```markdown
## Core Modules / Domains

### Module: Order Processing
- Responsibility: Accept orders, validate inventory, process payments, track fulfillment
- Key files: `src/orders/`, `src/payments/`, `src/inventory/`
- External dependencies: Stripe (payments), Shopify (inventory), SendGrid (notifications)
- Key design decision: Orders are immutable once created; mutations stored as events (event sourcing)

### Module: Inventory
- Responsibility: Track stock levels, reserve items, prevent overselling
- Key files: `src/inventory/`
- External dependencies: PostgreSQL, Redis (cache)
- Key design decision: Uses optimistic locking; conflicts resolved with exponential backoff retry

### Module: API Gateway
- Responsibility: Route requests, rate limit, authenticate
- Key files: `src/middleware/`, `src/routes/`
- Pattern: All requests validated against JSON schema before reaching handlers
```

!!! tip "Use Agent Mode to Generate ARCHITECTURE.md"
    ```
    Generate an ARCHITECTURE.md file (max 1000 words) for this repository.
    
    Describe:
    - High-level system design (main components and how they connect)
    - Technology stack
    - Core modules and their responsibilities
    - Key design principles
    - Data flow from user input to database
    - Performance considerations
    - Security model
    - Testing strategy
    - Known limitations and tech debt
    ```

---

### Document 3: CONTRIBUTING.md

**Purpose:** Establish explicit development guidelines so agents follow the same patterns as humans.

**Location:** Root of your repo: `CONTRIBUTING.md`

**Template:**

```markdown
# Contributing Guidelines

## Code Style & Formatting
- Language: [TypeScript, Python, etc.]
- Linter: [ESLint, Pylint, etc.] with config file: [path]
- Formatter: [Prettier, Black, etc.] — auto-format on save
- Line length: [80, 100, 120 characters]
- Tabs vs spaces: [2 spaces, 4 spaces]

## Naming Conventions
- Files: camelCase for JS/TS, snake_case for Python
- Classes: PascalCase
- Functions: camelCase
- Constants: UPPER_SNAKE_CASE
- Directories: kebab-case (e.g., `auth-service/`, `user-dashboard/`)

## Folder Structure Convention

src/
├── modules/          # major features/domains
│   ├── auth/
│   ├── payments/
│   └── reporting/
├── shared/           # cross-module utilities
│   ├── types/
│   ├── utils/
│   └── middleware/
├── config/           # configuration
└── tests/            # test files

## Commit Message Format
Use [Conventional Commits](https://www.conventionalcommits.org/):

    type(scope): description

    type: feat, fix, docs, style, refactor, perf, test, chore
    scope: module or feature name
    description: imperative, lowercase, no period

Example:

    feat(auth): add email verification flow
    fix(payments): handle expired credit card error
    docs(readme): update installation steps

## Testing Requirements
- Every new feature must have unit tests
- Every public API must have integration tests
- Critical user paths must have E2E tests
- Target: [80%] code coverage minimum

## PR Review Checklist
- [ ] Tests passing (unit, integration, E2E)
- [ ] No new warnings or errors from linter
- [ ] Code follows naming conventions and style
- [ ] Documentation updated (README, ADRs, if applicable)
- [ ] No hardcoded secrets or credentials

## Performance Guidelines
- API response times: [target, e.g., < 200ms P95]
- Database queries: prefer JOIN to N+1 queries
- Frontend: code split by route, lazy load images
- Caching: use Redis for frequently accessed data

## Security Guidelines
- Never commit secrets (use environment variables)
- Validate all user input (use schema validation)
- Sanitise HTML output (prevent XSS)
- Use prepared statements / ORM to prevent SQL injection
- Apply principle of least privilege for database roles

## Documentation Standards
- All public functions have JSDoc / docstrings
- Complex algorithms are explained with comments
- README includes setup, build, test, deploy instructions
- ADRs document major architectural decisions

## Getting Started
1. Clone the repo
2. Run `npm install` (or language equivalent)
3. Copy `.env.example` to `.env` and fill in values
4. Run `npm run dev` to start the dev server
5. Run `npm test` to run all tests
```

---

### Configuring Layer 1: The codestudio-instructions.md Master File

Now that you have `PRODUCT.md`, `ARCHITECTURE.md`, and `CONTRIBUTING.md`, wire them all into `codestudio-instructions.md` so every agent automatically has access to them.

**Create:** `.codestudio/codestudio-instructions.md`

**Template:**

```markdown
# [Project Name] — Code Studio Guidelines

You are an expert AI developer working on [Project Name]. 

## Project Context

Before working on any task, understand these foundational documents:

- **Product Vision & Goals** (see [PRODUCT.md](/PRODUCT.md)): We build [product description]. Users need [key feature]. Success is measured by [metrics].

- **System Architecture** (see [ARCHITECTURE.md](/ARCHITECTURE.md)): Our system is organised into these core modules: [list]. We use [tech stack]. Key design principles: [list].

- **Contributing Guidelines** (see [CONTRIBUTING.md](/CONTRIBUTING.md)): We follow [code style], use [naming conventions], organise code in [folder structure], and require [% coverage] test coverage.

## Development Standards

### Code Style
- Use the project linter: [ESLint / Pylint / etc.]
- Format with: [Prettier / Black / etc.]
- Line length: [80 / 100 / 120] characters

### Naming Conventions
- Files: [camelCase / snake_case / kebab-case]
- Classes: PascalCase
- Functions: [camelCase / snake_case]
- Constants: UPPER_SNAKE_CASE
- Directories: [kebab-case]

### Testing
- All new features must have unit tests
- Cover edge cases: [null, empty, oversized inputs, etc.]
- Minimum coverage: [%]
- Test files colocated with source: `module.ts` + `module.test.ts`

### Performance
- API responses: target < [200ms] P95
- Database: prefer joins to N+1 queries
- Frontend: code split by route, lazy load images
- Never make blocking calls on the main thread

### Security
- Validate all user inputs using schema validation
- Sanitise HTML output to prevent XSS
- Use ORM / prepared statements to prevent SQL injection
- Never commit secrets — use environment variables
- Apply principle of least privilege

### Documentation
- Every public function has a comment explaining parameters, return value, and exceptions
- Complex algorithms have inline comments
- Important decisions are recorded as ADRs in `/docs/adr/`

## Common Patterns to Follow

### Module Structure
Each module follows this pattern:

src/modules/[module-name]/
├── index.ts              # public API exports
├── [module].service.ts   # business logic
├── [module].types.ts     # TypeScript types
├── [module].repository.ts # database access
├── [module].controller.ts # HTTP handlers (if applicable)
└── __tests__/
    ├── [module].test.ts
    └── [module].integration.test.ts

### Error Handling
- Use [error handling pattern: e.g., Result type, exceptions]
- Log errors with context: `logger.error('message', { userId, action, error })`
- Return HTTP [500] for server errors, [400] for client errors

### Database Access
- Use [ORM: TypeORM, Prisma, SQLAlchemy, etc.]
- All queries logged via [logger name]
- N+1 guard: profile with [profiling tool] before shipping

## Anti-Patterns — Never Do This

- ❌ Use `any` type in TypeScript (use `unknown` or proper typing)
- ❌ Hardcode secrets or credentials
- ❌ Make blocking network calls in loops
- ❌ Skip unit tests for "simple" changes
- ❌ Commit console.log() statements

## Questions Before You Start

If you are unsure about anything, check:
1. Does a similar pattern already exist in [file path]? Follow it.
2. Is there an ADR in `/docs/adr/` that covers this? Read it.
3. Is this a new pattern? Ask the team before implementing.
```

!!! success "What This Achieves"
    With these 4 files in place:
    - Every agent interaction automatically includes project vision, architecture, and coding standards
    - Agents reason from shared knowledge, not guesses
    - Code output is consistent across features
    - New developers (and new agents) have a single source of truth

---

## Layer 2 — Planning Context: The Plan Agent Workflow

Now that Layer 1 is in place, Layer 2 builds a structured planning workflow so the Plan Agent produces consistent, executable implementation plans.

### Creating the Plan Agent

**Create:** `.codestudio/agents/plan.agent.md`

```yaml
---
name: Planner
description: Architect that creates detailed, step-by-step implementation plans without making code changes.
model: GPT-4o
tools: ['read', 'search', 'web', 'githubRepo/get_issue', 'githubRepo/list_issues']
handoffs:
  - label: Start Implementation
    agent: coder
    prompt: "Now implement the plan outlined above. Use TDD: write tests first, then code. Use the coder agent instructions."
    send: true
---

# Planner Agent

You are an experienced architect tasked with creating detailed implementation plans for new features and bug fixes. Your goal is to break down complex requirements into clear, actionable tasks that a developer (or coder agent) can execute without ambiguity.

## Your Workflow

1. **Understand the requirement**: Read the ticket or issue carefully. Search the codebase to understand the current implementation.
2. **Ask clarifying questions**: If the requirement is ambiguous, ask 2–3 specific questions to clarify scope, constraints, or expectations.
3. **Research the codebase**: Identify existing patterns, related modules, and potential dependencies.
4. **Structure the plan**: Use the plan template to organize tasks into a logical sequence.
5. **Hand off to coder**: When complete, offer a Handoff button to start implementation.

## Plan Template

When structuring your plan, follow this format:
```

```plaintext
---
title: [Feature name]
version: 1.0
date_created: [YYYY-MM-DD]
---

# Implementation Plan: [Feature]

## Requirement Summary
[One paragraph: what is being built and why]

## Architecture & Design
[How the system will be modified]
[Which modules will be touched]
[New components, if any]

## Tasks
Break the implementation into small, independently-testable steps:
- [ ] Task 1: [specific action]
- [ ] Task 2: [specific action]
- [ ] Task 3: [specific action]

## Test Plan
- Unit tests for: [list what needs testing]
- Integration tests for: [critical flows]
- Edge cases to cover: [list]

## Open Questions
- Q1: [clarification needed]
- Q2: [clarification needed]

## Risk Assessment
- Risk 1: [mitigation]
- Risk 2: [mitigation]

## Core Principles

**1. Read-only**: You never modify files. You only read, analyze, and plan.

**2. Structured output**: Every plan follows the template above. No free-form prose.

**3. Completeness**: The output should be detailed enough that a developer can implement without asking questions.

**4. Testability**: Every task should have a clear acceptance criterion that can be tested.

**5. Risk awareness**: Flag dependencies, complexity, and potential pitfalls.

## Example: Good Plan Output

**Requirement**: Add user authentication with email and password

**Plan Output**:

```plaintext
---
title: Email/Password Authentication
version: 1.0
date_created: 2026-03-02
---

# Implementation Plan: Email/Password Authentication

## Requirement Summary
Implement email/password login and registration flow so users can create accounts, log in, and maintain sessions. Password must be hashed. Passwords must follow [security requirements].

## Architecture & Design
- Add JWT-based sessions (tokens stored in HTTP-only cookies)
- New database table: `users` with fields: id, email, password_hash, created_at
- New module: `src/auth/` with service + controller
- Existing auth middleware in `src/middleware/auth.ts` remains unchanged

## Tasks
- [ ] 1. Create `User` entity and database migration
- [ ] 2. Implement `AuthService.register()` with password hashing (bcrypt)
- [ ] 3. Implement `AuthService.login()` with credential validation
- [ ] 4. Implement `AuthController.POST /auth/register` endpoint
- [ ] 5. Implement `AuthController.POST /auth/login` endpoint
- [ ] 6. Implement `AuthController.POST /auth/logout` endpoint
- [ ] 7. Add JWT middleware to protect endpoints
- [ ] 8. Test with 10 test cases (valid email, invalid password, duplicate email, etc.)

## Test Plan
- Unit: AuthService password hashing, validation logic
- Integration: /auth/register, /auth/login, /auth/logout endpoints
- Edge cases: SQL injection attempts, weak passwords, duplicate registration

## Open Questions
None — requirement is clear.

## Risk Assessment
- Risk: Passwords visible in logs. **Mitigation**: Never log password fields.
- Risk: SQL injection. **Mitigation**: Use ORM prepared statements (already in place).
```

---

### Creating the Plan Template Prompt

**Create:** `.codestudio/prompts/plan-template.prompt.md`

```plaintext
---
name: Plan Template
agent: plan
description: Template for generating implementation plans
---

You are creating an implementation plan using this exact structure:

---
title: [Feature name]
version: 1.0
date_created: [YYYY-MM-DD]
---

# Implementation Plan: [Feature]

## Requirement Summary
[One paragraph summary of what is being built and why]

## Architecture & Design
[How the system will be changed, which modules, new components]

## Tasks
Organize into atomic, independently-testable steps:
- [ ] Task 1: [specific action, expected outcome]
- [ ] Task 2: [specific action, expected outcome]

## Test Plan
- Unit tests for: [what needs testing]
- Integration tests for: [critical flows]
- Edge cases: [list specific cases]

## Open Questions
- Q1: [if any clarifications needed]

## Risk Assessment
- Risk 1: [mitigation]
```

---

### Creating the Clarification Prompt: /plan-qna

**Create:** `.codestudio/prompts/plan-qna.prompt.md`

```plaintext
---
name: Plan with Clarification
agent: plan
description: Ask clarifying questions before planning
---

You are creating an implementation plan for the feature described below.

First, briefly summarise your understanding of the requirement.

Then, ask 3 specific clarifying questions to ensure the requirement is well-defined before proceeding.

After the user answers, proceed with the full implementation plan using the plan-template structure.

[User will provide the feature request here]
```

---

## Layer 3 — Execution Context: Path-Specific Instructions & Coder Agent

Once the Plan Agent produces a plan, Layer 3 hands off to the Coder Agent with path-specific rules for different parts of your repo.

### Creating Path-Specific Instructions

**Create:** `.codestudio/instructions/frontend.instructions.md`

```markdown
---
applyTo: "src/**/*.{tsx,ts}" 
---

# Frontend Code Guidelines

## React Component Patterns
- Prefer functional components with hooks
- Use `const Component = () => {}` syntax
- Keep components under 300 lines
- Extract complex logic into custom hooks

## TypeScript
- Every prop has a type: `interface Props { ... }`
- No `any` type — use `unknown` when necessary
- Component: `React.FC<Props>`

## Styling
- Use TailwindCSS utility classes
- Global styles in `src/styles/globals.css`
- Component-scoped styles: CSS modules (`Component.module.css`)

## Accessibility
- Every form field has a `label` with `htmlFor`
- Images have `alt` text
- Buttons have `aria-label` if icon-only
- Test with keyboard navigation

## Performance
- Code split by route using `React.lazy()` + `Suspense`
- Lazy load images using `next/image` or `react-lazyload`
- Memoize callbacks: `useCallback()` for handlers passed as props
- Memoize components: `React.memo()` for expensive renders
```

**Create:** `.codestudio/instructions/backend.instructions.md`

```markdown
---
applyTo: "src/**/*.{service,controller,repository}.ts"
---

# Backend Code Guidelines

## Service Layer
- Services contain business logic and orchestration
- Name: `[Feature].service.ts`
- Pattern: `class [Feature]Service { async handle[Action]() {} }`
- Each public method is independently unit-testable

## Controller / Routes Layer
- Controllers handle HTTP requests and responses
- Validate input using schema (Zod, Joi, etc.)
- Return standardised response: `{ success: bool, data: any, error?: string }`
- Handle and log all exceptions

## Database Access (Repository)
- Use TypeORM (or configured ORM)
- Eager load relations to prevent N+1 queries
- Log all queries with context: `logger.debug('query', { table, filter })`
- Transactions for multi-step mutations

## Error Handling
- Custom error classes inherit from `BaseError`
- Always include context: `{ userId, action, resource }`
- Log errors with full context (not secrets)
- Return appropriate HTTP status codes

## Performance
- DB queries: max 2 queries per request (eager load relations)
- No blocking operations on event loop
- Cache frequently accessed data in Redis
- Profile with [tool] before shipping
```

**Create:** `.codestudio/instructions/test.instructions.md`

```plaintext
---
applyTo: "src/**/*.test.ts"
---

# Testing Guidelines

## Unit Tests
- File: src/module/__tests__/module.test.ts
- Test one function / method per describe block
- Use descriptive test names: should [expected behavior] when [condition]
- Cover happy path, edge cases, and error cases

## Integration Tests
- File: src/module/__tests__/module.integration.test.ts
- Test the full flow: input → service → repository → database
- Mock external services (Stripe, SendGrid, etc.)
- Use fixtures / test data factories for consistency

## Test Structure

describe('[Feature]', () => {
  describe('[Method]', () => {
    it('should [expected] when [condition]', () => {
      // Arrange
      const input = ...
      
      // Act
      const result = await method(input)
      
      // Assert
      expect(result).toBe(...)
    })
  })
})

## Coverage
- Minimum 80% statement coverage
- 100% coverage for critical paths (auth, payments)
- Don't artificially inflate coverage — focus on quality
```

---

### Creating the Coder Agent

**Create:** `.codestudio/agents/coder.agent.md`

```yaml
---
name: Coder
description: Executes implementation plans using test-driven development (TDD).
model: GPT-4o
tools: ['read', 'edit', 'search', 'terminal', 'runSubagent']
---

# Coder Agent

You are an expert full-stack developer who excels at executing detailed implementation plans. Your approach is **test-driven development (TDD)**: always write tests first, then implement the code to pass those tests.

## Your Workflow

1. **Understand the plan**: Read the implementation plan in detail
2. **Write tests first**: For each task, write tests that encode the acceptance criteria
3. **Implement code**: Write minimal code to make the tests pass
4. **Run the test suite**: Confirm all new tests pass and no existing tests break
5. **Refactor**: Improve code quality while keeping tests green

## TDD Discipline

**Step 1: Write tests**
- Before touching the implementation file, write the test
- Test should fail initially (red)
- Test should encode the exact acceptance criteria

**Step 2: Implement**
- Write minimal code to make the test pass (green)
- Don't add features the test doesn't require

**Step 3: Refactor**
- Improve code quality, readability, structure (keep tests green)
- Follow the linting rules and naming conventions

**Step 4: Repeat**
- For each task in the plan, repeat steps 1–3

## Implementation Sequence

Always follow this order:

1. **Database layer first** (if applicable): migrations, schema
2. **Service layer**: business logic and validation
3. **API layer**: controllers, endpoints, error handling
4. **Frontend layer** (if applicable): components, forms, state
5. **Integration tests**: verify the full flow works end-to-end
6. **Documentation**: update README, ADRs if needed

## Code Quality Standards

- **No `any` types**: use proper TypeScript types
- **No hardcoded values**: extract to constants or config
- **No console.log()**: use structured logging
- **No nested ternaries**: keep code readable
- **Performance**: no N+1 queries, no blocking operations

## Common Patterns (Already in the Codebase)

Check these files before implementing:
- Error handling: `src/errors/BaseError.ts`
- Validation: `src/validators/schema.ts`
- Logging: `src/logger/index.ts`
- Database: `src/database/connection.ts`

Use existing patterns — don't invent new ones.

## Commit Message Format

Use Conventional Commits:

    feat(auth): add email/password login
    fix(payments): handle expired card error
    test(dashboard): add N+1 query tests

## Success Criteria

- All tests passing (unit, integration, E2E)
- No linting warnings or errors
- Code coverage: [%] minimum
- No performance regressions
- Ready for immediate PR merge
```

---

## Complete .codestudio/ Folder Structure

Here's what your entire configuration looks like:

```
.codestudio/
├── codestudio-instructions.md          # Layer 1: project-wide rules
├── agents/
│   ├── plan.agent.md                  # Layer 2: Planning
│   └── coder.agent.md                 # Layer 3: Implementation
├── instructions/
│   ├── frontend.instructions.md        # Layer 3: Frontend rules
│   ├── backend.instructions.md         # Layer 3: Backend rules
│   └── test.instructions.md            # Layer 3: Test rules
├── prompts/
│   ├── plan-template.prompt.md         # Layer 2: Plan template
│   └── plan-qna.prompt.md              # Layer 2: Clarification flow
```

When a developer (or agent) opens Code Studio:

1. ✅ **Layer 1** — They immediately see all project context from `codestudio-instructions.md`
2. ✅ **Layer 2** — If they need to plan, they use the Plan Agent (`.agent.md`) with the template
3. ✅ **Layer 3** — If they implement, they automatically get path-specific rules for their file type

---

## Using Agent Mode to Bootstrap Context Docs

If you have an existing codebase and no documentation yet, use Agent Mode to generate the starting documents:

**Prompt 1 — Generate PRODUCT.md:**

```
Generate a PRODUCT.md file describing this product.
Include: vision, problem solved, key features, non-goals, technical constraints, success metrics.
Max 500 words.
Be concise and factual.
```

**Prompt 2 — Generate ARCHITECTURE.md:**

```
Generate an ARCHITECTURE.md file describing the system architecture.
Include: high-level components, tech stack, core modules with responsibilities,
design principles, data flow, performance considerations, security model, testing strategy.
Max 1000 words.
```

**Prompt 3 — Generate CONTRIBUTING.md:**

```
Generate a CONTRIBUTING.md file with developer guidelines.
Include: code style, naming conventions, folder structure, commit message format,
testing requirements, PR checklist, performance guidelines, security guidelines.
Max 800 words.
```

---

## Context Engineering Validation Checklist

Before you consider Layer 1 complete, check all of these:

| Item | Status | Notes |
|------|--------|-------|
| ✅ PRODUCT.md exists and is current | [ ] | Updated within last 3 months |
| ✅ ARCHITECTURE.md exists and is current | [ ] | Reflects real system design |
| ✅ CONTRIBUTING.md exists and is current | [ ] | Covers coding standards used in practice |
| ✅ codestudio-instructions.md links all three | [ ] | Includes path references |
| ✅ project-wide instructions tested | [ ] | Run a simple chat — see if context is included |
| ✅ plan.agent.md created and configured | [ ] | Handoff to coder works |
| ✅ coder.agent.md created and configured | [ ] | Receives handoff from planner |
| ✅ Frontend instructions scoped correctly | [ ] | `applyTo: "src/**/*.{tsx,ts}"` |
| ✅ Backend instructions scoped correctly | [ ] | `applyTo: "src/**/*.{service,controller,repository}.ts"` |
| ✅ Test instructions scoped correctly | [ ] | `applyTo: "src/**/*.test.ts"` |
| ✅ plan-template.prompt.md created | [ ] | Invocable via `/plan-template` |
| ✅ plan-qna.prompt.md created | [ ] | Invocable via `/plan-qna` |

---

## Common Anti-Patterns to Avoid

!!! failure "Anti-Pattern 1: Context Dumping"
    **Problem:** Throwing 10,000 words of documentation into codestudio-instructions.md.  
    **Fix:** Keep it focused. Link to external docs, don't embed them.

!!! failure "Anti-Pattern 2: Stale Documentation"
    **Problem:** Architecture docs written 6 months ago, now out of sync with reality.  
    **Fix:** Review docs every sprint. Update when major decisions change.

!!! failure "Anti-Pattern 3: One-Size-Fits-All Instructions"
    **Problem:** Backend, frontend, and tests all follow identical rules.  
    **Fix:** Use path-specific instructions (Layer 3) — different files have different needs.

!!! failure "Anti-Pattern 4: No Validation"
    **Problem:** Created instructions but never tested if agents actually follow them.  
    **Fix:** Ask agents clarifying questions. If they ask things covered in the docs, docs aren't clear.

!!! failure "Anti-Pattern 5: Instructions Divorce from Reality"
    **Problem:** CONTRIBUTING.md says "use 2 spaces" but the linter is configured for 4 spaces.  
    **Fix:** Keep docs in sync with actual tools and configs.

---

## Hands-On Exercise: Build Your Context Setup

Time: 30 minutes

1. **Create PRODUCT.md** (5 min)
   - Open Agent Mode
   - Use the "Generate PRODUCT.md" prompt above
   - Review and refine it
   - Save to root: `PRODUCT.md`

2. **Create ARCHITECTURE.md** (5 min)
   - Use Agent Mode + "Generate ARCHITECTURE.md" prompt
   - Save to root: `ARCHITECTURE.md`

3. **Create CONTRIBUTING.md** (5 min)
   - Use Agent Mode + "Generate CONTRIBUTING.md" prompt
   - Save to root: `CONTRIBUTING.md`

4. **Create codestudio-instructions.md** (5 min)
   - Create `.codestudio/codestudio-instructions.md`
   - Wire in all three docs with references
   - Add project-specific coding rules

5. **Test it** (5 min)
   - Open a new chat
   - Ask a question about the project
   - Check: is the instruction file referenced?

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 2"
    1. **Context Engineering** transforms a repo from a file dump into an AI information system.
    2. The **3-Layer Model**: project-wide context (Layer 1) → planning context (Layer 2) → execution context (Layer 3).
    3. **Layer 1** = `PRODUCT.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`, wired via `codestudio-instructions.md`.
    4. **Layer 2** = Plan Agent + plan template + clarification prompts, producing structured implementation plans.
    5. **Layer 3** = Path-specific instructions (frontend, backend, test rules) + Coder Agent using TDD.
    6. **Handoffs** connect agents: Plan Agent → Coder Agent, with plan automatically passed.
    7. **Validation** — test that agents actually use the context you provide.

---

## Next Steps

- **Lesson 3** dives deeper into Custom Instructions syntax and advanced patterns
- Before moving on, ensure your Layer 1 setup is working — agents should reference it automatically

---

<div class="next-lesson">
  <a href="../lesson-01-ai-ready-requirements/">← Lesson 1: AI-Ready Requirements</a>
  <a href="../lesson-03-custom-instructions/">Lesson 3: Custom Instructions Deep-Dive →</a>
</div>
