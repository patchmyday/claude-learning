# CLAUDE.md Best Practices: Comprehensive Research Findings

> Compiled from official Anthropic docs, community discussions, blog posts, and practitioner guides.

---

## Table of Contents

1. [What is CLAUDE.md?](#1-what-is-claudemd)
2. [Core Principles (WHY, WHAT, HOW)](#2-core-principles-why-what-how)
3. [The L0–L6 Maturity Model](#3-the-l0l6-maturity-model)
4. [File Structure & Organization](#4-file-structure--organization)
5. [What to Include vs. Exclude](#5-what-to-include-vs-exclude)
6. [Writing Effective Instructions](#6-writing-effective-instructions)
7. [Size & Length Guidelines](#7-size--length-guidelines)
8. [Progressive Disclosure & Modular Design](#8-progressive-disclosure--modular-design)
9. [Advanced Features](#9-advanced-features)
10. [Anti-Patterns & Common Mistakes](#10-anti-patterns--common-mistakes)
11. [Verification & Testing](#11-verification--testing)
12. [Optimization Through Prompt Learning](#12-optimization-through-prompt-learning)
13. [Community Insights & Debates](#13-community-insights--debates)
14. [Practical Implementation Checklist](#14-practical-implementation-checklist)
15. [Sources](#15-sources)

---

## 1. What is CLAUDE.md?

CLAUDE.md is a special markdown file that Claude Code automatically reads at the start of **every conversation**. It provides persistent project context that survives across sessions, eliminating the need to repeat project-specific instructions.

**Key characteristics:**
- Loaded into the context window as a user message (not system prompt)
- Acts as the "only file that by default goes into every single conversation" (HumanLayer)
- Functions as onboarding documentation for Claude into your codebase
- Is **advisory context**, not enforced configuration — how you write it affects compliance
- Accompanied by a system reminder: *"this context may or may not be relevant to your tasks"*

**Two complementary memory systems exist:**

| Feature | CLAUDE.md | Auto Memory |
|---------|-----------|-------------|
| Who writes it | You | Claude |
| Contains | Instructions and rules | Learnings and patterns |
| Scope | Project, user, or org | Per working tree |
| Loaded into | Every session (full file) | Every session (first 200 lines of MEMORY.md) |
| Use for | Standards, workflows, architecture | Build commands, debugging insights, discovered preferences |

---

## 2. Core Principles (WHY, WHAT, HOW)

*Source: HumanLayer Blog*

Every effective CLAUDE.md should address three dimensions:

### WHY — Strategic Context
- Project purpose and objectives
- Business or technical rationale for design decisions
- Function of different repository components
- *Why* things are built the way they are

### WHAT — Technical Architecture
- Stack and technology overview
- Project structure and organization
- Critical for monorepos: identify apps, shared packages, and their purposes
- Help Claude locate relevant code sections

### HOW — Operational Guidance
- Build and development tools (e.g., "use bun instead of node")
- Testing and verification procedures
- Compilation and type-checking steps
- What constitutes successful completion
- Common bash commands Claude can't guess

---

## 3. The L0–L6 Maturity Model

*Source: Dev.to / Cleverhoods*

A structured capability framework for CLAUDE.md files:

### L0: Absent
No instruction file exists. Claude infers everything from code and training data alone.

### L1: Basic
A CLAUDE.md file exists and is tracked in version control. Signals acknowledgment that AI agents need project-specific context.

### L2: Scoped
Explicit constraints using **RFC 2119 language** (MUST, MUST NOT, SHOULD). Prescriptive rules rather than descriptions.
- "Prefer TypeScript" → suggestion Claude might ignore
- "MUST use TypeScript strict mode" → rule Claude tends to follow

### L3: Structured
Multiple files split by concern, with the main document routing to external references. Enables team collaboration and reduces cognitive load.

### L4: Abstracted
**Path-scoped rules** load conditionally based on which codebase section is being edited. Improves token efficiency and contextual relevance.

```markdown
---
paths:
  - "src/api/**/*.ts"
---
# API Development Rules
- All API endpoints must include input validation
- Use the standard error response format
```

### L5: Maintained
L4 structure backed by discipline: a backbone file documenting the codebase, staleness tracking, and **scheduled reviews** to prevent decay.

### L6: Adaptive
Dynamic capabilities through skills that activate based on detected tasks and MCP servers for external integrations. Still emerging in practice.

**Self-assessment:** Ask "Should we move from L2 to L4?" — precise and answerable. "Is my CLAUDE.md good enough?" — vague and unanswerable.

---

## 4. File Structure & Organization

### Location Hierarchy (by scope)

| Scope | Location | Purpose | Shared with |
|-------|----------|---------|-------------|
| **Managed policy** | `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS) | Org-wide rules managed by IT | All users in organization |
| **Project** | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team-shared project instructions | Team via source control |
| **User** | `~/.claude/CLAUDE.md` | Personal preferences for all projects | Just you |
| **Subdirectory** | `./subdir/CLAUDE.md` | Module-specific rules | Team via source control |

### Loading Behavior
- **Parent/ancestor CLAUDE.md files**: Loaded in full at launch by walking up the directory tree
- **Subdirectory CLAUDE.md files**: Loaded **on demand** when Claude reads files in those directories
- **User-level rules** (`~/.claude/rules/`): Loaded before project rules (lower priority)

### Recommended Directory Structure

```
project/
├── CLAUDE.md                    # Global rules (WHY, WHAT, HOW)
├── .claude/
│   ├── CLAUDE.md               # Alternative location for main file
│   ├── settings.json           # Hooks, permissions
│   ├── rules/
│   │   ├── code-style.md       # Code style guidelines
│   │   ├── testing.md          # Testing conventions
│   │   ├── security.md         # Security requirements
│   │   └── frontend/           # Subdirectory organization
│   │       └── react.md
│   ├── skills/
│   │   └── fix-issue/
│   │       └── SKILL.md        # Reusable workflows
│   ├── agents/
│   │   └── security-reviewer.md
│   └── commands/
│       └── review.md           # Custom slash commands
├── agent_docs/                  # Progressive disclosure docs
│   ├── building_the_project.md
│   ├── running_tests.md
│   ├── code_conventions.md
│   └── service_architecture.md
├── backend/
│   └── CLAUDE.md               # Backend-specific rules
└── frontend/
    └── CLAUDE.md               # Frontend-specific rules
```

---

## 5. What to Include vs. Exclude

### ✅ Include

| Category | Examples |
|----------|----------|
| **Bash commands Claude can't guess** | `pnpm test`, `make lint`, custom scripts |
| **Code style rules differing from defaults** | "Use ES modules, not CommonJS", "Destructure imports" |
| **Testing instructions** | Preferred test runners, test patterns, "run single tests not full suite" |
| **Repository etiquette** | Branch naming, PR conventions, commit message format |
| **Architectural decisions** | Why certain patterns were chosen, key abstractions |
| **Developer environment quirks** | Required env vars, non-obvious setup steps |
| **Common gotchas** | Non-obvious behaviors, known issues, warnings |
| **Verification criteria** | How to validate changes, what constitutes "done" |

### ❌ Exclude

| Category | Why |
|----------|-----|
| **Things Claude can figure out from code** | Wastes tokens, may become stale |
| **Standard language conventions** | Claude already knows them |
| **Detailed API documentation** | Link to docs instead |
| **Information that changes frequently** | Will become outdated |
| **Long explanations or tutorials** | Too verbose for context window |
| **File-by-file codebase descriptions** | Claude can explore the codebase |
| **Self-evident practices** | "Write clean code" adds nothing |
| **Code style guidelines** (controversial) | HumanLayer argues: "Never send an LLM to do a linter's job" — use actual linters instead |

---

## 6. Writing Effective Instructions

### Language Precision

| Weak | Strong |
|------|--------|
| "Format code properly" | "Use 2-space indentation" |
| "Test your changes" | "Run `npm test` before committing" |
| "Keep files organized" | "API handlers live in `src/api/handlers/`" |
| "Prefer TypeScript" | "MUST use TypeScript strict mode" |

### Emphasis for Adherence
- Add "IMPORTANT" or "YOU MUST" for critical rules
- Use RFC 2119 language (MUST, MUST NOT, SHOULD, SHOULD NOT)
- Use markdown formatting: headers and bullets for scannable structure
- Conditional instructions ("if X then Y") signal relevance more effectively

### Structure Best Practices
- Use markdown headers and bullets to group related instructions
- Organize by functional area or priority
- Make conventions explicit rather than assumed
- Separate concerns into distinct sections
- Use `file:line` references pointing to authoritative code rather than embedding snippets

---

## 7. Size & Length Guidelines

### Official Anthropic Recommendation
- **Target: under 200 lines** per CLAUDE.md file
- Longer files consume more context and reduce adherence

### HumanLayer Recommendation
- **Recommended: less than 300 lines; under 60 lines is optimal**
- HumanLayer's own standard is under 60 lines

### The Instruction Count Problem
- Frontier LLMs can follow approximately **150–200 instructions** reliably
- Claude Code's system prompt already contains ~50 instructions, leaving limited capacity
- **Decay pattern**: Smaller models show exponential degradation; frontier thinking models show linear decay
- Each additional instruction reduces instruction-following quality **uniformly across all instructions**

### Quality Test
For each line, ask: *"Would removing this cause Claude to make mistakes?"* If not, cut it.

### When CLAUDE.md is Too Large
- If Claude keeps doing something wrong despite having a rule → file is probably too long and the rule is getting lost
- If Claude asks questions answered in CLAUDE.md → phrasing might be ambiguous

---

## 8. Progressive Disclosure & Modular Design

### The Problem
Loading all context regardless of task wastes token budget and dilutes focus.

### Solution: External Documentation
Instead of embedding everything in CLAUDE.md, organize task-specific guidance in separate files:

```
agent_docs/
  ├── building_the_project.md
  ├── running_tests.md
  ├── code_conventions.md
  ├── service_architecture.md
  ├── database_schema.md
  └── service_communication_patterns.md
```

In CLAUDE.md, include a brief **manifest** of available resources with descriptions. Claude decides which are relevant and reads them before starting work.

### Import Syntax
Use `@path/to/file` in CLAUDE.md to pull in additional files:

```markdown
See @README.md for project overview and @package.json for available npm commands.

# Additional Instructions
- Git workflow: @docs/git-instructions.md
- Personal overrides: @~/.claude/my-project-instructions.md
```

- Relative paths resolve relative to the file containing the import
- Maximum depth: 5 hops of recursive imports
- First-time external imports trigger an approval dialog

### Path-Scoped Rules (`.claude/rules/`)
Rules with `paths` frontmatter only load when Claude works with matching files:

```markdown
---
paths:
  - "src/**/*.{ts,tsx}"
  - "tests/**/*.test.ts"
---
# TypeScript Testing Rules
...
```

### Skills vs. CLAUDE.md
- **CLAUDE.md/rules**: Loaded every session or when matching files opened
- **Skills** (`.claude/skills/`): Load **on demand** when invoked or when Claude determines relevance
- Use skills for task-specific instructions that don't need to be in context all the time

---

## 9. Advanced Features

### Custom Slash Commands
Store frequently-used instructions in `.claude/commands/`:
```markdown
# .claude/commands/review.md
Review $ARGUMENTS for code quality, edge cases, and security issues.
```
Execute via `/review filename.py`

### Sub-Agents
Define specialized roles in `.claude/agents/`:
```markdown
# .claude/agents/security-reviewer.md
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---
```

### Hooks (Deterministic Enforcement)
Unlike CLAUDE.md instructions (advisory), hooks are **deterministic**:
- Run scripts automatically at specific workflow points
- Use for actions that must happen every time with zero exceptions
- Example: Run eslint after every file edit, block writes to migrations folder

### MCP Servers
Enable external tool integration (databases, browsers, documentation):
- Postgres MCP for direct database queries
- Puppeteer for browser automation
- Context7 for latest library documentation

### Compaction Behavior
- CLAUDE.md **fully survives** `/compact` — re-read from disk and re-injected
- Add instructions like: "When compacting, always preserve the full list of modified files"
- If an instruction disappeared after compaction, it was given in conversation, not in CLAUDE.md

### Monorepo Management
Use `claudeMdExcludes` in settings to skip irrelevant CLAUDE.md files:
```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

---

## 10. Anti-Patterns & Common Mistakes

### 1. The Kitchen Sink Session
Start with one task, ask something unrelated, return to the first task. Context fills with irrelevant information.
**Fix**: `/clear` between unrelated tasks.

### 2. Code Style Guidelines as Instructions
"Never send an LLM to do a linter's job. LLMs are comparably expensive and incredibly slow compared to traditional linters and formatters." (HumanLayer)
**Fix**: Use actual linters (Biome, ESLint) + Claude Code hooks.

### 3. Instruction Bloat / Hotfix Dumping
Treating CLAUDE.md as a dump for every behavior fix. Each added instruction degrades all other instructions.
**Fix**: Ruthlessly prune. Delegate to tools (hooks, linters) where possible.

### 4. Auto-Generation via `/init` Without Refinement
CLAUDE.md is "the highest leverage point" — every line deserves deliberate consideration.
**Fix**: Use `/init` as a starting point, then manually refine. Never ship unreviewed auto-generated instructions.

### 5. Copy-Pasting Rules Across Components
Rules for a stable subsystem don't transfer to components still being learned.
**Fix**: Use path-scoped rules to target specific areas.

### 6. The Over-Specified CLAUDE.md
If Claude ignores rules, the file is probably too long and important rules get lost in noise.
**Fix**: Prune aggressively. If Claude already does something correctly without the instruction, delete it.

### 7. Correcting Over and Over
Context polluted with failed approaches.
**Fix**: After two failed corrections, `/clear` and write a better initial prompt.

### 8. The Trust-Then-Verify Gap
Plausible-looking code that doesn't handle edge cases.
**Fix**: Always provide verification (tests, scripts, screenshots).

### 9. Ignoring Maintenance
Structures rot silently without review cadence.
**Fix**: Establish review rhythm aligned with project velocity.

### 10. The Leverage Error
Bad priorities in what to fix:
- Bad code = localized damage
- Bad implementation plan = widespread code issues
- **Bad CLAUDE.md = compromises every phase** (highest leverage, highest damage from errors)

---

## 11. Verification & Testing

### The Single Highest-Leverage Practice
*Source: Official Anthropic Best Practices*

> "Include tests, screenshots, or expected outputs so Claude can check itself. This is the single highest-leverage thing you can do."

### Strategies
| Strategy | Before | After |
|----------|--------|-------|
| Provide verification criteria | "implement email validation" | "write validateEmail. Test: user@example.com → true, invalid → false. Run tests after implementing" |
| Verify UI changes | "make dashboard look better" | "[paste screenshot] implement this design. Take screenshot and compare." |
| Address root causes | "the build is failing" | "build fails with [error]. Fix and verify. Address root cause, don't suppress error." |

### Canary Testing for Instructions
- Use "canary" requests (emoji signatures, honorifics like "Mr Tinkleberry")
- If Claude stops using the canary mid-conversation, instructions are being dropped
- Not perfect but indicates context degradation

---

## 12. Optimization Through Prompt Learning

*Source: Arize Blog*

### Two-Tier Strategy
1. **General coding ability**: Train across multiple repositories (+5.19% improvement)
2. **Repository-specific mastery**: Optimize using historical issues from your own codebase (+10.87% improvement)

### Optimization Cycle
1. Separate issue dataset into training/test splits
2. Run Claude Code on training examples, capturing git diffs
3. Execute unit tests for pass/fail
4. Generate LLM feedback explaining successes and failures
5. Feed data to meta-prompt for optimized system instructions
6. Test on held-out data
7. Iterate until accuracy plateaus

### Key Insight
"Overfitting" to a single repo becomes an advantage in production — this mirrors real developer workflows where you iterate on the same codebase daily.

---

## 13. Community Insights & Debates

*Source: Hacker News (HN) Discussion*

### Areas of Consensus
- **Progressive disclosure works** — modular docs beat monolithic files
- **Conditional instructions** ("if X then Y") improve relevance signaling
- **Git hooks + linters** are more reliable than CLAUDE.md for style enforcement
- **Shorter is better** — more content = more likely Claude ignores instructions

### Active Debates
| Topic | Pro | Con |
|-------|-----|-----|
| **Comments in code** | Help both humans and AI | May "poison" LLM reasoning on complex problems |
| **Context density** | Rich context helps simple tasks | Excessive context hurts complex reasoning |
| **Vendor lock-in** | CLAUDE.md is Claude-specific | Principles transfer; similar patterns in Cursor (.cursorrules), Copilot, etc. |
| **Measurability** | Anecdotal productivity gains | Hard to measure rigorously |
| **`/init` auto-generation** | Good starting point | "Highest leverage point" deserves manual crafting |

### Practical Wisdom
- Treat CLAUDE.md like code: review when things go wrong, prune regularly, test changes by observing behavior shifts
- Check it into git so the team can contribute — the file compounds in value over time
- Keep separate minimal and commented versions if you find verbose docs hurt complex tasks

---

## 14. Practical Implementation Checklist

### Getting Started (L1–L2)
- [ ] Create `CLAUDE.md` in project root
- [ ] Define WHY (purpose and rationale)
- [ ] Define WHAT (stack, structure, key locations)
- [ ] Define HOW (build, test, verify commands)
- [ ] Use prescriptive language (MUST/MUST NOT)
- [ ] Keep under 200 lines (ideally under 60)
- [ ] Commit to version control

### Scaling Up (L3–L4)
- [ ] Move domain-specific rules to `.claude/rules/`
- [ ] Add path-scoped frontmatter for conditional loading
- [ ] Create subdirectory CLAUDE.md for modules (monorepo)
- [ ] Set up `agent_docs/` for progressive disclosure
- [ ] Use `@path` imports for referenced files
- [ ] Configure hooks for deterministic enforcement
- [ ] Replace style instructions with linter + hooks

### Maturity (L5–L6)
- [ ] Establish review cadence for instruction freshness
- [ ] Create skills for task-specific workflows
- [ ] Set up custom slash commands for common tasks
- [ ] Define sub-agents for specialized reviews
- [ ] Connect MCP servers for external integrations
- [ ] Track staleness with backbone documentation
- [ ] Optimize with prompt learning (repo-specific tuning)

### Quality Checks
- [ ] Each line passes: "Would removing this cause mistakes?"
- [ ] No contradictions between CLAUDE.md files
- [ ] No content Claude can figure out from reading code
- [ ] No style rules (delegate to linters)
- [ ] Instructions are specific enough to verify
- [ ] File is scannable (headers, bullets, tables)

---

## 15. Sources

### Official Documentation
- [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) — Anthropic official guide
- [How Claude Remembers Your Project](https://code.claude.com/docs/en/memory) — CLAUDE.md and auto memory docs

### In-Depth Guides
- [Writing a Good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) — HumanLayer (WHY/WHAT/HOW framework, instruction count research, progressive disclosure)
- [The Ultimate Guide to CLAUDE.md](https://www.builder.io/blog/claude-md-guide) — Builder.io
- [CLAUDE.md Best Practices: From Basic to Adaptive](https://dev.to/cleverhoods/claudemd-best-practices-from-basic-to-adaptive-9lm) — L0–L6 maturity model
- [Claude Code CLAUDE.md Advanced Tips](https://kuanhaohuang.com/claude-code-claude-md-advanced-tips/) — Advanced techniques and templates

### Practitioner Insights
- [CLAUDE.md Best Practices from Optimizing with Prompt Learning](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/) — Arize (quantified optimization)
- [7 Claude Code Best Practices from Real Projects](https://www.eesel.ai/blog/claude-code-best-practices) — Eesel.ai
- [Hacker News Discussion](https://news.ycombinator.com/item?id=46098838) — Community debate and real-world experiences
- [CLAUDE.md Best Practices: 10 Sections to Include](https://uxplanet.org/claude-md-best-practices-1ef4f861ce7c) — UX Planet (Nick Babich)
