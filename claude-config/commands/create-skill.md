---
name: create-skill
description: "Create or update Claude skills with guided research and critical analysis"
argument-hint: '<mode> <skill-name> [--from-idea "..."] [--discover|--research|--generate]'
---

/cw:skill $ARGUMENTS

Create or update Claude skills with guided research and critical analysis.

## Usage

```
/cw:skill new <skill-name>                    # Full guided workflow
/cw:skill new <skill-name> --from-idea "..."  # Start with idea description
/cw:skill update <skill-name>                 # Update existing skill
```

**Modes:**
- `new` - Create a new skill from scratch or from an idea
- `update` - Enhance/refine an existing skill

**Flags:**
- `--from-idea "description"` - Provide initial concept (skips some discovery questions)
- `--discover` - Run only Phase 1
- `--research` - Run only Phase 2
- `--generate` - Run only Phase 3

## Skills to Load

- **skill-authoring**: Anthropic's official best practices for skill design
- **critical-thinking**: First-principles analysis for skill design

## Agents to Spawn

- **@researcher**: Domain best practices (Phase 2)
- **@codebase-explorer**: Skill pattern discovery (Phase 2)
- **@contrarian**: Challenge skill design (Phase 3)

## Workflow Overview

```
Phase 1: Discover --> Phase 2: Research --> Phase 3: Generate
       |                    |                    |
       v                    v                    v
  CHECKPOINT 1         CHECKPOINT 2         CHECKPOINT 3
  (Requirements)       (Findings)           (Complete Skill)
```

---

## Phase 1: Discover (`--discover`)

### For `new` mode:

#### 1.1 Parse --from-idea (if provided)

Extract from the idea description:
- Domain/problem area
- Primary purpose
- Potential trigger phrases
- Use cases

Pre-fill discovery questions with inferred answers.

#### 1.2 Discovery Questions

Ask what's not already known:

**Core Purpose:**
1. What domain/problem does this skill address?
2. What tasks will Claude perform better with this skill? (3-5 use cases)
3. Audience: Claude autonomous / Claude assisting users / Both?

**Activation:**
4. How triggered? User invokes / Claude loads automatically / Referenced by other commands
5. Trigger phrases for the description?

**Scope:**
6. What should this skill NOT cover?
7. Overlap with existing skills?

#### 1.3 Explore Existing Skills

Spawn **@codebase-explorer** to find:
- Similar skills and their descriptions
- Description patterns that work well
- Content organization approaches

Search locations:
- `~/.claude/skills/`
- `.claude/skills/`
- Project-specific skill directories

#### 1.4 Discovery Summary

Present:
- Name and purpose
- Trigger phrases
- Use cases (3-5)
- Boundaries (what it won't do)
- Related skills identified

**CHECKPOINT 1**: User approval before research

### For `update` mode:

#### 1.1 Read Existing Skill

Load current SKILL.md content from:
- `~/.claude/skills/<skill-name>/SKILL.md`
- `.claude/skills/<skill-name>/SKILL.md`

#### 1.2 Update Questions

Ask:
- What aspects need improvement?
- New use cases to add?
- Content gaps identified?
- Trigger phrases to improve?

**CHECKPOINT 1**: Confirm update scope

---

## Phase 2: Research (`--research`)

### 2.1 Spawn Agents in Parallel

**@researcher** - Domain best practices:
```
Research best practices for [skill domain]:
- Frameworks and methodologies
- Patterns and anti-patterns
- Checklists and decision frameworks
- Concrete examples
- Common mistakes to avoid
```

**@codebase-explorer** - Skill patterns:
```
Analyze existing skills for patterns:
- Effective description patterns (trigger phrases)
- Content organization (headers, tables, lists)
- Table/checklist usage patterns
- Frontmatter conventions
- Length and depth calibration
```

### 2.2 Research Synthesis

Combine findings:
- **External**: Best practices, frameworks, principles
- **Internal**: Structure patterns, triggers, conventions

Present synthesis with:
- Key concepts to include
- Structural patterns to follow
- Examples to reference

**CHECKPOINT 2**: Present findings, user may request more research

---

## Phase 3: Generate (`--generate`)

### 3.1 Load Skills

**Load `skill-authoring`** for Anthropic's official best practices:
- Description patterns (WHAT + WHEN + triggers)
- Progressive disclosure (keep SKILL.md < 500 lines)
- Degrees of freedom (match specificity to task fragility)
- Anti-patterns to avoid

**Load `critical-thinking`** for first-principles analysis:

| Question | Answer Before Writing |
|----------|----------------------|
| What does Claude fundamentally need to understand? | |
| What assumptions are we making about how Claude learns? | |
| What could be simpler? | |
| What's the minimum content that achieves the goal? | |

### 3.2 Spawn @contrarian

Challenge the skill design:

```
Evaluate this skill design:
- Name: [skill-name]
- Purpose: [purpose]
- Use cases: [use cases]
- Planned content: [summary]

Challenge:
1. Is this the right granularity? (too narrow/broad)
2. What's the unpopular but defensible approach?
3. What assumptions about how Claude learns are we making?
4. What might make this skill ineffective?
```

### 3.3 Draft Structure

Based on research and analysis:

```markdown
---
name: <skill-name>
description: <purpose + trigger phrases>
---

# <Skill Title>

<Brief introduction - what this skill enables>

## <Core Section 1>
[Content organized for scanning]

## <Core Section 2>
[Tables for quick reference]

## <Checklist/Process Section>
[If applicable]

## Anti-Patterns
[What NOT to do]
```

### 3.4 Generate SKILL.md

Create with:

1. **Frontmatter**
   - `name`: lowercase, hyphenated
   - `description`: Purpose + trigger phrases in one line

2. **Introduction**
   - 1-2 sentences: what this skill enables
   - Match intro to description

3. **Core Content**
   - Organized for scanning (headers, bullets)
   - Tables for reference data
   - Examples where helpful

4. **Checklists**
   - For processes or evaluations
   - Actionable items

5. **Anti-Patterns**
   - What NOT to do
   - Common mistakes

### 3.5 Validation Checklist

Before presenting (from Anthropic's official checklist):

**Core Quality:**
- [ ] Description is third person
- [ ] Description states WHAT + WHEN (triggers)
- [ ] SKILL.md body under 500 lines
- [ ] No time-sensitive information
- [ ] Consistent terminology throughout
- [ ] References one level deep from SKILL.md
- [ ] Content scannable (headers, tables, bullets)

**Design Quality:**
- [ ] Assumptions documented
- [ ] Contrarian concerns addressed
- [ ] No overlap with existing skills
- [ ] Degrees of freedom match task fragility
- [ ] Examples are concrete, not abstract

**CHECKPOINT 3**: Present complete skill for approval

---

## Output Location

**User-level skills:**
```
~/.claude/skills/<skill-name>/SKILL.md
```

**Project-specific skills:**
```
.claude/skills/<skill-name>/SKILL.md
```

Ask user preference if unclear.

**Supporting files** (if content is large):
- `reference.md` - Extended reference material
- `examples.md` - Detailed examples
- `checklist.md` - Standalone checklists

---

## Skill Quality Guidelines

**See `skill-authoring` skill for comprehensive guidance.**

### Core Principles (from Anthropic)

| Principle | Guidance |
|-----------|----------|
| **Concise is key** | Claude is already smart. Only add context Claude doesn't have. |
| **Progressive disclosure** | Metadata → instructions → resources (load in stages) |
| **Degrees of freedom** | Match specificity to task fragility |

### Effective Descriptions

Must include WHAT it does AND WHEN to use it. Third person voice.

**Good:**
```yaml
description: First-principles analysis, assumption surfacing, and contrarian evaluation. Use when making architecture or design decisions, evaluating obvious-seeming approaches, or when deep analysis is requested.
```

**Bad:**
```yaml
description: Helps with thinking  # Vague, no triggers
description: I help you analyze  # Wrong POV
```

### Content Organization

- **SKILL.md under 500 lines** - Split larger content into reference files
- **References one level deep** - No nested file references
- **Tables for reference data** - Scannable over prose
- **Checklists for processes** - Trackable steps

### Length Calibration

| Skill Type | Content | Approach |
|------------|---------|----------|
| **Short** | Single focused topic | 1-2 pages in SKILL.md |
| **Medium** | Multiple related concepts | 2-4 pages, consider splitting |
| **Large** | Comprehensive frameworks | Split into multiple files |

---

## Error Handling

**Skill already exists (new mode):**
```
Skill '<name>' already exists at <path>.
Options: 1) Update instead  2) Choose different name  3) Cancel
```

**Skill not found (update mode):**
```
Skill '<name>' not found.
Searched: ~/.claude/skills/, .claude/skills/
Options: 1) Create new  2) Search by keyword  3) Cancel
```

**Research timeout:**
```
Research phase taking longer than expected.
Options: 1) Continue waiting  2) Proceed with partial findings  3) Cancel
```
