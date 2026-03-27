# The Definitive Guide to Writing CLAUDE.md

> Synthesized from 15+ sources: official Anthropic docs, community research, practitioner guides, and critical analysis.

---

## TL;DR

CLAUDE.md is persistent project context injected into every Claude Code session. It's **advisory context, not configuration** — Claude can and does ignore instructions it deems irrelevant. Write it like you're onboarding a brilliant but amnesic senior engineer: short, specific, universally applicable.

---

## Part 1: Understanding the System

### What CLAUDE.md Actually Is
- A markdown file loaded into every Claude Code conversation as a **user message** (not system prompt)
- Accompanied by a system reminder: *"this context may or may not be relevant to your tasks"*
- This framing gives Claude **permission to ignore** instructions — this is the root cause of most compliance failures
- It's the only file guaranteed to be in every session's context

### The Token Budget Reality
| Resource | Budget |
|----------|--------|
| Claude Code system prompt | ~50 instructions (fixed) |
| Your CLAUDE.md instructions | ~100-150 remaining |
| Performance degradation | Linear per added instruction (frontier models) |

**Critical insight**: Adding one low-value instruction degrades adherence to ALL instructions uniformly. Every line has a cost.

### What CLAUDE.md Is NOT
- A config file (it's probabilistic, not deterministic)
- A contract (Claude acknowledges rules then violates them ~20-30% of the time)
- A substitute for good prompting, clean code, or proper tooling
- The only lever — skills, hooks, and in-conversation instructions all matter

---

## Part 2: File Architecture

### Hierarchy (Broad → Specific, Later Overrides Earlier)

```
Managed Policy (IT-enforced, cannot be excluded)
  └── User Level (~/.claude/CLAUDE.md)
       └── Ancestor Directories (walking up from cwd)
            └── Project Level (./CLAUDE.md or ./.claude/CLAUDE.md)
                 └── Subdirectory (./subdir/CLAUDE.md — lazy-loaded)
```

### Loading Behavior
- **Eager (at launch)**: managed policy → user → ancestors → project → unconditional rules → @imports → MEMORY.md (200 lines)
- **Lazy (on demand)**: subdirectory CLAUDE.md, path-scoped rules, skills, memory topic files
- **Survives compaction**: CLAUDE.md is re-read from disk (conversation-only instructions are lost)

### Recommended Structure

```
project/
├── CLAUDE.md                    # Universal rules only (< 200 lines)
├── CLAUDE.local.md              # Personal overrides (.gitignore this)
├── .claude/
│   ├── rules/
│   │   ├── testing.md           # Unconditional (no frontmatter)
│   │   ├── api-design.md        # Path-scoped (with YAML frontmatter)
│   │   └── security.md          # Path-scoped
│   ├── skills/                  # On-demand task workflows
│   ├── commands/                # Custom slash commands
│   └── agents/                  # Specialized sub-agents
├── docs/
│   └── *.md                     # Referenced via @imports
└── src/
    └── api/
        └── CLAUDE.md            # Module-specific (lazy-loaded)
```

### Three-Tier Disclosure Model

| Tier | Mechanism | Loading | Use For |
|------|-----------|---------|---------|
| 1 | CLAUDE.md | Always | Universal rules, build commands |
| 2 | .claude/rules/ + @imports | Conditional or at startup | Domain-specific guidance |
| 3 | Skills + sub-agents | On demand | Task-specific workflows |

---

## Part 3: What to Write

### The WHY / WHAT / HOW Framework

**WHY** — Project purpose and design rationale
```markdown
# ShopFront
Next.js 14 e-commerce app with Stripe payments and Prisma ORM.
Auth uses JWT in httpOnly cookies. See @docs/auth-flow.md for details.
```

**WHAT** — Architecture and structure
```markdown
## Architecture
- /app — Next.js App Router pages and layouts
- /lib — Utilities and shared logic
- /prisma — Database schema and migrations
- /app/api — API routes (validation required on all endpoints)
```

**HOW** — Commands and workflows
```markdown
## Commands
- `pnpm dev` — Start dev server (port 3000)
- `pnpm test` — Run Vitest (run single test: `pnpm test path/to/file`)
- `pnpm lint` — ESLint + Prettier check
- `pnpm db:migrate` — Run Prisma migrations
```

### Include Checklist
- [ ] One-line project description (orients Claude instantly)
- [ ] Build/test/lint/deploy commands (exact commands, not descriptions)
- [ ] Architecture overview (directory layout, key abstractions)
- [ ] Code conventions Claude can't infer (ESM vs CJS, named vs default exports)
- [ ] Gotchas that have burned you ("Stripe webhook MUST validate signatures")
- [ ] Verification criteria ("run tests after changes", "take screenshot and compare")

### Exclude Checklist
- [ ] Things Claude can figure out from reading code
- [ ] Standard language conventions (Claude already knows them)
- [ ] Style rules enforceable by linters (use hooks instead)
- [ ] Detailed API docs (link via @imports)
- [ ] Task-specific instructions (use path-scoped rules or skills)
- [ ] Frequently-changing information (will go stale)
- [ ] Code snippets (use `file:line` references — snippets go stale)

---

## Part 4: How to Write It

### Language That Works
| Weak (Ignored) | Strong (Followed) |
|---|---|
| "Format code properly" | "Use 2-space indentation" |
| "Test your changes" | "Run `pnpm test` before committing" |
| "Keep files organized" | "API handlers live in `src/api/handlers/`" |
| "Prefer TypeScript" | "MUST use TypeScript strict mode, no `any` types" |
| "The project uses functional components" | "Use functional components" (imperative, not descriptive) |

### Emphasis: Use Sparingly
- Use `IMPORTANT:` or `NEVER` for truly critical rules only
- Use RFC 2119 language (MUST / SHOULD / MAY) for precision
- If everything is marked IMPORTANT, nothing is
- Back up critical rules with hooks for deterministic enforcement

### Structure for Scannability
- Use markdown headers to group related instructions
- Use bullet points, not paragraphs
- Put most critical rules at **top and bottom** (LLMs have position bias toward peripheries)
- Use tables for reference information

---

## Part 5: The Maturity Model (L0–L6)

### L0: Absent
No file. Claude infers everything from code and training data.

### L1: Basic
A CLAUDE.md exists, tracked in git. Contains build commands and basic conventions.

### L2: Scoped
Uses prescriptive RFC 2119 language (MUST/SHOULD). Rules are specific and verifiable.

### L3: Structured
Multiple files split by concern. Root file routes to external references.

### L4: Abstracted
Path-scoped rules in `.claude/rules/` with YAML frontmatter. Rules load only when relevant files are accessed. Reduces contextual noise by ~45%.

```markdown
---
paths:
  - "src/api/**/*.ts"
---
# API Rules
- All endpoints MUST include input validation
- Use standard error response format from @docs/api-patterns.md
```

### L5: Maintained
L4 + review cadence, staleness tracking, feedback loop from PR reviews.

### L6: Adaptive
Dynamic capabilities: skills, MCP servers, custom agents, prompt learning optimization.

### Where to Start
- **Solo project**: L2 is sufficient
- **Team project**: L3-L4 is the sweet spot
- **Large monorepo**: L4-L5 is recommended
- **Don't over-engineer**: L6 is for mature teams with clear needs

---

## Part 6: Honest Limitations (Devil's Advocate)

### The Expectation vs Reality Gap

| What Users Expect | What Actually Happens |
|---|---|
| CLAUDE.md is a contract | It's a suggestion framed as "may or may not be relevant" |
| Instructions are followed consistently | Compliance degrades linearly with count |
| 150 instructions is a safe limit | Your real budget is ~100 (system prompt uses ~50) |
| Progressive disclosure loads files on demand | Claude often skips referenced files it deems irrelevant |
| Rules survive compaction | Known reports of post-compaction instruction loss |
| Acknowledgment = compliance | Claude regularly reads, acknowledges, then violates rules |

### Known Failure Modes
1. **Post-compaction drift**: Instructions degrade after context compaction despite re-injection from disk
2. **Mid-conversation decay**: After 2-5 prompts, instruction adherence drops as context fills
3. **Acknowledgment ≠ compliance**: Claude confirms understanding then immediately violates rules
4. **Write-only knowledge bases**: Referenced docs are never accessed without explicit prompting
5. **Contradictory rules**: Accumulated instructions from different authors conflict silently

### What This Means for You
- **Don't rely solely on CLAUDE.md** — pair it with hooks, linters, and tests
- **Keep conversations focused** — `/clear` between unrelated tasks
- **Critical rules need enforcement** — hooks are deterministic, CLAUDE.md is probabilistic
- **Verify, don't trust** — provide tests and verification criteria
- **The canary test**: Add a trivial instruction (e.g., address you by a silly name) to detect when Claude stops reading. Cheap verification, but only detects total failure.

---

## Part 7: Complementary Systems

### The Full Toolkit

| Mechanism | Reliability | Use For |
|-----------|------------|---------|
| **Hooks** | Deterministic (100%) | Linting, formatting, blocking dangerous operations |
| **Tests** | Deterministic (100%) | Verifying correctness — "the single highest-leverage thing" (Anthropic) |
| **Linters** | Deterministic (100%) | Code style enforcement |
| **CLAUDE.md** | Probabilistic (~70-80%) | Conventions, architecture, commands, gotchas |
| **Skills** | On-demand | Task-specific workflows |
| **In-conversation prompts** | High (current turn) | Task-specific guidance, course correction |
| **Auto memory** | Probabilistic | Claude's own learnings about your project |

### The Pragmatic Stack
1. **CLAUDE.md** — lean universal rules (< 200 lines)
2. **Path-scoped rules** — domain-specific guidance, loaded conditionally
3. **Hooks + linters** — deterministic enforcement for what MUST be followed
4. **Tests** — ultimate verification of correctness
5. **Skills** — reusable task workflows
6. **Manual context injection** — for critical or complex tasks, paste relevant code directly

---

## Part 8: Getting Started

### If You Have No CLAUDE.md
1. Run `/init` — it detects your stack and generates a starting point
2. Delete everything obvious or generic (Claude already knows standard conventions)
3. Add your gotchas, non-obvious commands, and architectural decisions
4. Keep it under 100 lines
5. Commit to git

### If You Have One Already
1. Run the quality test: for each line, ask *"Would removing this cause Claude to make mistakes?"*
2. Delete anything that fails the test
3. Move task-specific rules to `.claude/rules/` with path-scoping
4. Set up hooks for anything that must be enforced deterministically
5. Review after 2-3 weeks — prune stale rules, consolidate redundant ones

### The Organic Growth Loop
1. Use Claude Code normally
2. When Claude makes a wrong assumption → add the correction to CLAUDE.md
3. When a PR review catches an undocumented convention → add it
4. Every few weeks → review and prune
5. CLAUDE.md compounds in value over time

---

## Example: Minimal but Effective CLAUDE.md (~60 lines)

```markdown
# MyApp

Next.js 14 e-commerce app with Stripe, Prisma, and Redis.

## Commands
- `pnpm dev` — dev server on port 3000
- `pnpm test` — run Vitest (single: `pnpm test path/to/file`)
- `pnpm test:e2e` — Playwright e2e tests
- `pnpm lint` — ESLint + Prettier
- `pnpm db:migrate` — Prisma migrations
- `pnpm db:seed` — seed test data

## Architecture
- /app — App Router pages and layouts
- /app/api — API routes (all require auth middleware)
- /components/ui — Reusable UI (Radix + Tailwind)
- /lib — Shared utilities
- /prisma — Schema and migrations

## Code Conventions
- TypeScript strict mode, no `any`
- Named exports only, no default exports
- Use `logger` from `@/lib/logger`, never `console.log`
- ESM imports only, no CommonJS
- Error messages MUST include: operation, expected state, actual state

## Gotchas
- Stripe webhook at /app/api/webhooks/stripe MUST validate signatures
- Redis required for rate limiting — `docker compose up redis` before dev
- NEVER modify prisma/migrations/ directly — always use `pnpm db:migrate`
- Auth tokens refresh silently; see src/lib/auth.ts:42 for flow

## Testing
- Run tests before committing
- Integration tests need Docker: `docker compose up -d`
- Mock external APIs only (Stripe, email); NEVER mock the database
- See @docs/testing-patterns.md for test utilities

## PR Conventions
- Branch from `develop`, not `main`
- Squash merge with conventional commit prefix (feat:, fix:, chore:)
```

---

## Sources

### Official
- [Anthropic: Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Anthropic: How Claude Remembers Your Project](https://code.claude.com/docs/en/memory)
- [Anthropic's own CLAUDE.md (claude-code-action)](https://github.com/anthropics/claude-code-action/blob/main/CLAUDE.md)

### Guides
- [HumanLayer: Writing a Good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [Builder.io: CLAUDE.md Guide](https://www.builder.io/blog/claude-md-guide)
- [L0–L6 Maturity Model (DEV Community)](https://dev.to/cleverhoods/claudemd-best-practices-from-basic-to-adaptive-9lm)
- [10 Advanced CLAUDE.md Tips](https://kuanhaohuang.com/claude-code-claude-md-advanced-tips/)

### Community
- [Hacker News Discussion](https://news.ycombinator.com/item?id=46098838)
- [Arize: Prompt Learning Optimization](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/)
- [Example CLAUDE.md (ToC Pattern)](https://gist.github.com/scpedicini/179626cfb022452bb39eff10becb95fa)

### Research
- Jaroslawicz et al. (2025) — LLM instruction compliance in agentic scenarios
