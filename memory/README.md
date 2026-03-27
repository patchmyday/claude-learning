# claude-memory

Grep-based selective memory retrieval for Claude Code. Instead of loading all memories into every conversation, this system retrieves only relevant memories using keyword matching — zero LLM tokens for retrieval.

## How It Works

```
User prompt → [UserPromptSubmit hook] → retrieve.py greps INDEX.tsv
                                              ↓
                                      Loads top matching memory files
                                              ↓
                                      Injects as systemMessage
```

**Store**: User says "remember X" → SKILL.md triggers → `store_memory.py` writes entry + updates index.

**Retrieve**: On every prompt, `retrieve.py` extracts keywords, greps `INDEX.tsv`, loads top 3 matching files, injects as context. Pure pattern matching, <50ms.

## Install

### 1. Copy skill and hooks

```bash
# Copy skill
cp -r skills/memory ~/.claude/skills/memory

# Copy hook
cp hooks/retrieve.py ~/.claude/hooks/retrieve.py

# Copy scripts
cp -r scripts ~/.claude/memory-scripts
```

### 2. Register the hook

Add to `~/.claude/settings.json` under `"hooks"`:

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "python3 ~/.claude/hooks/retrieve.py",
        "timeout": 5
      }]
    }]
  }
}
```

### 3. Create memory directory

```bash
mkdir -p ~/.claude/memory/entries ~/.claude/memory/.meta
```

## Usage

### Storing memories

Tell Claude: "Remember that we use FastAPI for all backend services"

Or use `/remember` followed by what to store.

### Searching (debug)

```bash
python3 scripts/search_memories.py "WAF tuning"
```

### Rebuilding the index

If INDEX.tsv gets corrupted:

```bash
python3 scripts/rebuild_index.py
```

## Eval Harness

Measure retrieval quality:

```bash
# Full report
python3 evals/run_eval.py

# Verbose (per-query details)
python3 evals/run_eval.py --verbose

# Single metric for autoresearch
python3 evals/run_eval.py --metric cache_hit_rate
```

## Architecture

```
~/.claude/memory/
├── INDEX.tsv          # keyword → filename mapping (grep target)
├── entries/           # memory files with YAML frontmatter
│   ├── 2026-03-21_waf-tuning.md
│   └── ...
└── .meta/
    └── stats.json     # hit/miss tracking
```

## Optimizing with Autoresearch

The eval harness outputs a single metric (`cache_hit_rate`) suitable for autoresearch optimization. The autoresearch loop can tune:

- Stopword list in `retrieve.py`
- Keyword match threshold (`MIN_KEYWORD_MATCHES`)
- Scoring weights
- Stemming rules
- Number of files to load (`MAX_FILES`)
- Content truncation limits

```bash
# Autoresearch verify command
python3 evals/run_eval.py --metric cache_hit_rate
# Outputs: 0.5833
```
