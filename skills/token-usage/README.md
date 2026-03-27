# Token Usage Skill

A Claude Code skill that analyzes and reports token consumption, cost, and efficiency for the current session.

## Project Structure

```
token-usage-skill/
├── skill/
│   └── SKILL.md              # The skill definition (deploy this)
├── scripts/
│   ├── analyze_usage.py       # JSONL log parser and report generator
│   └── run_tests.py           # Test suite runner
├── tests/
│   └── evals.json             # Evaluation suite (10 evals + 20 trigger queries)
├── references/
│   ├── schemas.md             # JSON schemas for all data formats
│   └── pricing.json           # Model pricing reference data
├── research/
│   ├── online-research.md     # Survey of existing tools
│   ├── local-skill-analysis.md # Analysis of skill patterns
│   ├── testing-strategy.md    # Testing methodology
│   └── optimizer-integration.md # Future optimizer architecture
└── README.md
```

## Quick Start

### Run Tests
```bash
python scripts/run_tests.py --mode all
```

### Analyze a Session
```bash
python scripts/analyze_usage.py --latest                    # Most recent session
python scripts/analyze_usage.py --latest --format json      # JSON output
python scripts/analyze_usage.py --session <id> --output report.json
```

### Deploy the Skill
Copy `skill/SKILL.md` to your Claude Code skills directory.

## Test Results

**44/44 tests passing** across 4 test categories:
- Trigger tests (20/20): Keyword matching for should-trigger and should-not-trigger queries
- Accuracy tests (6/6): Pricing data, analyzer script, schema documentation
- Cost calculation tests (5/5): Exact cost verification against known values
- Quality tests (13/13): Eval coverage, assertion density, trigger balance

## Features

- Session token breakdown (input, output, cache read, cache write)
- Cost calculation with current Anthropic pricing
- Per-tool usage analysis
- Efficiency indicators (context utilization, cache hit rate, tool efficiency)
- Optimization suggestions
- JSON export for tracking over time
- Model comparison (what-if cost with different models)

## Integration with Future Optimizer

This skill produces structured data (see `references/schemas.md`) designed to be consumed by a future token-optimizer skill. The `patterns` and `optimization_potential` blocks in the output schema are extension points for optimization intelligence.
