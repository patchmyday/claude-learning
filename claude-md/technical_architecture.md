# Technical Architecture of the CLAUDE.md File System

## Overview

CLAUDE.md is Claude Code's persistent instruction system — a set of markdown files that are injected into the context window at the start of every session. Because LLMs have frozen weights at inference time, CLAUDE.md is the **sole mechanism** for carrying project knowledge, coding standards, and behavioral guidance across sessions. Two complementary systems exist: **CLAUDE.md files** (human-authored instructions) and **auto memory** (Claude-authored learnings). Both are loaded every session but serve different purposes.

---

## 1. File Hierarchy and Precedence

CLAUDE.md files exist at five distinct scopes, ordered from broadest to most specific. **More specific locations take precedence over broader ones.**

```
┌─────────────────────────────────────────────────────────────┐
│  MANAGED POLICY (highest enforcement, cannot be excluded)   │
│  macOS: /Library/Application Support/ClaudeCode/CLAUDE.md   │
│  Linux/WSL: /etc/claude-code/CLAUDE.md                      │
│  Windows: C:\Program Files\ClaudeCode\CLAUDE.md             │
├─────────────────────────────────────────────────────────────┤
│  USER-LEVEL                                                 │
│  ~/.claude/CLAUDE.md                                        │
│  ~/.claude/rules/*.md                                       │
├─────────────────────────────────────────────────────────────┤
│  PROJECT-LEVEL                                              │
│  ./CLAUDE.md  OR  ./.claude/CLAUDE.md                       │
│  ./.claude/rules/*.md                                       │
├─────────────────────────────────────────────────────────────┤
│  ANCESTOR DIRECTORIES (walking up from cwd)                 │
│  ../CLAUDE.md, ../../CLAUDE.md, etc.                        │
├─────────────────────────────────────────────────────────────┤
│  SUBDIRECTORY (on-demand, lazy-loaded)                      │
│  ./subdir/CLAUDE.md                                         │
│  (loaded when Claude reads files in that subdirectory)      │
└─────────────────────────────────────────────────────────────┘
```

### Scope Details

| Scope | Location | Shared With | Use Case |
|-------|----------|-------------|----------|
| **Managed policy** | OS-specific system paths | All users in org | Company-wide coding standards, security policies, compliance |
| **User** | `~/.claude/CLAUDE.md` | Just you (all projects) | Personal preferences, tooling shortcuts |
| **Project** | `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team via source control | Project architecture, coding standards, workflows |
| **Ancestor** | Parent directories above cwd | Depends on repo structure | Monorepo shared instructions |
| **Subdirectory** | Child directories below cwd | Team via source control | Module-specific rules |

### Key Architectural Decision: Managed Policy Cannot Be Excluded

The `claudeMdExcludes` setting allows filtering out irrelevant CLAUDE.md files in large monorepos, but managed policy files are **immune to exclusion**. This ensures organization-wide instructions always apply.

```json
// .claude/settings.local.json — exclude irrelevant ancestor files
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

---

## 2. Loading Behavior

### Directory Tree Walk (Eager Loading)

At session start, Claude Code walks **up** the directory tree from the current working directory, loading every CLAUDE.md it finds:

```
If cwd = /repo/packages/frontend/

Loads (in order):
  1. Managed policy CLAUDE.md (OS path)
  2. ~/.claude/CLAUDE.md (user level)
  3. /repo/CLAUDE.md (ancestor)
  4. /repo/packages/CLAUDE.md (ancestor)
  5. /repo/packages/frontend/CLAUDE.md (project level)
  6. /repo/packages/frontend/.claude/CLAUDE.md (project level alt)
  7. ~/.claude/rules/*.md (user rules)
  8. .claude/rules/*.md without paths: frontmatter (unconditional project rules)
```

All files from the directory hierarchy **above** the working directory are loaded **in full** at launch.

### On-Demand Subdirectory Loading (Lazy Loading)

CLAUDE.md files in subdirectories below the working directory are **not** loaded at launch. They are included **when Claude reads files in those subdirectories**. This is a critical performance optimization — it prevents loading potentially hundreds of subdirectory instruction files in a large monorepo.

### Additional Directories

The `--add-dir` flag provides access to extra directories, but their CLAUDE.md files are **not loaded by default**. To enable:

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared-config
```

### Delivery Mechanism

CLAUDE.md content is delivered as a **user message after the system prompt**, not as part of the system prompt itself. This is an important architectural detail: instructions are advisory context, not hard enforcement. For system-prompt-level injection, use `--append-system-prompt` (must be passed every invocation).

---

## 3. Token Budgets and Instruction Limits

### The Fundamental Constraint

Claude's context window is finite and shared between:
- System prompt (~50 individual instructions built-in)
- CLAUDE.md files (all loaded files combined)
- Conversation history (messages, file reads, command outputs)
- Tool results and responses

### Practical Limits

| Metric | Value | Source |
|--------|-------|--------|
| Reliable instruction consistency | ~150-200 instructions total | HumanLayer research |
| System prompt instructions | ~50 instructions | Built into Claude Code |
| Remaining budget for user instructions | ~100-150 instructions | Derived |
| Recommended CLAUDE.md size | Under 200 lines per file | Official docs |
| Optimal production size | Under 60 lines | HumanLayer production example |

### Performance Degradation Model

```
Instruction Adherence vs. Count:

Frontier thinking models (Claude):
  ████████████████████████  (few instructions — high adherence)
  ███████████████████████   (moderate instructions — linear decay)
  ██████████████████████    (many instructions — gradual decline)

Smaller models:
  ████████████████████████  (few instructions — high adherence)
  ██████████████████        (moderate — exponential decay begins)
  ████████                  (many — severe degradation)
```

**Critical insight**: Degradation is **uniform across all instructions**, not just newer ones. Adding one low-value instruction degrades adherence to ALL existing instructions, including critical ones.

### Instruction Position Bias

LLMs favor instructions at the **peripheries** of the prompt (beginning and end) over middle sections. This means:
- Put your most critical rules at the top and bottom of CLAUDE.md
- Less critical guidance can go in the middle
- Structure with clear headers helps Claude scan and prioritize

---

## 4. Context Window Mechanics and Compaction

### How Context Fills

```
Session Start:
┌──────────────────────────────────────────────┐
│ System Prompt          (~50 instructions)     │
│ CLAUDE.md files        (loaded at start)      │
│ Auto memory MEMORY.md  (first 200 lines)      │
│ [Available context for conversation]          │
│                                               │
│                                               │
│                                               │
│                                               │
└──────────────────────────────────────────────┘

Mid-Session (context filling):
┌──────────────────────────────────────────────┐
│ System Prompt                                 │
│ CLAUDE.md files                               │
│ Auto memory                                   │
│ Message 1, File reads, Tool outputs...        │
│ Message 2, More file reads...                 │
│ Message 3, Command outputs...                 │
│ [Shrinking available space]                   │
└──────────────────────────────────────────────┘
```

### Auto-Compaction

When the context window approaches its limit, Claude Code **automatically compacts** the conversation history:
- Summarizes what matters most: code patterns, file states, key decisions
- Preserves important code and architectural decisions
- Frees space for continued work

### CLAUDE.md Fully Survives Compaction

This is a critical architectural guarantee: **CLAUDE.md is re-read from disk and re-injected fresh** after compaction. Instructions in CLAUDE.md are never lost to compaction. Instructions given only in conversation **will** be lost.

### Manual Compaction

- `/compact` — compact the entire conversation
- `/compact Focus on the API changes` — compact with guidance on what to preserve
- `Esc + Esc` or `/rewind` → "Summarize from here" — partial compaction from a checkpoint
- `/clear` — full context reset (recommended between unrelated tasks)

### Customizing Compaction Behavior

Add instructions to CLAUDE.md to control what survives:
```markdown
When compacting, always preserve the full list of modified files and any test commands.
```

---

## 5. The @imports System

### Syntax and Resolution

CLAUDE.md files can import additional files using `@path/to/file` syntax. Imports are **expanded and loaded into context at launch** alongside the parent CLAUDE.md.

```markdown
# In CLAUDE.md
See @README.md for project overview and @package.json for available commands.

# Additional Instructions
- Git workflow: @docs/git-instructions.md
- Personal overrides: @~/.claude/my-project-instructions.md
```

### Path Resolution Rules

| Path Type | Resolution |
|-----------|-----------|
| Relative paths | Resolved relative to the **file containing the import**, not the working directory |
| Absolute paths | Used as-is |
| Home directory (`~`) | Expanded to user's home directory |

### Recursive Import Limits

- Imported files **can recursively import other files**
- Maximum depth: **5 hops**
- This prevents infinite loops and excessive context consumption

```
CLAUDE.md
  └── @docs/setup.md           (depth 1)
       └── @../shared/base.md  (depth 2)
            └── @utils.md      (depth 3)
                 └── @core.md  (depth 4)
                      └── @x.md (depth 5 — maximum)
```

### Security: First-Use Approval

The first time Claude Code encounters external imports in a project, it shows an **approval dialog** listing the files. If declined, imports stay disabled and the dialog does not reappear. This prevents malicious repositories from silently loading arbitrary files.

### Use Case: Personal Preferences Without Polluting Shared Config

```markdown
# In shared CLAUDE.md (checked into git)
# Individual Preferences
- @~/.claude/my-project-instructions.md
```

The import reference is shared, but the actual file stays on each developer's machine.

---

## 6. .claude/rules/ with YAML Frontmatter Path-Scoping

### Directory Structure

```
your-project/
├── .claude/
│   ├── CLAUDE.md              # Main project instructions
│   └── rules/
│       ├── code-style.md      # Unconditional — loaded every session
│       ├── testing.md         # Unconditional — loaded every session
│       ├── api-design.md      # Path-scoped — loaded on demand
│       ├── security.md        # Path-scoped — loaded on demand
│       ├── frontend/
│       │   └── components.md  # Subdirectory organization supported
│       └── backend/
│           └── database.md    # Recursive .md discovery
```

### Unconditional Rules (No Frontmatter)

Rules without `paths` frontmatter are loaded at launch with the same priority as `.claude/CLAUDE.md`:

```markdown
# testing.md — no frontmatter, always loaded
- Run unit tests with `npm test`
- Integration tests require Docker: `docker compose up -d`
- Never mock the database in integration tests
```

### Path-Scoped Rules (With YAML Frontmatter)

Rules with a `paths` field only load when Claude works with matching files:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules
- All API endpoints must include input validation
- Use the standard error response format
- Include OpenAPI documentation comments
```

**Trigger mechanism**: Path-scoped rules load when Claude **reads files** matching the pattern, not on every tool use.

### Glob Pattern Reference

| Pattern | Matches |
|---------|---------|
| `**/*.ts` | All TypeScript files in any directory |
| `src/**/*` | All files under `src/` |
| `*.md` | Markdown files in the project root only |
| `src/components/*.tsx` | React components in a specific directory |
| `src/**/*.{ts,tsx}` | Multiple extensions via brace expansion |

### Multiple Patterns

```markdown
---
paths:
  - "src/**/*.{ts,tsx}"
  - "lib/**/*.ts"
  - "tests/**/*.test.ts"
---
```

### User-Level Rules

Personal rules in `~/.claude/rules/` apply to every project. They load **before** project rules, giving project rules higher priority:

```
~/.claude/rules/
├── preferences.md    # Personal coding preferences
└── workflows.md      # Preferred workflows
```

### Symlink Support

`.claude/rules/` supports symlinks for sharing rules across projects:

```bash
ln -s ~/shared-claude-rules .claude/rules/shared
ln -s ~/company-standards/security.md .claude/rules/security.md
```

Circular symlinks are detected and handled gracefully.

---

## 7. Progressive Disclosure Patterns

### The Problem

Loading all project documentation into every session wastes context tokens and degrades instruction adherence. Most sessions only need a subset of available knowledge.

### The Solution: Pointer Architecture

Instead of embedding full documentation in CLAUDE.md, use a **pointer strategy**:

```markdown
# CLAUDE.md — Progressive Disclosure Pattern

## Project Documentation
The following documents contain detailed information. Read them as needed
before starting work on related areas:

- @docs/building_the_project.md — Build system and compilation
- @docs/running_tests.md — Test frameworks and commands
- @docs/code_conventions.md — Style guide and patterns
- @docs/service_architecture.md — System design and service boundaries
- @docs/database_schema.md — Data model and migrations
- @docs/service_communication_patterns.md — APIs and messaging
```

### File:Line References Over Code Snippets

Include `file:line` references rather than code snippets in documentation:

```markdown
# Good — pointer remains authoritative
See src/auth/middleware.ts:45 for the token validation logic.

# Bad — copy becomes stale as code changes
The token validation works like this:
\`\`\`typescript
// Copied code that may be outdated
\`\`\`
```

### Three-Tier Disclosure Model

```
Tier 1: CLAUDE.md (Always Loaded)
  - Universal rules: build commands, critical conventions
  - Pointers to Tier 2 documents
  - < 200 lines, ideally < 60 lines

Tier 2: .claude/rules/ + @imports (Conditionally Loaded)
  - Path-scoped rules loaded when relevant files are accessed
  - Imported reference docs loaded at startup
  - Keeps Tier 1 lean

Tier 3: Skills + Subagent Docs (On-Demand)
  - .claude/skills/ — loaded only when invoked or deemed relevant
  - Subagent-specific instructions — isolated context
  - Never loaded unless explicitly needed
```

### Skills vs Rules

| Mechanism | Loading | Use For |
|-----------|---------|---------|
| CLAUDE.md | Every session | Universal instructions |
| .claude/rules/ (no paths) | Every session | Modular universal instructions |
| .claude/rules/ (with paths) | When matching files accessed | File-type-specific guidance |
| .claude/skills/ | On invocation or relevance match | Task-specific workflows |

---

## 8. Relationship Between CLAUDE.md and Auto Memory (MEMORY.md)

### Architectural Comparison

| Dimension | CLAUDE.md | Auto Memory (MEMORY.md) |
|-----------|-----------|------------------------|
| **Author** | Human | Claude |
| **Content** | Instructions and rules | Learnings and patterns |
| **Scope** | Project, user, or org | Per working tree (git repo) |
| **Loading** | Full file, every session | First 200 lines of MEMORY.md |
| **Persistence** | In source control | Machine-local |
| **Enforcement** | Advisory (context, not config) | Advisory (context, not config) |
| **Survives compaction** | Yes (re-read from disk) | Yes (re-read from disk) |

### Auto Memory Storage Architecture

```
~/.claude/projects/<project-path>/memory/
├── MEMORY.md              # Index file — first 200 lines loaded every session
├── debugging.md           # Topic file — loaded on demand
├── api-conventions.md     # Topic file — loaded on demand
└── ...                    # Additional topic files
```

**Project path derivation**: Based on the git repository, so all worktrees and subdirectories within the same repo share one auto memory directory. Outside git, the project root path is used.

### The 200-Line Gate

- `MEMORY.md`: Only the **first 200 lines** are loaded at session start
- `CLAUDE.md`: Loaded **in full** regardless of length
- Topic files (e.g., `debugging.md`): **Not loaded at startup** — Claude reads them on demand

This asymmetry is intentional: CLAUDE.md is human-curated and presumably concise; MEMORY.md can grow organically and needs a gate.

### Complementary Design

```
Human writes CLAUDE.md:                Claude writes MEMORY.md:
"Use ESM imports, not CommonJS"        "Build command: npm run build"
"Run tests before committing"          "Redis required for integration tests"
"API handlers in src/api/handlers/"    "User prefers single bundled PRs"
```

CLAUDE.md captures what Claude **should do**. Auto memory captures what Claude **has learned** from working with you.

### Custom Memory Location

```json
// User or local settings (NOT project settings for security)
{
  "autoMemoryDirectory": "~/my-custom-memory-dir"
}
```

Project settings (`./claude/settings.json`) cannot set this to prevent shared repos from redirecting memory writes to sensitive locations.

---

## 9. How Claude Filters Irrelevant Context

### The System Reminder Mechanism

Claude Code injects a critical system reminder alongside CLAUDE.md content:

> "IMPORTANT: this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task."

This causes Claude to **selectively ignore** instructions that aren't relevant to the current task. It's not a hard filter — it's a soft attention signal that helps Claude prioritize.

### Why Universal Applicability Matters

Because of this filtering mechanism, **every instruction in CLAUDE.md should be universally applicable**. Task-specific details (like database schema structure) that only matter for some sessions will:
1. Consume tokens every session
2. Be filtered as irrelevant in most sessions
3. Degrade performance on unrelated tasks through context pollution

### Context Pollution Effects

```
Clean context (relevant instructions only):
  Task performance: ████████████████████ HIGH

Polluted context (many irrelevant instructions):
  Task performance: ████████████████     DEGRADED
  (irrelevant context actively harms performance on unrelated tasks)
```

### Architectural Mitigations

1. **Path-scoped rules**: Only load when relevant files are accessed
2. **Skills**: Only load when invoked or deemed relevant
3. **Subdirectory CLAUDE.md**: Only load when working in that directory
4. **@imports**: Pull in context that's always relevant, use skills for conditional context
5. **`claudeMdExcludes`**: Skip irrelevant files in monorepos
6. **Auto-compaction**: Summarizes and discards irrelevant conversation history

---

## Appendix A: Complete Loading Sequence

```
Session Initialization:
  1. Load system prompt (~50 built-in instructions)
  2. Load managed policy CLAUDE.md (if exists, cannot be excluded)
  3. Load ~/.claude/CLAUDE.md (user level)
  4. Load ~/.claude/rules/*.md (user rules, no paths frontmatter)
  5. Walk UP from cwd, loading each CLAUDE.md found
  6. Load ./.claude/CLAUDE.md (project level)
  7. Load ./.claude/rules/*.md (unconditional project rules)
  8. Expand all @imports recursively (max depth 5)
  9. Load MEMORY.md (first 200 lines from auto memory)
  10. Inject system reminder about relevance filtering
  11. Begin conversation

During Session:
  - Subdirectory CLAUDE.md: loaded when Claude reads files there
  - Path-scoped rules: loaded when Claude reads matching files
  - Skills: loaded when invoked or deemed relevant
  - Topic memory files: loaded on demand by Claude
  - Auto-compaction: triggered when context approaches limits
```

## Appendix B: Decision Matrix — Where to Put Instructions

| Instruction Type | Location | Why |
|-----------------|----------|-----|
| Company security policy | Managed policy CLAUDE.md | Enforced for all users, cannot be excluded |
| Personal code style | ~/.claude/CLAUDE.md | Applies to all your projects |
| Project build commands | ./CLAUDE.md | Shared with team, always relevant |
| TypeScript-specific rules | .claude/rules/typescript.md with `paths: ["**/*.ts"]` | Only loaded when working with TS files |
| Migration workflow | .claude/skills/migrate/SKILL.md | Only loaded when explicitly invoked |
| "User prefers terse output" | Auto memory (MEMORY.md) | Claude learns and remembers this |
| Detailed API documentation | External file, referenced via @import or pointer | Too large for CLAUDE.md directly |

## Appendix C: Anti-Patterns

| Anti-Pattern | Problem | Solution |
|-------------|---------|----------|
| CLAUDE.md > 200 lines | Instruction adherence degrades | Split into rules/ and @imports |
| Code snippets in CLAUDE.md | Become stale, waste tokens | Use `file:line` pointers |
| Linting rules in CLAUDE.md | Non-deterministic enforcement | Use linters + hooks instead |
| Auto-generated CLAUDE.md | Generic, low-signal content | Hand-craft for your project |
| Task-specific instructions | Irrelevant most sessions, pollute context | Use skills or path-scoped rules |
| Contradictory rules across files | Claude picks arbitrarily | Audit periodically, remove conflicts |
| Relying on conversation for persistence | Lost on compaction or new session | Put it in CLAUDE.md or auto memory |
