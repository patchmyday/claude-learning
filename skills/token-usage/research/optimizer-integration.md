# Token Optimizer Integration Architecture

## Vision
The token-usage skill is the **data layer** -- it tracks and reports. A future token-optimizer skill is the **intelligence layer** -- it reads usage data and recommends optimizations.

## Data Exchange Pattern
**File-based** (primary): Write JSON to `~/.claude/token-usage/` per session.
- Skills are SKILL.md instruction bundles, not running daemons
- File convention is the only viable inter-skill communication mechanism
- Follows the skill-creator's multi-file pipeline precedent

## Schema Design
See `references/schemas.md` for the full session-usage.json schema.

Key design decisions:
- `summary` block mirrors skill-creator's `timing.json` for benchmark compatibility
- `turns` array provides per-message granularity for optimizer analysis
- `patterns` block is a pre-computed analysis section (extensible)
- `optimization_potential` block provides rough savings estimates

## Future Optimizer Features

### Tier 1 - Analysis
- Conversation efficiency scoring
- Cost projection (daily/weekly/monthly)
- Tool call analysis (disproportionate token consumers)

### Tier 2 - Recommendations
- Model downgrade suggestions for simple sub-tasks
- File read optimization (use offset/limit)
- Skill loading analysis (loaded but unused)
- Batch opportunity detection (50% savings)

### Tier 3 - Automation
- Effort parameter tuning (low/medium/high/max)
- Context window budgeting with alerts
- Prompt template optimization via caching

## Token Optimization Techniques
1. Programmatic tool calling (keep intermediate results out of context)
2. Tool search (dynamic discovery vs. loading all definitions)
3. Progressive disclosure (3-level skill loading)
4. Server-side compaction (150K trigger threshold)
5. Smart model selection across tiers
6. Batches API (50% cost reduction for async work)
