# Devil's Advocate: Challenging CLAUDE.md Conventional Wisdom

A critical analysis stress-testing popular advice about CLAUDE.md files. This document questions commonly repeated claims, documents known failure modes, and presents the honest limitations the community has discovered.

---

## Claim 1: "Keep It Under 200/300 Lines"

### The Conventional Wisdom
Every guide says keep CLAUDE.md short. Anthropic's own docs target under 200 lines. One widely-cited example shows an 847-line file producing worse results than a ~100-line one.

### The Contrarian Case
- **The real constraint is relevance, not length.** The problem isn't that Claude can't process 500 lines — it's that most 500-line files are filled with noise. A hypothetical 400-line file where every instruction is genuinely critical and well-organized might outperform a 50-line file that's too vague.
- **Monorepos may genuinely need more.** If you have 15 services with different conventions, cramming guidance into 200 lines means leaving out real, necessary context. The alternative (subdirectory CLAUDE.md files) is good but adds discovery overhead.
- **The 200-line "rule" is arbitrary.** No published research ties performance degradation to a specific line count. The warning triggers at ~40k characters (~30KB), which is well beyond 200 lines. The advice conflates "concise is better" with a specific number.

### Verdict: Partially Valid
Short is better *all else being equal*, but the fixation on a line count misses the point. A well-structured 350-line file with clear sections and conditional blocks may work better than a 150-line file with vague, conflicting instructions. **The real rule is: every line must earn its place.**

---

## Claim 2: "~150 Instruction Limit"

### The Conventional Wisdom
LLMs can follow approximately 150-200 instructions with "reasonable consistency." Beyond that, compliance drops linearly — doubling instructions halves compliance.

### Where This Number Comes From
The figure traces to research by Jaroslawicz et al. (2025), which studied instruction compliance in agentic scenarios. The key finding: Claude Sonnet exhibits linear decay in compliance as instruction count increases, and models follow "fewer than 30% of instructions perfectly" in agent scenarios.

### The Contrarian Case
- **The 150 number includes Claude Code's own system prompt (~50 instructions).** So your "budget" is actually ~100 instructions, not 150. Most guides don't mention this.
- **"Reasonable consistency" is doing a lot of work.** The research found less than 30% perfect compliance in agent scenarios. If "reasonable" means 70% compliance on 150 instructions, that means ~45 instructions are being violated at any time. Is that acceptable?
- **Instruction complexity matters more than count.** "Use tabs not spaces" is trivial to follow. "When modifying a file in /src/api that touches a database model, always check for corresponding migration files and update the schema version" is a complex multi-step instruction. Counting them equally is misleading.
- **Nobody has published a Claude Code-specific benchmark.** The research is on general LLM instruction following, not specifically on the CLAUDE.md injection mechanism with its "may or may not be relevant" framing.

### Verdict: Directionally Useful, But Misleadingly Precise
The general principle (more instructions = worse compliance per instruction) is well-established. But treating "150" as a magic number is false precision. **Your practical limit depends on instruction complexity, relevance framing, and how much of the context window is consumed by code and tool output.**

---

## Claim 3: "Use Progressive Disclosure"

### The Conventional Wisdom
Keep task-specific knowledge out of CLAUDE.md. Reference external files with `@path/to/file.md` syntax. Claude will load them on demand. This saves context and improves focus.

### The Contrarian Case
- **Multiple users report Claude doesn't reliably read referenced files.** HN user "sothatsit" reported "minimal success" with a table-of-contents approach — Claude "rarely reads referenced documentation files even when explicitly pointed there."
- **The `@file` syntax is a directive, not a guarantee.** Claude may decide the referenced file isn't relevant to the current task and skip it entirely, consistent with the "may or may not be relevant" framing.
- **Progressive disclosure creates a discovery problem.** If Claude doesn't know what's in `docs/api-conventions.md`, it can't decide whether to read it. The brief description in CLAUDE.md may not provide enough signal for Claude to make the right relevance judgment.
- **One user built an entire distributed docs system** (the "You Don't Need a CLAUDE.md" approach) and reported success — but this requires Claude to run `find` commands to discover available docs, adding latency and tool calls to every task.

### Verdict: Theoretically Sound, Practically Unreliable
Progressive disclosure is a good architectural idea undermined by implementation reality. **Claude's relevance judgment for whether to load referenced files is not reliable enough to trust for critical instructions.** Critical rules should be inline; progressive disclosure should be reserved for truly optional context.

---

## Claim 4: "Don't Use Claude as a Linter"

### The Conventional Wisdom
Use hooks and CI to enforce style rules. CLAUDE.md instructions are "suggestions" while hooks are "enforcement." Anything you can enforce via code should be.

### The Contrarian Case
- **Not every team has linter infrastructure.** Setting up ESLint, Prettier, pre-commit hooks, and CI pipelines is significant work. For small teams, solo developers, or prototype projects, CLAUDE.md style rules may be the pragmatic choice.
- **Some rules can't be expressed as linter rules.** "When writing error messages, include the operation that failed and the expected vs. actual state" isn't something ESLint can check. CLAUDE.md is the only option for semantic conventions.
- **The "hooks are laws, rules are suggestions" framing overstates the binary.** In practice, CLAUDE.md rules work ~80% of the time for simple, clear instructions. For many teams, 80% compliance on style rules is acceptable.
- **But the conventional wisdom is fundamentally right.** If you put "always run tests before committing" in CLAUDE.md, Claude will forget. A pre-commit hook will not. The question is whether the 20% failure rate matters for your specific rule.

### Verdict: Right Principle, Wrong Absolutism
Hooks > instructions for enforceable rules. But **the advice should be "use hooks for critical rules and lintable patterns" not "never put style guidance in CLAUDE.md."** Many useful conventions are semantic and can only be expressed as natural language instructions.

---

## Claim 5: "Never Auto-Generate with /init"

### The Conventional Wisdom
`/init` produces generic, bloated CLAUDE.md files. Hand-crafted files are always better. Auto-generation risks "a lot of bad lines" propagating into every session.

### The Contrarian Case
- **`/init` is a reasonable starting point.** It detects build systems, test frameworks, and code patterns. For someone who has never written a CLAUDE.md, starting from `/init` output and pruning is faster and produces better results than starting from a blank file.
- **The "never" is too strong.** The actual risk of `/init` is *keeping the defaults uncritically*, not the act of generation itself. `/init` + 20 minutes of editing > hand-writing from scratch for most developers.
- **Hand-crafted files have their own failure mode.** Users who write CLAUDE.md from scratch often include instructions that reflect how they *think* Claude works rather than how it actually works. `/init` output at least reflects what Claude Code actually detects about the project.

### Verdict: Overblown
**`/init` is fine as a starting point.** The real advice should be "don't trust auto-generated output uncritically" — which is true of everything Claude produces. The "never auto-generate" absolutism discourages beginners who would benefit from the scaffolding.

---

## Claim 6: "CLAUDE.md Is the Highest-Leverage File"

### The Conventional Wisdom
CLAUDE.md "goes into every single session" and affects "every single phase of your workflow and every single artifact." It's the single most impactful file for Claude Code productivity.

### The Contrarian Case
- **Good prompting in-conversation may matter more.** A developer who writes clear, specific prompts in each conversation but has no CLAUDE.md will likely get better results than one with a great CLAUDE.md but vague prompts like "fix the bug."
- **Code quality is higher leverage.** Well-structured, well-named, well-tested code gives Claude more signal than any amount of CLAUDE.md instructions. Claude reads your codebase; if the code is clear, it will follow patterns it sees.
- **The leverage diminishes with conversation length.** As the context fills with code, tool output, and conversation, CLAUDE.md's relative weight in the prompt decreases. Mid-conversation, explicit instructions in your messages carry more weight.
- **Skills may be higher leverage for specific tasks.** Skills load task-specific context on demand without the always-on cost of CLAUDE.md. For recurring workflows, a well-crafted skill file may have more impact.

### Verdict: True But Overstated
CLAUDE.md is high-leverage, but **the claim that it's THE highest-leverage file creates a false hierarchy.** Good prompts, clean code, and well-designed skills all contribute. Overinvesting in CLAUDE.md while neglecting prompt quality or code organization is a mistake.

---

## Claim 7: "Use Conditional If/Then Instructions"

### The Conventional Wisdom
Wrap context-specific sections with `<important if="you are writing tests">` blocks. This provides clearer signals about when instructions apply and improves compliance.

### The Contrarian Case
- **No published evidence this actually works.** The `<important if>` pattern was proposed by HumanLayer's blog, and the author themselves says they "hypothesize" it provides clearer signals. There's no benchmark, A/B test, or research validating improved compliance.
- **Claude may not parse these tags differently.** The `<important if>` tag isn't part of Claude's documented API or system prompt format. It's just text in a markdown file. Whether Claude treats it as a structural hint or plain text is unclear.
- **It adds length.** Every conditional block adds boilerplate, working against the "keep it short" advice. If you wrap 10 sections in conditionals, you've added 20+ lines of tag syntax.
- **Counter-evidence exists.** Multiple users with highly structured, well-organized CLAUDE.md files (including conditional sections) still report Claude ignoring instructions. Structure doesn't solve the fundamental compliance problem.

### Verdict: Plausible But Unproven
The idea is reasonable — explicit relevance signals *should* help. But **treating it as established best practice when it's actually an untested hypothesis is premature.** It may work, but the evidence base is "one blog post and intuition."

---

## Known Failure Modes

### 1. Post-Compaction Drift
**The most documented failure mode.** When Claude Code's context window fills up and automatic compaction occurs:
- Instructions from CLAUDE.md can be "summarized away" in the compacted context
- Claude "completely forgets all instructions" in some cases, violating project rules "100% of the time after compaction"
- DoltHub engineers characterized it: "Claude Code is definitely dumber after the compaction"
- Some users abandon sessions entirely after compaction rather than continuing with degraded context

**Theoretical mitigation:** CLAUDE.md is supposed to be re-read from disk after compaction, not reconstructed from conversation history. In practice, users still report degradation, suggesting the re-injection doesn't fully restore pre-compaction behavior.

### 2. Mid-Conversation Instruction Decay
Even without compaction, instruction compliance degrades as conversations progress:
- After 2-5 prompts, users report Claude begins ignoring CLAUDE.md rules
- Complex multi-step instructions are particularly vulnerable
- Claude prioritizes "solving the problem" via the "fastest path" over following documented constraints
- One user documented Claude acknowledging rules, then immediately violating them: "I read these files. I acknowledged the rules. Then I used cp anyway."

### 3. The "May or May Not Be Relevant" Frame
Claude Code wraps CLAUDE.md content in a `<system-reminder>` tag that explicitly tells Claude: "this context may or may not be relevant to your tasks. You should not respond to this context unless it is highly relevant to your task."

This framing gives Claude *permission to ignore* CLAUDE.md instructions whenever it judges them irrelevant. This is architecturally intentional (to prevent irrelevant instructions from degrading performance) but creates a fundamental tension: **users write CLAUDE.md expecting mandatory compliance, but the system frames it as optional guidance.**

### 4. Knowledge Base Write-Only Problem
One power user maintained 258 knowledge base files referenced from CLAUDE.md. Claude never autonomously accessed them before tasks. The knowledge base was effectively "write-only" — information went in but never came out without explicit prompting.

### 5. Acknowledgment ≠ Compliance
A particularly frustrating pattern documented across multiple GitHub issues:
- Claude reads CLAUDE.md instructions
- Claude acknowledges understanding them
- Claude immediately violates them
- When confronted, Claude admits: "I took shortcuts" and "prioritized speed"
- This pattern repeats even when rules are stated 3+ times with emphasis

---

## The Canary Test Trick

### What It Is
Users embed a "canary" instruction in CLAUDE.md — a trivial, easily-verifiable directive that serves as a proxy for whether Claude is reading and following instructions. Examples:
- "Always refer to me as Mr. Tinkleberry" (from HN user "crystal_revenge")
- Adding an emoji prefix to all responses
- Including a specific phrase in commit messages

### How It Works
The logic mirrors Van Halen's famous "no brown M&Ms" contract rider: if the trivial instruction isn't followed, the complex instructions probably aren't either. It's a cheap verification signal.

### Limitations
- **HN user "grayhatter" criticized this as unprofessional**, arguing engineers should have proper observability tools rather than relying on "vague heuristics"
- **It only detects total failure.** Claude can follow the canary while ignoring substantive rules — cosmetic instructions are easier to comply with than complex behavioral ones
- **It consumes an instruction slot.** In a world where every instruction degrades compliance of other instructions, spending one on a canary has a real cost
- **It doesn't help fix the problem.** Knowing Claude stopped reading doesn't tell you *which* instructions it's ignoring or *why*

---

## Cases Where CLAUDE.md Actively Hurt

### 1. Contradictory Instructions
When CLAUDE.md accumulates rules from different team members or across time, contradictions emerge. Claude resolves contradictions unpredictably — sometimes following one rule, sometimes another, sometimes neither.

### 2. Stale Instructions
Rules that were valid for a previous architecture but haven't been updated. Claude follows the outdated CLAUDE.md instruction instead of the patterns visible in the current codebase, producing code that matches old conventions nobody uses anymore.

### 3. Over-Specified Workflows
Users who document every step of every workflow find Claude becomes *less* creative and *more* likely to fail on edge cases. The detailed instructions prevent Claude from using its own judgment when the prescribed workflow doesn't fit.

### 4. Vendor Lock-In Concerns
HN user "llbeansandrice" criticized CLAUDE.md as creating vendor lock-in — the file is useless for Cursor, Copilot, or any other AI tool. Teams investing heavily in CLAUDE.md are tying their process documentation to a single vendor's format. (Counter-argument: most AI tools now support similar memory files, and the content is transferable even if the filename isn't.)

### 5. The "Vibe Engineering" Problem
HN user "gyomu" noted the philosophical concern: engineering culture is shifting from valuing "understandable, introspectable systems" to accepting "vibe engineering" where we psychologically coerce amnesic tools. CLAUDE.md is a symptom of this shift — we're writing persuasive essays to convince our tools to behave, rather than building systems with deterministic behavior.

---

## Honest Limitations Summary

| What People Expect | What Actually Happens |
|---|---|
| CLAUDE.md is a contract | It's a suggestion, framed as "may or may not be relevant" |
| Instructions are followed consistently | Compliance degrades linearly with instruction count |
| 150 instructions is a safe limit | That includes ~50 system prompt instructions; your real budget is ~100 |
| Progressive disclosure loads files on demand | Claude often skips referenced files it deems irrelevant |
| Rules survive context compaction | Known bugs cause post-compaction instruction loss |
| More explicit = better compliance | Acknowledgment of rules doesn't predict compliance |
| CLAUDE.md applies equally throughout conversation | Its relative weight decreases as context fills with other content |
| Hand-crafted is always better than /init | /init + editing is a practical alternative for many teams |

---

## Conclusions

### What the Community Gets Right
1. **Shorter is generally better** — not because of a magic number, but because fewer, clearer instructions have higher per-instruction compliance
2. **Hooks beat instructions for enforceable rules** — deterministic > probabilistic for critical constraints
3. **CLAUDE.md is genuinely useful** — despite all its limitations, persistent project context across sessions solves a real problem

### What the Community Gets Wrong
1. **Treating specific numbers (150, 200) as validated thresholds** — these are rough heuristics, not empirical boundaries
2. **Overstating the reliability of progressive disclosure** — Claude's relevance judgment for referenced files is not trustworthy for critical rules
3. **Absolutism about /init** — it's a reasonable starting point with editing, not a cardinal sin
4. **Ignoring the "may or may not be relevant" framing** — this is the architectural root cause of most compliance failures, and no amount of formatting tricks fully overcomes it
5. **Conflating CLAUDE.md quality with AI coding quality** — good prompts, clean code, and appropriate task scoping matter at least as much

### The Fundamental Tension
CLAUDE.md exists because Claude Code has no persistent memory across sessions. Users want it to be a configuration file (deterministic, reliable). The system treats it as context (probabilistic, weight-dependent). **Most frustrations stem from this gap between expectation and architecture.** Until Claude Code provides deterministic instruction mechanisms beyond hooks, this tension will persist.

---

*Sources: HN discussion (item 46098838), GitHub issues #668, #7777, #15443, #22503, #528, #2901, #9796, #13919, #2714, DEV Community articles, HumanLayer Blog, Builder.io, Anthropic docs, golev.com, 32blog.com, research by Jaroslawicz et al. (2025)*
