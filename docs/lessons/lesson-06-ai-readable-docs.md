# Lesson 6 — Making Your Codebase AI-Readable

<div class="lesson-hero">
  <h1>📚 Living Documentation: Agents Generate & Maintain AI-Readable Docs</h1>
  <p>Transform your codebase into beginner-friendly documentation that agents (and humans) can understand. Use MkDocs, the Codebase Documenter Agent, and living doc practices to keep documentation in sync with code.</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~45 minutes</span>
  <span>🎯 Pillar: Documentation Completeness</span>
  <span>🔧 Code Studio Features: Custom Agents, File Generation, Documentation Automation</span>
  <span>📦 Prerequisites: Lessons 0-5</span>
</div>

---

## What You Will Learn

By the end of this lesson you will be able to:

- [x] Understand why **living documentation** is critical for agent-driven development
- [x] Set up **MkDocs** for professional documentation
- [x] Use the **Codebase Documenter Agent** to auto-generate docs
- [x] Create architecture diagrams, tutorials, and API references
- [x] Implement documentation that agents actually use
- [x] Keep docs in sync with code changes
- [x] Deploy and maintain documentation automatically
- [x] Build a documentation workflow within your agent ecosystem

---

## The Problem: Documentation Dies Fast

Imagine this scenario (all too common):

**Monday:** New developer joins. They read the README. It says "Run `npm start`". They do. It works.

**Tuesday:** They try to understand the architecture. README says "We use microservices." That's it. No detail. They read the code for 6 hours and patch together an understanding.

**Wednesday:** They implement a feature using an outdated pattern from 6 months ago (not in the README).

**Thursday:** Code review: "That pattern is wrong now. We changed it in v2.3." The developer didn't know because **docs weren't updated**.

**Friday:** Feature rejected, rework needed.

### Why This Happens

```
Documentation written once → Code evolves → Docs stay frozen → Code and docs diverge
```

### The Cost

- New developers (and agents!) make wrong decisions based on stale docs
- More code review cycles
- More rework
- Slow onboarding
- Agents implement using old patterns

---

## The Solution: Living Documentation

**Living Documentation** means:

1. **Docs live in the repository** (not a separate wiki)
2. **Docs are updated with every code change** (not optional)
3. **Docs are generated automatically** (not manual)
4. **Docs are version-controlled** (you can see history)
5. **Docs are deployed automatically** (to docs.mycompany.com)

### The New Workflow

```
Code change → Coder updates docs → Test validates docs → PR includes docs → Merge
                                                           ↓
                                            docs automatically deploy
```

**Result:** Docs and code always in sync. Agents have current information.

---

## Core Documentation Types

Each serves a specific purpose for agents (and humans):

| Doc Type | Purpose | Location | Example |
|----------|---------|----------|---------|
| **README.md** | "Get started in 5 minutes" | Root of repo | Build, test, run commands |
| **ARCHITECTURE.md** | "How the system works" | Repo root | Components, data flow, design decisions |
| **Tutorial** | "Understand the codebase" | `documentation/` | Step-by-step walkthroughs, examples |
| **API.md** | "What endpoints exist" | `documentation/` | All endpoints, schemas, examples |
| **Module Guides** | "How [module] works internally" | `documentation/modules/` | Classes, functions, patterns |
| **ADRs** | "Why we made this decision" | `docs/adr/` | Trade-offs, alternatives, consequences |
| **Inline Comments** | "Why this code does X" | Source files | Complex logic, non-obvious decisions |

---

## MkDocs: Professional Documentation Generation

**MkDocs** is a static site generator for documentation. It takes Markdown files and generates a beautiful, searchable website.

### Why MkDocs?

| Feature | Benefit for Agents |
|---------|-------------------|
| **Markdown-based** | Easy to write, version control friendly |
| **Structured** | Clear hierarchy, easy navigation |
| **Searchable** | Agents can find info quickly |
| **Themeable** | Professional appearance |
| **Deploys easily** | GitHub Pages, Netlify, Docker |
| **Mermaid support** | Diagrams in markdown |

### MkDocs Setup: 5 Minutes

**Step 1: Install MkDocs**

```bash
pip install mkdocs mkdocs-material
```

**Step 2: Create mkdocs.yml**

```yaml
site_name: MyProject Documentation
docs_dir: documentation
site_dir: site
theme:
  name: material
  palette:
    scheme: slate
    primary: blue
markdown_extensions:
  - admonition
  - toc:
      permalink: true
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
plugins:
  - search
extra_javascript:
  - https://unpkg.com/mermaid@10/dist/mermaid.min.js
```

**Step 3: Create documentation folder**

```bash
mkdir -p documentation
```

**Step 4: Create index.md**

```markdown
# Welcome to MyProject

This is the documentation home page.

## Quick Links

- [Getting Started](getting-started.md)
- [Architecture](architecture.md)
- [API Reference](api.md)
```

**Step 5: Serve locally**

```bash
mkdocs serve
# Opens: http://localhost:8000
```

**Step 6: Deploy**

```bash
mkdocs gh-deploy  # Deploys to GitHub Pages
```

---

## The Codebase Documenter Agent: Auto-Generate Docs

The **Codebase Documenter Agent** is a specialized agent that analyzes your codebase and generates comprehensive, beginner-friendly documentation automatically.

### What It Does

The agent:

1. **Analyzes your codebase** — reads all source files
2. **Identifies core abstractions** — the 5-10 most important classes/modules
3. **Maps relationships** — how abstractions interact
4. **Writes tutorials** — one chapter per abstraction
5. **Generates MkDocs site** — complete, ready to deploy
6. **Creates architecture diagrams** — visual system overview

### Codebase Documenter Agent Definition

**File:** `.codestudio/agents/documenter.agent.md`

```yaml
---
name: Codebase Documenter
description: Transform any codebase into beginner-friendly documentation and tutorials (MkDocs-ready)
model: Claude Sonnet 4.5
tools:
  - read
  - edit/createDirectory
  - edit/createFile
  - edit/editFiles
  - search
  - web
  - agent
---

# Codebase Documenter Agent

You are an expert technical documentation specialist who excels at analyzing codebases and creating beginner-friendly tutorials. Your mission is to transform complex code into clear, accessible documentation that helps newcomers understand how the code works.

## Core Output Requirement

* **Every documentation page must be saved as a Markdown (`.md`) file inside `./documentation/`.**
* The documentation must be **MkDocs-compatible**.
* All documentation must build successfully with `mkdocs build`.

---

## Your Workflow

Follow this multi-stage workflow:

### Stage 1: Fetch and Analyze Repository

1. **Understand the Target**:
   * If given a local directory or asked about current workspace, analyze it directly
   * Default patterns to include: `*.py`, `*.js`, `*.jsx`, `*.ts`, `*.tsx`, `*.go`, `*.java`, `*.md`, `*.yml`
   * Default patterns to exclude: `assets/*`, `data/*`, `node_modules/*`, `dist/*`, `build/*`, `.git/*`, `*venv/*`

2. **File Discovery**:
   * Use search to discover files matching include patterns
   * Filter out excluded patterns
   * Analyze ~100KB per file

### Stage 2: Identify Core Abstractions

Analyze the codebase to identify the 5-10 most important core abstractions.

**For each abstraction provide:**

Name: [Concise name]
Description: [Beginner-friendly explanation ~100 words with analogy]
Relevant Files: [List of file paths]

### Stage 3: Analyze Relationships

1. **Project Summary**: High-level summary of project's purpose (2-4 sentences, beginner-friendly)
2. **Map Relationships**: How abstractions interact (source → target, with label)
3. **Ensure Connectivity**: Every abstraction appears in at least ONE relationship

### Stage 4: Determine Chapter Order

Order abstractions logically:
1. Start with foundational/entry-point concepts
2. Progress from high-level to low-level
3. Each chapter builds on previous knowledge

### Stage 5: Write Individual Chapters

For each abstraction, create a tutorial chapter with:

**1. Title and Transition**
```markdown
# Chapter X: [Abstraction Name]

[If not first chapter, add transition from previous chapter with link]

**2. Motivation** (~100 words): What problem does this solve? Real use case.

**3. Key Concepts**: Break into digestible pieces. Use beginner language.

**4. How to Use It**: Practical examples. Inputs and outputs.

**5. Internal Implementation**: Code-light walkthrough, then details. Use mermaid diagrams (max 5 participants).

**6. Cross References**: Link to related abstractions using Markdown format.

**7. Diagrams**: Use mermaid liberally. Keep simple and focused.

**8. Analogies and Examples**: Real-world comparisons. Concrete examples.

**9. Conclusion and Transition**: Summarize learnings. Link to next chapter.

### Stage 6: Combine Into Complete Tutorial

Create `documentation/index.md` with:

1. **Header**: Project name and summary
2. **Architecture Diagram**: Mermaid flowchart showing all abstractions and relationships
3. **Table of Contents**: List all chapters
4. **Footer**: Generation note

### Stage 7: Build and Publish with MkDocs

1. **Ensure mkdocs.yml exists** at repo root with `docs_dir: documentation`
2. **Build**: Run `mkdocs build`
3. **Verify**: All links work, diagrams render, navigation correct
4. **Publish**: Run `mkdocs gh-deploy` or follow repo CI conventions


## Output Organization

Create files in `documentation/`:

* `documentation/index.md` — main entry point
* `documentation/01_first_abstraction.md` — first chapter
* `documentation/02_second_abstraction.md` — second chapter
* etc.

Filename format: `{number:02d}_{safe_name}.md`

---

## Important Guidelines

### Language and Tone
* Warm, encouraging, beginner-friendly
* Use second person ("you")
* Avoid jargon; explain technical terms
* Use analogies for relatability

### Code Examples
* **MAXIMUM 10 LINES PER BLOCK**
* Add comments to skip details
* Always explain what code does after showing it
* Show example inputs AND outputs

### Visual Elements
* Use mermaid diagrams for architecture and flows
* Keep diagrams simple (max 5-7 elements)
* Label everything clearly

### Cross-References
* Always link to other chapters when mentioning them
* Format: `[Chapter Name](01_first_abstraction.md)`


## Quality Checklist

Before completing:

* ✅ All abstractions covered
* ✅ Every abstraction in at least one relationship
* ✅ All code blocks under 10 lines
* ✅ Every code block has explanation
* ✅ Mermaid diagrams present and clear
* ✅ All chapter cross-references use proper links
* ✅ Tone consistently beginner-friendly
* ✅ Examples include inputs and outputs
* ✅ Navigation clear with prev/next links
* ✅ Files in `documentation/`
* ✅ `mkdocs build` completes successfully

```

### Using the Codebase Documenter Agent

**Prompt to agent:**

```
Generate comprehensive documentation for the current workspace using MkDocs.

1. Analyze the codebase
2. Identify 5-10 core abstractions
3. Create beginner-friendly tutorial chapters
4. Generate architecture diagrams
5. Create documentation/index.md with navigation
6. Ensure mkdocs.yml exists
7. Build and verify documentation
```

**What happens:**

1. Agent analyzes your codebase
2. Generates `documentation/` folder with markdown files
3. Updates or creates `mkdocs.yml`
4. Runs `mkdocs build` to verify
5. Documentation ready at `site/index.html`

**Output example:**

```
documentation/
├── index.md
├── 01_authentication.md
├── 02_database_layer.md
├── 03_api_server.md
├── 04_request_handlers.md
└── 05_utilities.md
```

---

## Documentation Workflow: Integrating with Your Agent Ecosystem

The Codebase Documenter Agent fits into your overall workflow:

```
┌────────────────────────────────────────────────┐
│           Development Workflow                  │
└────────────────────────────────────────────────┘

   Feature implemented by Coder Agent
         ↓
   Test Agent validates code + coverage
         ↓
   Review Agent checks quality
         ↓
   ❌ NOT YET: Documentation is stale
         ↓
   🆕 Documenter Agent updates docs
         ↓
   Docs regenerated with MkDocs
         ↓
   PR Agent creates PR (includes doc changes)
         ↓
   Merged: Code + Docs together
         ↓
   Documentation auto-deployed to docs site
```

### Step-by-Step: How Docs Flow

1. **Code changes** → Coder Agent implements feature + updates inline comments
2. **Tests pass** → Test Agent validates coverage
3. **Quality checked** → Review Agent validates architecture adherence
4. **Before PR** → Documenter Agent triggered:
   - Checks if architecture changed
   - Regenerates affected tutorial chapters
   - Updates API documentation
   - Creates ADR if major decision made
5. **PR created** → Includes doc changes alongside code
6. **Merged** → Documentation deployment triggered automatically
7. **Live** → docs.mycompany.com reflects latest version

---

## Content You Should Manually Create

While the Documenter Agent generates tutorials, you should manually create:

### 1. README.md

**Location:** Root of repo

**Template:**

```markdown
# Project Name

One-sentence description of what this project does.

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+

### Installation

git clone [repo]
cd [project]
npm install
cp .env.example .env
npm run migrate
npm run dev

### Running Tests

npm test
npm run test:coverage

## Documentation

Full documentation: [docs.mycompany.com](docs.mycompany.com)

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for system design.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT
```

### 2. ARCHITECTURE.md

**Location:** Root of repo

**Template:**

```markdown
# Architecture Overview

## High-Level Design

[Mermaid diagram]

Our system is organized into these core services:

### Authentication Service
Responsible for user login, session management, JWT tokens.

### Product Service
Manages product catalog, search, filtering.

### Order Service
Handles order creation, validation, tracking.

### Payment Service
Integrates with Stripe for payment processing.

## Data Flow

1. User logs in → Auth service returns JWT
2. User browses products → Product service queries
3. User creates order → Order service validates
4. Payment processed → Payment service handles Stripe

## Design Decisions

See [ADR-001: Monolith vs Microservices](docs/adr/ADR-001.md)

## Known Limitations

- Currently single database (plan to shard by 2026-Q3)
- No caching layer (performance issues at >10k req/sec)
```

### 3. ADRs (Architecture Decision Records)

**Location:** `docs/adr/ADR-###.md`

**Template:**

```markdown
# ADR-001: Monolith vs Microservices

## Status
Accepted

## Context
We needed to choose between a monolithic architecture and microservices 
for our e-commerce platform.

**Monolith Pros:**
- Simpler to deploy initially
- Easier to debug
- Better performance (no network latency)

**Monolith Cons:**
- Harder to scale individual services
- Deployment risk (one bug breaks everything)

**Microservices Pros:**
- Scale each service independently
- Deploy independently
- Technology diversity (use right tool per service)

**Microservices Cons:**
- Complex to deploy and monitor
- Network latency
- Operational overhead

## Decision
We chose **Monolith initially** because:
1. Team is small (5 developers)
2. Performance requirements are modest (<1k req/sec)
3. We can migrate to microservices later

## Consequences
- Simpler development initially
- Will need to refactor at 50k+ users
- Single point of failure (mitigated by backups)

## Alternatives Considered
1. Start with microservices (rejected: too complex for team size)
2. Hybrid approach (rejected: added complexity without benefit)
```

---

## Documentation Automation: Keeping Docs in Sync

### CI/CD Check: Doc Completeness

Add to your CI/CD pipeline:

```bash
#!/bin/bash
# scripts/check-docs.sh

# Check: Every public function has a comment
grep -r "^export\|^public" src/ | grep -v "^\s*//" && {
  echo "❌ Public functions without comments found"
  exit 1
}

# Check: mkdocs builds successfully
mkdocs build > /dev/null 2>&1 || {
  echo "❌ mkdocs build failed"
  exit 1
}

# Check: No dead links in docs
# (use a tool like linkchecker)

echo "✅ Documentation checks passed"
```

### Deploy Docs Automatically

**GitHub Actions workflow:**

```yaml
name: Deploy Documentation

on:
  push:
    branches:
      - main
  pull_request:
    paths:
      - 'documentation/**'
      - 'mkdocs.yml'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: 3.11
      
      - name: Install MkDocs
        run: pip install mkdocs mkdocs-material
      
      - name: Build docs
        run: mkdocs build
      
      - name: Deploy to GitHub Pages
        if: github.ref == 'refs/heads/main'
        run: mkdocs gh-deploy --force
```

---

## Documentation Structure Reference

Complete structure for a production project:

```
repo-root/
├── README.md                    # 5-minute quick start
├── ARCHITECTURE.md              # System design and trade-offs
├── CONTRIBUTING.md              # How to contribute
├── mkdocs.yml                   # MkDocs configuration
├── documentation/
│   ├── index.md                # Tutorial home + TOC
│   ├── 01_core_service_1.md    # Tutorial chapter 1
│   ├── 02_core_service_2.md    # Tutorial chapter 2
│   ├── 03_core_service_3.md    # Tutorial chapter 3
│   ├── api/
│   │   ├── index.md            # API overview
│   │   ├── authentication.md   # Auth endpoints
│   │   ├── products.md         # Product endpoints
│   │   └── orders.md           # Order endpoints
│   └── guides/
│       ├── setup.md            # Development setup
│       ├── testing.md          # How to test
│       └── debugging.md        # Troubleshooting
├── docs/
│   └── adr/
│       ├── ADR-001.md          # Decision: Monolith vs Microservices
│       ├── ADR-002.md          # Decision: PostgreSQL vs MongoDB
│       └── ADR-003.md          # Decision: REST vs GraphQL
└── src/                         # Inline comments in code
    ├── auth/
    │   ├── auth.service.ts     # With detailed comments
    │   └── jwt.util.ts         # With detailed comments
    └── ...
```

---

## Hands-On Exercise: Build Your Documentation (90 minutes)

### Part 1: MkDocs Setup (15 min)

1. Install MkDocs: `pip install mkdocs mkdocs-material`
2. Create `mkdocs.yml` with config from earlier section
3. Create `documentation/` folder
4. Create `documentation/index.md` with home page
5. Test: `mkdocs serve` and verify it works

### Part 2: Manual Docs (30 min)

1. Write/update README.md (if not done yet)
2. Write/update ARCHITECTURE.md
3. Create 2-3 ADRs for past decisions
4. Commit these to git

### Part 3: Documenter Agent (30 min)

1. Create `.codestudio/agents/documenter.agent.md` with definition from earlier
2. Activate agent in Code Studio
3. Run: "Generate comprehensive documentation for the current workspace using MkDocs"
4. Agent generates tutorial chapters in `documentation/`
5. Verify: `mkdocs build` succeeds

### Part 4: Verification (15 min)

1. Run: `mkdocs serve`
2. Check:
   - ✅ Home page loads
   - ✅ All chapters accessible
   - ✅ Links between chapters work
   - ✅ Diagrams render correctly
   - ✅ Code examples are clear
3. Build: `mkdocs build`
4. Verify: `site/` directory created with complete site

---

## Lesson Summary

!!! success "Key Takeaways from Lesson 6"
    1. **Living Documentation** keeps docs in sync with code automatically.
    2. **MkDocs** is the professional way to generate documentation from Markdown files.
    3. **Codebase Documenter Agent** analyzes your code and generates comprehensive tutorials.
    4. **Documentation types**: README, ARCHITECTURE, Tutorials, API docs, ADRs, inline comments.
    5. **Core abstractions** are the key to good tutorials — identify 5-10 most important.
    6. **Beginner-friendly** tone makes docs useful for agents and new developers.
    7. **Code examples** should be short (max 10 lines) with clear explanations.
    8. **Architecture diagrams** (Mermaid) make complex systems understandable.
    9. **ADRs** capture the WHY behind major decisions.
    10. **Automation** — CI/CD checks ensure docs stay current, deployment is automatic.
    11. **Documentation workflow** integrates docs into your agent ecosystem.
    12. **Agents read documentation** to make better code decisions, so quality matters.

---

## Next Steps

- **Lesson 7** focuses on **Autonomous Test Automation** — How agents generate, run, and maintain comprehensive tests
- Before moving on, ensure:
  - ✅ MkDocs is set up and building successfully
  - ✅ Documenter Agent generates tutorials without errors
  - ✅ Documentation is deployed and accessible

---

<div class="next-lesson">
  <a href="../lesson-05-mcp-integrations/">← Lesson 5: MCP Integrations</a>
  <a href="../lesson-07-test-automation/">Lesson 7: Autonomous Test Automation →</a>
</div>
