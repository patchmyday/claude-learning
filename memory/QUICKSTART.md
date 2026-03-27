# Quick Start Guide

Get selective memory retrieval running in 3 steps.

## 1. Install

```bash
# Clone or copy the repo
MEMORY_PLUGIN="$HOME/.claude/memory-plugin"
cp -r /path/to/claude-memory "$MEMORY_PLUGIN"

# Install the skill
cp -r "$MEMORY_PLUGIN/skills/memory" "$HOME/.claude/skills/memory"

# Create memory storage
mkdir -p ~/.claude/memory/entries ~/.claude/memory/.meta
```

## 2. Register the Hook

Open `~/.claude/settings.json` and add `UserPromptSubmit` to your hooks:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.claude/memory-plugin/hooks/retrieve.py",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

> If you already have hooks, merge this into the existing `"hooks"` object.

Restart Claude Code or run `/hooks` to reload.

## 3. Use It

**Store a memory:**
```
You: Remember that we use PostgreSQL 15 with Alembic for migrations
```
Claude calls `store_memory.py` → writes entry file + updates index.

**Retrieval is automatic.** Next session, when you type:
```
You: How do database migrations work?
```
The hook greps the index, finds the match, and injects it as context — before Claude even sees your message. Zero extra tokens.

## Commands

| What | How |
|------|-----|
| Store a memory | Say "remember ...", "save this", or `/remember` |
| Search manually | `python3 ~/.claude/memory-plugin/scripts/search_memories.py "your query"` |
| Rebuild index | `python3 ~/.claude/memory-plugin/scripts/rebuild_index.py` |
| Run eval suite | `python3 ~/.claude/memory-plugin/evals/run_eval.py` |
| Get single metric | `python3 ~/.claude/memory-plugin/evals/run_eval.py --metric cache_hit_rate` |

## How It Works

```
You type a message
       ↓
retrieve.py runs (<50ms)
       ↓
Extracts keywords from your prompt
       ↓
Greps ~/.claude/memory/INDEX.tsv
       ↓
No matches? → {} (nothing injected, zero cost)
Matches?    → Loads top 3 files, injects as [Memory] context
       ↓
Claude sees your message + relevant memories
```

**INDEX.tsv** is a flat file — one row per keyword:
```
postgres    2026-03-08_postgres.md    0.9    project
alembic     2026-03-08_postgres.md    0.9    project
migration   2026-03-08_postgres.md    0.9    project
```

**Memory files** are markdown with YAML frontmatter:
```markdown
---
type: project
keywords: [postgres, database, alembic, migration]
confidence: 0.9
---

Database is PostgreSQL 15. Migrations managed with Alembic.
```

## Tips

- **Keywords matter most.** They're the retrieval keys. Use specific, searchable terms.
- **3-8 keywords** per memory. Too few = missed matches. Too many = noise.
- **Compound terms** use hyphens: `rate-limiting`, `false-positive`, `ci-cd`.
- **Confidence** signals importance: 0.9+ for facts, 0.7 for inferred, 0.5 for uncertain.
- **This is additive** — your existing MEMORY.md still works alongside it.

## Troubleshooting

**Hook not firing?**
- Check `~/.claude/settings.json` is valid JSON: `jq . ~/.claude/settings.json`
- Restart Claude Code or run `/hooks` to reload config

**No matches returned?**
- Debug with: `python3 scripts/search_memories.py "your query"`
- Check if INDEX.tsv exists: `cat ~/.claude/memory/INDEX.tsv`
- Rebuild if corrupted: `python3 scripts/rebuild_index.py`

**Wrong matches?**
- Run eval: `python3 evals/run_eval.py --verbose`
- Check which keywords are extracting: use `search_memories.py`
