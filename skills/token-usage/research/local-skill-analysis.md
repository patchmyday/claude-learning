# Local Skill Directory Analysis

## Repository Structure
17 skills in `/Users/jasonzhang/Documents/cyber/agents/skills/skills/`

## Skill Template
- SKILL.md with YAML frontmatter (name, description required)
- Optional: scripts/, references/, assets/ directories

## Key Patterns Learned

### Description (trigger mechanism)
- Primary way Claude decides whether to invoke a skill
- Best practice: explicit "TRIGGER when: ... DO NOT TRIGGER when: ..." format (from claude-api)
- Must be slightly "pushy" with keywords
- Max 1024 chars, no angle brackets

### Progressive Disclosure (3 levels)
1. Metadata (name + description): ~100 words, always in context
2. SKILL.md body: loaded on trigger, target <500 lines
3. Bundled resources: loaded on-demand, unlimited size

### Script Bundling
- Scripts in `scripts/` treated as black boxes
- Run with `--help` first, don't read source
- Saves context window space

### Validation Rules
- name: kebab-case, max 64 chars
- description: max 1024 chars, no angle brackets
- Only allowed frontmatter keys: name, description, license, allowed-tools, metadata, compatibility

## Skills Most Relevant as Models
- **claude-api**: Clear trigger/no-trigger format, language-specific references
- **webapp-testing**: Decision tree approach, script-as-black-box pattern
- **skill-creator**: Most sophisticated, has full eval framework
