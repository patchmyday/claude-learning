# Testing Strategy for Token Usage Skill

## Test Framework
Uses the skill-creator's eval infrastructure adapted for token-usage-specific needs.

## Three Test Modes

### 1. Trigger Tests (20 queries)
- 10 should-trigger queries (token usage, cost, budget, context window)
- 10 should-not-trigger queries (coding tasks, general knowledge, pricing)
- Tests keyword matching between queries and skill description
- Goal: maximize triggering precision

### 2. Accuracy Tests
- Validates pricing.json exists with all required fields
- Verifies cost calculation function against known values
- Tests: 1M input on Opus = $15.00, 1M output on Opus = $75.00, mixed Sonnet usage, zero tokens, unknown model
- All calculations must match to <0.1% tolerance

### 3. Quality Tests
- Verifies eval coverage (>= 8 test cases across core/optimization/edge-case categories)
- Checks assertion density (>= 2 per eval case)
- Validates trigger eval balance (>= 8 each for should/should-not)

## A/B Testing Strategy
- Use skill-creator's blind comparator (agents/comparator.md) for version comparison
- Rubric-based scoring: content + structure, 1-5 per criterion, scaled to 1-10
- Minimum 30 paired observations for statistical significance
- Wilcoxon signed-rank test for non-parametric comparison

## Edge Cases Covered
- Minimal (1-turn) conversations
- Tool-heavy sessions (20+ tool calls)
- Multi-modal inputs (images, PDFs)
- Cache-heavy sessions
- Model switches mid-conversation
- Near context limit (190K+ tokens)

## Running Tests
```bash
python scripts/run_tests.py --mode all      # Run everything
python scripts/run_tests.py --mode trigger   # Trigger tests only
python scripts/run_tests.py --mode accuracy  # Accuracy tests only
python scripts/run_tests.py --mode quality   # Quality tests only
python scripts/run_tests.py --output results.json  # Export results
```

## Current Status: 44/44 tests passing
