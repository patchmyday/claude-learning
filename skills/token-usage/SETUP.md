# Token Usage Skill - Setup & Recovery Guide

## What's Installed

### 1. Skill: `~/.claude/skills/token-usage/`
```
token-usage/
├── SKILL.md              # Skill instructions (triggers on "token usage", "cost", etc.)
├── scripts/
│   ├── analyze_usage.py   # JSONL parser + cost calculator
│   ├── run_tests.py       # 44-test eval suite
│   └── post_tool_hook.py  # PostToolUse hook (terminal display + systemMessage)
├── references/
│   ├── schemas.md         # JSON schemas for optimizer integration
│   ├── pricing.json       # Model pricing (Opus/Sonnet/Haiku)
│   └── agent-orchestration.md  # Subagents vs Teams decision guide
└── tests/
    └── evals.json         # 10 eval cases + 20 trigger queries
```

### 2. Hook: `~/.claude/settings.json`
```json
"hooks": {
  "PostToolUse": [
    {
      "type": "command",
      "command": "python3 ~/.claude/skills/token-usage/scripts/post_tool_hook.py"
    }
  ]
}
```

### 3. CLAUDE.md: `/Users/jasonzhang/Documents/cyber/agents/CLAUDE.md`
Agent orchestration guidelines (subagents vs teams, model routing).

### 4. Source project: `/Users/jasonzhang/Documents/cyber/agents/token-usage-skill/`
Full source with research/, tests/, and dev layout.

---

## How to Reinstall from Scratch

### Step 1: Deploy skill
```bash
mkdir -p ~/.claude/skills/token-usage
cp -r /Users/jasonzhang/Documents/cyber/agents/token-usage-skill/skill/SKILL.md ~/.claude/skills/token-usage/SKILL.md
cp -r /Users/jasonzhang/Documents/cyber/agents/token-usage-skill/references ~/.claude/skills/token-usage/references
cp -r /Users/jasonzhang/Documents/cyber/agents/token-usage-skill/scripts ~/.claude/skills/token-usage/scripts
cp -r /Users/jasonzhang/Documents/cyber/agents/token-usage-skill/tests ~/.claude/skills/token-usage/tests
chmod +x ~/.claude/skills/token-usage/scripts/*.py
```

### Step 2: Add hook to settings.json
Add the `"hooks"` block shown above into `~/.claude/settings.json`.
Make sure it's valid JSON (use `python3 -c "import json; json.load(open('$HOME/.claude/settings.json'))"` to validate).

### Step 3: Verify
```bash
# Run tests (should be 44/44)
cd ~/.claude/skills/token-usage && python3 scripts/run_tests.py --mode all

# Test hook (should show colored line + JSON)
echo '{"tool_name": "Agent"}' | python3 ~/.claude/skills/token-usage/scripts/post_tool_hook.py

# Analyze a session
python3 ~/.claude/skills/token-usage/scripts/analyze_usage.py --latest
```

---

## How the Hook Works

**Fires:** After every tool call (PostToolUse event)
**Input:** JSON on stdin with `tool_name` field
**Output:**
- stderr: colored terminal line (user sees this)
- stdout: JSON `{"systemMessage": "..."}` (Claude sees this)

**Display format:**
```
╭─ 💰 $12.39 │ 13,538 tok │ ctx ██████░░░░░░░░░░░░░░ 30% │ cache:88% │ Bash
```

**Colors:**
- Cost: green (<$5), yellow (<$20), red (>=$20)
- Context bar: green (<40%), yellow (<70%), red (>=70%)
- Cache warning: magenta (when >40% of total cost)

**Show logic:**
- Always shows for: Agent, WebFetch, WebSearch, TeamCreate, SendMessage
- Shows for other tools only when session cost > $0.50
- Runs in ~78ms (well under 10s hook timeout)

**Config (edit in post_tool_hook.py):**
- `ALWAYS_SHOW_TOOLS`: set of tools that always trigger display
- `COST_THRESHOLD_FOR_OTHER_TOOLS`: minimum session cost to show for other tools
- `CONTEXT_WARNING_PCT`: context % threshold for ⚠ warning
- `TAIL_LINES`: how many JSONL lines to parse (more = slower but more accurate)

---

## How the Analyzer Works

```bash
# Analyze most recent session
python3 scripts/analyze_usage.py --latest

# Analyze specific session
python3 scripts/analyze_usage.py --session <uuid> --project /path/to/project

# JSON export
python3 scripts/analyze_usage.py --latest --format json --output report.json
```

**Data source:** `~/.claude/projects/<encoded-path>/<session-id>.jsonl`
**Subagent data:** `~/.claude/projects/<encoded-path>/<session-id>/subagents/*.jsonl`
**Path encoding:** `/Users/foo/bar` becomes `-Users-foo-bar`

---

## How to Disable

### Remove hook only (keep skill)
Remove the `"hooks"` block from `~/.claude/settings.json`

### Remove everything
```bash
rm -rf ~/.claude/skills/token-usage
# Then remove "hooks" block from ~/.claude/settings.json
```

---

## Pricing (as of 2025-Q4)

| Model | Input $/1M | Output $/1M | Cache Write $/1M | Cache Read $/1M |
|-------|-----------|-------------|-------------------|-----------------|
| Opus 4.6 | $15.00 | $75.00 | $18.75 | $1.50 |
| Sonnet 4.6 | $3.00 | $15.00 | $3.75 | $0.30 |
| Haiku 4.5 | $0.80 | $4.00 | $1.00 | $0.08 |

**Key insight:** Cache WRITE ($18.75) is more expensive than regular input ($15.00).
Each subagent/new session pays full cache write cost for system prompt + tools.
