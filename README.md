# Claude Learning

Personal learning journal documenting my journey with Claude Code — skills, memory systems, MCP servers, agent orchestration, and more.

## Topics

### CLAUDE.md
Research and guides on writing effective CLAUDE.md files — the persistent instruction system for Claude Code.
- [Definitive Guide](claude-md/final_claude_md_guide.md) — Synthesized from 15+ sources
- [Technical Architecture](claude-md/technical_architecture.md) — File hierarchy, precedence, token budget
- [Research Findings](claude-md/research_findings.md) — Best practices from official docs and community
- [Devil's Advocate Analysis](claude-md/devils_advocate_analysis.md) — Challenging conventional wisdom
- [Visual Guide](claude-md/claude_md_visual_guide.html) — Interactive visual reference

### Skills
Building custom Claude Code skills — from concept to deployment.
- [Official Skills Repo](https://github.com/anthropics/claude-code-skills) — Anthropic's reference skills
- Token Usage Skill — custom skill with hooks, evals, and research
- Investing Coach — domain-specific skill project

### Memory Systems
Grep-based selective memory retrieval for Claude Code — zero LLM tokens for retrieval.
- Custom retrieve hook using keyword matching
- Eval results: 58% to 93% retrieval accuracy

### MCP Servers
Model Context Protocol server development.
- MCP Security Proxy — proxy with dashboard UI

### Security
Building security knowledge through open source contribution.
- [Open Source Contribution Roadmap](security/open-source-contribution-roadmap.md) — curated projects, tiered by fit, with a contribution plan and log

### Agent Orchestration
Patterns for coordinating multiple Claude agents.
- Subagents vs Agent Teams decision framework
- Model routing (Haiku/Sonnet/Opus) by task complexity
