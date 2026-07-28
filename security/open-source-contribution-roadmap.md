# Open Source Security Contribution Roadmap

A curated shortlist of open source security projects worth contributing to long-term —
picked to match my background (TypeScript/Python, Claude Code + MCP ecosystem, built an
MCP Security Proxy) and the goal of building security knowledge and confidence gradually.

*Researched July 2026.*

## How this list was chosen

Three filters, in order of importance:

1. **Learning per contribution** — does fixing an issue teach you actual security
   concepts, not just the project's plumbing?
2. **Low barrier to a first merged PR** — active `good first issue` labels, responsive
   maintainers, contributions that don't require mastering a huge codebase first.
3. **Long-term runway** — the project is growing, so there will still be meaningful
   work (and career value) in it 2–3 years from now.

---

## Tier 1 — Best fit: AI/LLM security (your unfair advantage)

You already work daily with Claude Code, MCP servers, agents, and evals — and you built
an MCP Security Proxy. That's *exactly* the domain knowledge these projects need. The
field is young (most projects are under 3 years old), so the gap between "newcomer" and
"recognized contributor" is months, not years.

### [promptfoo](https://github.com/promptfoo/promptfoo) — LLM red teaming & evals
- **Language:** TypeScript
- **What it is:** Red teaming and evaluation framework for LLM apps; also scans ML
  models for malicious code.
- **Why it fits:** It's TypeScript, it's evals (you've already built eval harnesses for
  your skills and memory system), and red-team plugins map directly onto the prompt
  injection / jailbreak knowledge you're building.
- **First contributions:** new red-team attack strategies, provider integrations,
  documentation for eval patterns.

### [garak](https://github.com/NVIDIA/garak) — LLM vulnerability scanner (NVIDIA)
- **Language:** Python
- **What it is:** Probes LLMs for prompt injection, jailbreaks, data leakage, toxicity,
  hallucination. Think "nmap for LLMs."
- **Why it fits:** Plugin architecture — a new probe or detector is a small,
  self-contained Python file. Each probe you write teaches you one attack class deeply.
  Maintains a public [PROJECTS.md](https://github.com/NVIDIA/garak/blob/main/PROJECTS.md)
  of wanted work.

### MCP security tooling (mcp-scan, MCP proxies, agent security scanners)
- **What it is:** Scanners and proxies for Model Context Protocol servers — tool
  poisoning, prompt injection via tool descriptions, permission escalation.
- **Why it fits:** You already built one. This niche is so new that your proxy project
  could itself become the contribution — or you contribute detection rules and docs to
  existing scanners. Very few people have hands-on MCP security experience; you do.

---

## Tier 2 — Classic on-ramps (learn real vulnerabilities, low barrier)

### [nuclei-templates](https://github.com/projectdiscovery/nuclei-templates) — ProjectDiscovery
- **Language:** YAML (no programming required to start)
- **What it is:** 9,000+ community templates that power the Nuclei vulnerability
  scanner. 800+ contributors.
- **Why it's great for learning:** Writing one template = deeply understanding one real
  CVE or misconfiguration. [Nuclei Templates Labs](https://github.com/projectdiscovery/nuclei-templates-labs)
  gives you vulnerable environments to test against, so every contribution is
  hands-on practice.
- **Long-term value:** Nuclei template authors are visible in the bug bounty and
  pentesting community; it's a recognized credential.

### [OWASP Juice Shop](https://github.com/juice-shop/juice-shop)
- **Language:** TypeScript (Node/Angular) — your stack
- **What it is:** The most modern deliberately-vulnerable web app; covers the entire
  OWASP Top 10.
- **Why it's great for learning:** You learn vulnerabilities from the *builder's* side —
  contributing means implementing intentionally-broken features and the challenges that
  teach them. Explicit `good first issue` labels and a written
  [contribution guide](https://pwning.owasp-juice.shop/companion-guide/latest/part3/contribution.html).
  OWASP projects also participate in Google Summer of Code.

### [semgrep-rules](https://github.com/semgrep/semgrep-rules)
- **Language:** YAML rules over any language you know (start with JS/TS/Python)
- **What it is:** The community rule registry for the Semgrep static analysis engine.
- **Why it's great for learning:** Each rule = one vulnerability pattern (SQLi, SSRF,
  path traversal…) expressed precisely, with required CWE metadata — you're forced to
  understand the weakness class, not just the symptom. Contributions are small,
  reviewable, and merge fast.

---

## Tier 3 — Deeper waters (revisit in 6–12 months)

| Project | Language | What you'd learn |
|---|---|---|
| [OWASP ZAP](https://github.com/zaproxy/zaproxy) | Java | Web app scanning internals; huge welcoming community, hundreds of volunteers |
| [Trivy](https://github.com/aquasecurity/trivy) | Go | Container/supply-chain scanning, SBOM |
| [Wazuh](https://github.com/wazuh/wazuh) | C/Python | SIEM/EDR, detection engineering |
| [CTFd](https://github.com/CTFd/CTFd) | Python/Flask | CTF platform internals; adjacent to running/playing CTFs |

These have steeper codebases or less-mainstream languages — better once Tier 1/2
contributions have built confidence.

---

## The plan

1. **Pick two, not five.** Suggested pairing: **promptfoo** (plays to existing
   strengths, TypeScript) + **nuclei-templates** (forces learning classic
   vulnerabilities, tiny contributions). One "home turf" project, one "stretch" project.
2. **Weeks 1–2: lurk productively.** Run each tool locally, read `CONTRIBUTING.md`,
   read 10 recently-merged PRs to learn the project's norms, join their
   Discord/Slack.
3. **Weeks 3–4: first PR from the shallow end.** Docs fixes, reproducing and
   commenting on open bugs, adding a test. These build reputation and teach the
   workflow with zero risk.
4. **Month 2+: `good first issue` cadence.** One small merged PR every 2–3 weeks
   beats a heroic PR every 6 months. Log each one below.
5. **Month 6: reassess.** Keep the project that's teaching the most; consider a
   Tier 3 project.

## promptfoo quickstart (researched July 2026)

Full guide: [promptfoo.dev/docs/contributing](https://www.promptfoo.dev/docs/contributing/) ·
[Discord](https://discord.gg/promptfoo) ·
[good-first-issue list](https://github.com/promptfoo/promptfoo/issues?q=state%3Aopen+label%3Agood-first-issue)

**Setup** (Node version from `.nvmrc`, npm 11+):

```bash
# 1. Fork github.com/promptfoo/promptfoo on GitHub first, then:
git clone https://github.com/<your-username>/promptfoo.git
cd promptfoo
nvm use
npm install -g npm@11
npm install
npm run build
npm run dev        # Express server :15500 + web UI :3000
npm link           # then `promptfoo eval --config ...` uses your local build
```

**Before every PR:** `npm test`, `npm run format`, `npm run lint`. New tests use
Vitest. PR titles follow Conventional Commits (`fix:`, `feat:`, `docs:`); commits
themselves can be messy (they squash-merge). Draft PRs for early feedback are
encouraged.

**What they want:** bug fixes, docs, new providers (`src/providers/`), custom
assertions (`src/assertions/` + type in `src/types/index.ts`), RAG/agent features,
red-team improvements. AI-assisted contributions are explicitly welcomed — you just
need to be able to explain the change and include verification steps.

**Realistic entry points** (the `good-first-issue` label is sparse — only a couple
open): docs fixes while learning the tool, reproducing + commenting on open bugs,
adding tests, then a small assertion or provider tweak.

## Contribution log

| Date | Project | PR | What I learned |
|---|---|---|---|
| | | | |

## Sources

- [ProjectDiscovery: Nuclei Templates Labs](https://projectdiscovery.io/blog/introducing-nuclei-templates-labs-a-hands-on-security-testing-playground)
- [nuclei-templates CONTRIBUTING.md](https://github.com/projectdiscovery/nuclei-templates/blob/main/CONTRIBUTING.md)
- [Juice Shop contribution guide](https://pwning.owasp-juice.shop/companion-guide/latest/part3/contribution.html)
- [OWASP Juice Shop project page](https://owasp.org/www-project-juice-shop/)
- [Contribute rules to the Semgrep Registry](https://semgrep.dev/docs/contributing/contributing-to-semgrep-rules-repository)
- [garak — LLM vulnerability scanner](https://garak.ai/)
- [garak PROJECTS.md (wanted work)](https://github.com/NVIDIA/garak/blob/main/PROJECTS.md)
- [Curated list: open source LLM security projects](https://github.com/kaplanlior/oss-llm-security)
- [OWASP community / GSoC participation](https://owasp.org/www-community/)
- [Good First Issue aggregator](https://github.com/DeepSourceCorp/good-first-issue)
