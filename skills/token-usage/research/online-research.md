# Online Research: Existing Token Usage Tools

## Summary
No existing token-usage skill exists in the Anthropic skills repository. Multiple community tools exist but none as native Claude Code skills.

## Key Existing Tools

### 1. ccusage (Primary Community Tool)
- **URL**: github.com/ryoppippi/ccusage
- **Approach**: Reads Claude Code's local JSONL conversation files
- **Features**: Daily/monthly/session reports, cache tracking, MCP integration
- **Limitation**: Only reads local files, retrospective only

### 2. claude-cost-tracker (Arkya-AI)
- **URL**: github.com/Arkya-AI/claude-cost-tracker
- **Approach**: Uses Claude Code hooks system for real-time tracking
- **Features**: Auto-appends cost to every response, MCP server
- **Limitation**: Python dependency, manual setup

### 3. AI Observer
- **URL**: github.com/tobilg/ai-observer
- **Approach**: Self-hosted binary with OpenTelemetry support
- **Features**: WebSocket dashboard, DuckDB queries, multi-CLI support
- **Limitation**: Separate process required

### 4. MCP Market Skills
- Token Usage Tracker Skill (mcpmarket.com)
- MCP Token Efficiency Skill
- Claude Skill Optimizer

### 5. Enterprise Integrations
- Anthropic Admin API, Grafana, Datadog, Honeycomb, SigNoz

## Gap Analysis
- No native skill in the Anthropic skills collection
- Most tools require separate installation/processes
- No comprehensive in-session tracking + analysis + optimization readiness
- Real-time budget enforcement within a skill is rare

## Architecture Patterns
1. **JSONL File Readers** (ccusage): Parse local logs, simplest approach
2. **Hooks-based** (claude-cost-tracker): Real-time via Claude Code hooks
3. **Proxy/Gateway** (Helicone): Route API traffic through intermediary
4. **OpenTelemetry** (AI Observer): Standard traces/metrics
