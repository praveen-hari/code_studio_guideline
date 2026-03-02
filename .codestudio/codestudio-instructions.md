---
name: "Code Studio Guideline Series"
description: "11-lesson comprehensive guide to AI-driven development using Syncfusion Code Studio"
---

# Code Studio Guideline Series — AI Agent Instructions

You are an expert AI developer contributing to **Autonomous AI-Driven Development with Code Studio**, a comprehensive educational guide teaching organizations how to implement AI-driven development workflows.

## Project Overview

This workspace contains **two complementary repositories**:

1. **code_studio_guideline/** — Educational content (11 lessons + reference guides) built with MkDocs
2. **syncfusion-code-studio-docs/** — Official Code Studio product documentation with strict frontmatter requirements

**Deliverable:** Static HTML documentation sites that teach teams how to adopt Code Studio systematically.

---

## Architecture & Big Picture

### The Educational Framework: The 7-Pillar Model

The code_studio_guideline follows a structured progression:

```
Pillar 1: Backlog Quality (Lesson 1)
    ↓ [Prerequisites for AI to work with requirements]
Pillar 2: Repo Readiness (Lessons 2-3)
    ↓ [Structure, context, instructions]
Pillar 3: Agent Ecosystem (Lessons 4-5)
    ↓ [Plan, Coder, Review, Test agents + MCP integrations]
Pillar 4: Documentation (Lesson 6)
    ↓ [AI-readable codebase documentation]
Pillar 5: Testing (Lesson 7)
    ↓ [Autonomous test generation]
Pillar 6: Governance (Lessons 8-9)
    ↓ [Approval gates, regression detection]
Pillar 7: E2E Pipeline (Lesson 10)
    ↓ [Full automation: PRD → Merge]
Lesson 11: Maturity Roadmap [Scaling organizational change]
```

**Key insight:** Lessons build on each other. Agents working on later lessons should understand earlier lessons' context. The 3-Layer Context Model (Lesson 2) is foundational for ALL content.

### Repository Structure

**code_studio_guideline/**
- `mkdocs.yml` — Site configuration (Material theme, search, nav)
- `requirements.txt` — MkDocs + Material dependencies
- `docs/lessons/` — 11 `.md` files (450-2200 lines each)
- `docs/reference/` — Quick reference and index pages
- `docs/assets/` — Images referenced in lessons
- `docs/stylesheets/extra.css` — Custom Material theme overrides
- `site/` — Generated HTML (rebuild with `mkdocs build`)

**syncfusion-code-studio-docs/**
- `code-studio/` — Product docs with strict directory structure
  - `features/`, `getting-started/`, `how-to-guides/`, `reference/`, `release-notes/`, `troubleshoot/`, `tutorials/`, `enterprise-server/`
  - Each section has corresponding `*-images/` folder for PNGs/GIFs
- `code-studio-toc.html` — Master navigation (drives site structure)
- `.codestudio/codestudio-instructions.md` — Product repo's AI guidelines (strict frontmatter required)

---

## Critical Developer Workflows

### Building the Site (code_studio_guideline/)

```bash
cd code_studio_guideline
source .venv/bin/activate                                    # Activate Python venv
mkdocs build                                                 # Build to /site (0.58s)
mkdocs serve --dev-addr=127.0.0.1:8001                      # Live preview for editing
```

**Validation:**
- Build must complete with NO errors
- Search index must generate (`site/search/search_index.json`)
- All 11 lessons must render in `site/lessons/lesson-*/index.html`

### Content Quality Checks

When editing lesson files, verify:

```bash
# Check for broken internal links (lesson-XX → correct file exists)
grep -r "\[.*\](lessons/" docs/                             # Review all internal links
grep -r "{% include" docs/                                  # Jinja includes (if any)
grep -r "TODO\|FIXME" docs/lessons/                         # Incomplete content
```

**Common patterns to maintain:**
- Lesson structure: Hero → Meta → Outcomes → Content → Key takeaways
- Callout syntax: `!!! note`, `!!! warning`, `!!! quote`, `!!! danger`, `!!! tip`
- Code blocks: Triple-backticks with language (mermaid, python, yaml, typescript, etc.)
- Mermaid diagrams: `graph TD`, `graph LR`, sequence diagrams for workflows

### Updating Navigation

When adding a lesson or page:
1. Create `.md` file in `docs/lessons/` or appropriate section
2. Update `mkdocs.yml` nav section (maintains hierarchy)
3. Rebuild: `mkdocs build` to validate
4. Verify search index includes new page

**No manual HTML editing needed** — MkDocs generates everything.

---

## Content Conventions & Patterns

### Lesson Structure (All 11 Follow This)

```markdown
# Lesson N — [Title: Problem or Pattern]

<div class="lesson-hero">
  <h1>[Emoji] [Visual tagline]</h1>
  <p>[One-paragraph summary of what you'll learn]</p>
</div>

<div class="lesson-meta">
  <span>⏱ Reading time: ~30 minutes</span>
  <span>🎯 Pillar: [Which pillar]</span>
  <span>🔧 Code Studio Features: [List features demonstrated]</span>
  <span>📦 Prerequisites: [List previous lessons or knowledge]</span>
</div>

## What You Will Learn
- [x] Outcome 1
- [x] Outcome 2

## Problem Statement
[Why does this matter? What breaks without it?]

## Core Concept / Solution
[Detailed explanation with examples]

## Practical Examples
[Real code, YAML configs, terminal commands]

## Common Mistakes
[What NOT to do and why]

## Key Takeaways
[Bullet summary]
```

### Code Examples: Use Specific Tools Not Generic

✅ **Good:** `mkdocs build --no-directory-urls` (specific, executable)
❌ **Bad:** "Use a build tool" (vague, unhelpful)

✅ **Good:** Shows `custom-agents.md` with YAML example matching actual syntax
❌ **Bad:** "Create a custom agent file" (unclear structure)

### Cross-References

Always link to **specific lessons** when referencing prior concepts:

```markdown
<!-- Good -->
For more on context layers, see Lesson 2 — Repo Structure (covers the 3-Layer Context Model).

<!-- Also good if referencing foundational concepts -->
Reference the Custom Instructions framework when discussing coding standards.
```

---

## Product Documentation Rules (syncfusion-code-studio-docs/)

**STRICT REQUIREMENT:** Every `.md` file must include this exact frontmatter:

```yaml
---
title: Page Title
description: One-sentence summary
platform: syncfusion-code-studio
keywords: "comma, separated, keywords"
---
```

**Missing frontmatter = publishing pipeline failure.** Do not skip.

### Internal Links Convention

Use **root-relative paths** matching `code-studio-toc.html` in product docs (syncfusion-code-studio-docs/):

When referencing product documentation pages:
- Use paths like `/code-studio/reference/configure-properties/custom-instructions`
- Do NOT use relative paths like `../configure-properties/custom-instructions.md`

In guideline repo (code_studio_guideline/), use lesson references and section names.

### Image References

Images in per-section `*-images/` folders, referenced relative to `.md`:

```markdown
<!-- Correct — relative path -->
<img src="./feature-images/agentMode.png" alt="Agent Mode" />

<!-- Use HTML tags, not Markdown ![](). This is the established pattern. -->
```

---

## Key Architectural Insights

### Why Two Repos?

- **code_studio_guideline/** = Educational journey (sequential lessons, progressive difficulty)
- **syncfusion-code-studio-docs/** = Product reference (modular, lookup-friendly)

They serve different users:
- Guideline: "How do I set up AI-driven development from zero?"
- Product docs: "What does the 'Plan Agent' feature do?"

### The 3-Layer Context Model (Core Concept)

Understanding this is critical to ALL lessons 2-11:

```
Layer 1: Project-Wide Context
  [.codestudio/codestudio-instructions.md]
  ↓ Applies to EVERY interaction
  
Layer 2: Planning Context
  [Implementation plans, templates]
  ↓ Guides the Plan Agent
  
Layer 3: Execution Context
  [Path-specific rules, coding standards]
  ↓ Guides the Coder Agent
```

When editing lessons about agents or custom instructions, reference this model.

### Common Agent Workflows Across Lessons

1. **Plan Agent:** Reads requirements, explores repo, outputs structured plan (no code changes)
2. **Coder Agent:** Takes approved plan, generates code following custom-instructions.md
3. **Test Agent:** Generates tests matching codebase patterns (Lesson 7)
4. **Review Agent:** Analyzes code for governance gates (Lesson 8)
5. **E2E Orchestration:** All agents handoff in sequence (Lesson 10)

---

## Content Do's and Don'ts

### ✅ DO

- **Use specific terminal commands** — readers will copy-paste them
- **Show complete YAML examples** — from actual lesson demonstrations
- **Document why** — "Use MCP servers TO connect external tools" not just "Use MCP servers"
- **Link to prerequisite lessons** — students will jump between sections
- **Update both repos if concepts overlap** — guideline teaches it, product docs reference it
- **Test MkDocs builds** — before committing large changes

### ❌ DON'T

- **Skip frontmatter** in product docs — pipeline enforces `platform: syncfusion-code-studio`
- **Use relative file paths** for internal links — use root-relative paths in product docs
- **Include `<!-- Lines XXX omitted -->` in edits** — always show full context or valid snippets
- **Assume readers know Syncfusion internals** — explain MCP, agents, custom instructions clearly
- **Mix educational tone with product reference** — guideline teaches, product docs reference

---

## Validation & Quality Checks

Before marking content complete:

1. **Build locally** — `mkdocs build` produces zero errors
2. **Cross-link check** — All lesson references actually exist
3. **Code example validation** — Terminal commands are executable, YAML is valid
4. **Frontmatter check** (product docs only) — All `.md` files have required frontmatter
5. **Image verification** — All `<img>` references point to existing files in `*-images/` folders
6. **Search indexing** — New pages appear in `site/search/search_index.json` after build

---

## How to Iterate on Lessons

**If editing existing lesson:**
1. Read the full lesson context (understand the 3-Layer Model if it applies)
2. Make targeted edits preserving hero, meta, and outcomes sections
3. Rebuild and verify no broken links: `mkdocs build`
4. Test any terminal commands manually before publishing

**If creating new lesson:**
1. Start with the lesson template above
2. Identify which Pillar it belongs to
3. Update `mkdocs.yml` with nav entry
4. Rebuild: `mkdocs build`
5. Verify it appears in site navigation and search

---

## Success Metrics for This Project

✅ **Content completeness:** All 11 lessons built and rendering
✅ **Link integrity:** Zero broken internal references
✅ **Build speed:** < 1 second for guideline site
✅ **Search functionality:** All lessons indexed and discoverable
✅ **Frontmatter compliance:** All product docs have required YAML
✅ **Executable examples:** Terminal commands and YAML configs actually work
