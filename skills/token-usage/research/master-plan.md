# Master Plan: Intelligent Token Optimization System

## Research Team Synthesis (Mar 20, 2026)

### Critical Findings

**What's feasible NOW:**
- Persistent data across sessions (SQLite, JSON files at ~/.claude/)
- Hooks to intercept tool use (PreToolUse, PostToolUse, UserPromptSubmit, Stop)
- JSONL parsing for rich token/cost analysis (already built)
- Multi-agent coordination via teams/tasks/SendMessage
- Custom agent types via .claude/agents/

**What's NOT feasible yet:**
- Model routing for subagents (no `model` param exposed in Agent tool API)
- Direct skill-to-skill invocation
- Local embeddings (broken due to Rosetta/arm64 mismatch -- fixable)

**What exists externally:**
- CASS (Coding Agent Session Search) -- hybrid BM25+semantic search over session history
- MemX -- local-first memory with 91.3% Hit@1 in sub-90ms
- RouteLLM -- 85% cost reduction while maintaining 95% quality
- Karpathy's autoresearch -- the "Karpathy Loop" pattern for self-improvement

---

## Architecture: Three-Layer Token Optimization System

```
┌─────────────────────────────────────────────────────┐
│  Layer 3: SELF-IMPROVING OPTIMIZER                  │
│  (Karpathy Loop: measure → hypothesize → test)      │
│  Continuously improves Layer 1 & 2 strategies        │
├─────────────────────────────────────────────────────┤
│  Layer 2: SMART ROUTING & CACHING                   │
│  ┌──────────────┐  ┌─────────────────────────────┐  │
│  │ Model Router  │  │ Semantic Cache               │ │
│  │ Haiku/Sonnet/ │  │ Exact→Semantic→Local→Web     │ │
│  │ Opus selector │  │ sqlite-vec + embeddings      │ │
│  └──────────────┘  └─────────────────────────────┘  │
├─────────────────────────────────────────────────────┤
│  Layer 1: USAGE TRACKING & ANALYSIS                 │
│  (Already built: analyze_usage.py + SKILL.md)        │
│  JSONL parsing, cost calc, subagent tracking         │
└─────────────────────────────────────────────────────┘
```

---

## Phase 1: Fix Foundation (Week 1)
**Goal:** Make Layer 1 production-ready, fix local compute

### 1a. Fix Python Architecture Mismatch
- Create dedicated conda env with arm64 Python on M1 Pro
- Install: sentence-transformers, sqlite-vec, numpy
- Verify all-MiniLM-L6-v2 runs locally (~80MB, 384 dims)

### 1b. Enhance Token Analyzer
- Add daily/weekly aggregate reports
- Add cross-project totals
- Add cache write vs read cost breakdown (the #1 insight from our analysis)
- Track context window utilization percentage per turn

---

## Phase 2: Semantic Cache & Tiered Search (Weeks 2-3)
**Goal:** Stop redoing research that's been done before

### Architecture
```
Query → [Exact hash match?] → cached result
  ↓ no
[Semantic match? cosine > 0.90] → cached result
  ↓ no
[Local knowledge? session history search] → relevant context
  ↓ insufficient
[Fresh web search / tool calls] → cache result for future
```

### Implementation
- **Storage:** Single SQLite DB at `~/.claude/research-cache.db`
  - Table: queries (hash, embedding, query_text, result, timestamp, ttl)
  - Table: session_chunks (session_id, chunk_text, embedding, tool_name, timestamp)
  - Use sqlite-vec extension for KNN search

- **Embedding:** all-MiniLM-L6-v2 via sentence-transformers (local, no API)
  - Embed all web search results, tool outputs, research summaries
  - Index Claude Code JSONL session data (extract tool results, chunk, embed)

- **Cache Policy:**
  - Web search results: 72h TTL
  - Local file analysis: content-hash invalidation (re-cache if file changed)
  - API docs / stable knowledge: no TTL
  - LFU eviction (proven better than LRU for semantic caching)

- **Integration Point:** PreToolUse hook
  - Before WebSearch/WebFetch: check cache first
  - Inject cached results as systemMessage if found
  - Log cache hits/misses for Layer 3 analysis

---

## Phase 3: Smart Model Routing (Weeks 3-4)
**Goal:** Use the cheapest model that can do each task well

### The Problem
Currently ALL agents run on Opus ($15/$75 per 1M tokens).
Yesterday's 8 research sessions cost $38.62 -- most was web search
that Sonnet ($3/$15) or even Haiku ($0.80/$4) could handle.

### Workaround for Missing API Support
Since Claude Code doesn't expose `model` in the Agent tool API:

**Option A: Custom Agent Definitions (`.claude/agents/`)**
```yaml
# .claude/agents/researcher.md
---
model: sonnet
tools: WebSearch, WebFetch, Read, Grep, Glob
---
Use this agent for web research, document summarization,
and information gathering tasks.
```

```yaml
# .claude/agents/explorer.md
---
model: haiku
tools: Read, Grep, Glob
---
Use this agent for codebase exploration, file search,
and simple classification tasks.
```

```yaml
# .claude/agents/analyzer.md
---
model: opus
tools: [all]
---
Use this agent for complex analysis, architectural decisions,
and final synthesis requiring deep reasoning.
```

**Option B: CLI Subprocess with Model Flag**
```bash
# For batch/offline analysis
claude -p "summarize these findings" --model claude-haiku-4-5 < input.txt
```
Loses agent tool access but works for text-in/text-out tasks.

**Option C: Orchestrator Pattern**
Main session (Opus) acts as orchestrator, spawning typed subagents
that have model hints in their definitions. The orchestrator only does
planning and synthesis; all execution is delegated.

### Routing Rules
| Task Type | Model | Effort | Est. Savings vs All-Opus |
|-----------|-------|--------|--------------------------|
| File search, classification | Haiku | low | 94% |
| Web research, summarization | Sonnet | medium | 80% |
| Code implementation | Sonnet | medium | 80% |
| Architecture, synthesis | Opus | high | 0% (baseline) |
| Orchestration/delegation | Sonnet | medium | 80% |

**Projected daily savings:** $38.62 → ~$12-15 (60-70% reduction)

---

## Phase 4: Self-Improving Optimization (Weeks 4-6)
**Goal:** The system learns and improves its own strategies

### The Karpathy Loop Applied to Token Optimization
```
┌──────────────────────────────────────────┐
│ 1. MEASURE: Run token analyzer           │
│    → identify top cost drivers           │
│    → compute efficiency metrics          │
├──────────────────────────────────────────┤
│ 2. HYPOTHESIZE: Propose optimization     │
│    "If we cache WebSearch results for    │
│     this query pattern, save ~$X/day"    │
├──────────────────────────────────────────┤
│ 3. TEST: Apply optimization, measure     │
│    → A/B compare with/without change     │
│    → use held-out test set               │
├──────────────────────────────────────────┤
│ 4. ADOPT or REVERT                       │
│    → keep if improvement > threshold     │
│    → revert if regression detected       │
└──────────────────────────────────────────┘
        ↻ repeat every N sessions
```

### Concrete Self-Improvement Targets
1. **Cache threshold tuning:** Start at cosine > 0.90, auto-adjust based on hit rate vs. false-positive rate
2. **Routing rules refinement:** Track which model succeeded/failed per task type, adjust routing table
3. **Skill description optimization:** Run existing run_loop.py on the token-usage skill periodically
4. **Research depth calibration:** Learn when to stop searching (diminishing returns detection)

### Safety Guardrails
- Train/test split for all auto-optimization (40% holdout)
- Version every config change in git
- Maximum 1 self-modification per day
- Human approval required for structural changes
- Regression test suite must pass before any change is accepted
- Rollback if any metric degrades by > 5%

---

## Implementation Priority

| Priority | Item | Impact | Effort |
|----------|------|--------|--------|
| P0 | Fix arm64 Python env | Unblocks Phase 2-4 | 1 hour |
| P0 | Custom agent defs for model routing | 60-70% cost savings | 2 hours |
| P1 | SQLite research cache | Eliminate redundant searches | 1-2 days |
| P1 | PreToolUse hook for cache | Automatic cache integration | 1 day |
| P2 | Session history indexer | Search past research | 2-3 days |
| P2 | Daily usage dashboard | Visibility into costs | 1 day |
| P3 | Self-improvement loop | Continuous optimization | 1 week |
| P3 | Confidence-based cascading | Quality-aware routing | 1 week |

---

## Key References

### Must-Read
- [Karpathy's autoresearch](https://github.com/karpathy/autoresearch) -- the template for self-improvement loops
- [RouteLLM](https://github.com/lm-sys/RouteLLM) -- learned model routing (85% cost reduction)
- [sqlite-vec](https://github.com/asg017/sqlite-vec) -- zero-dep local vector search
- [CASS](https://github.com/Dicklesworthstone/coding_agent_session_search) -- session search reference impl

### For Deep Dives
- [Voyager](https://voyager.minedojo.org/) -- self-improving skill library pattern
- [MemX](https://arxiv.org/abs/2603.16171) -- local-first memory, 91.3% Hit@1
- [DSPy](https://github.com/stanfordnlp/dspy) -- prompt auto-optimization
- [TextGrad](https://github.com/zou-group/textgrad) -- LLM feedback as gradients
- [CascadeFlow](https://github.com/lemony-ai/cascadeflow) -- confidence-based model cascading
