# Brand Strategy Framework for Claude Code

A complete 4-step brand strategy pipeline built as [Claude Code](https://claude.ai/code) skills. Transform raw customer research into a full brand strategy — from persona insights to brand voice guidelines.

## The Framework

```
Step 1              Step 2              Step 3              Step 4
Strategic      -->  Positioning    -->  Messaging      -->  Narrative
Foundation          Differentiator      Architect           Voice
(Who & Why)         (How We Win)        (What We Say)       (How We Sound)
```

Each step builds on the previous one. The output of one skill becomes the input for the next.

### Step 1: Strategic Foundation

Analyzes research documents to extract:
- **Target Persona** — specific role, company profile, decision authority
- **Jobs-to-be-Done** — functional, emotional, and social jobs
- **Current vs. Desired State** — the gap your product bridges
- **The Enemy** — the status quo or mindset you're fighting against

**Input:** Customer interviews, surveys, market research, sales feedback
**Output:** Strategic Foundation Analysis document

### Step 2: Positioning Differentiator

Transforms foundation insights into competitive positioning:
- **Category Definition** — what game you're playing
- **Alternatives Analysis** — what customers compare you against
- **Unique Capabilities** — your defensible differentiation
- **Value Proposition** — your unique value articulated clearly

**Input:** Strategic Foundation output + competitive landscape knowledge
**Output:** Positioning & Differentiation Strategy document

### Step 3: Messaging Architect

Builds a hierarchical messaging framework:
- **Primary Message** — your headline (10 words or less)
- **Message Pillars** — 3-4 core story pillars
- **Supporting Messages** — 2-3 specific claims per pillar
- **Proof Points** — evidence grounding every claim

**Input:** Strategic Foundation + Positioning outputs
**Output:** Messaging Architecture with usage guidelines for web, sales, and content

### Step 4: Narrative Voice

Creates the brand's creative direction:
- **Brand Manifesto** — 150-300 word brand essence statement
- **Taglines** — 3-5 options with rationales
- **Tone of Voice** — attributes, do's/don'ts, example phrases

**Input:** All previous outputs
**Output:** 1-2 page Narrative Voice Guide ready for copywriters

## Installation

### Option A: Install all skills at once

Copy the entire `skills/` folder contents into your Claude Code skills directory:

```bash
# macOS / Linux
mkdir -p ~/.claude/skills/strategic-foundation
mkdir -p ~/.claude/skills/positioning-differentiator
mkdir -p ~/.claude/skills/messaging-architect
mkdir -p ~/.claude/skills/narrative-voice

cp skills/01-strategic-foundation.md ~/.claude/skills/strategic-foundation/SKILL.md
cp skills/02-positioning-differentiator.md ~/.claude/skills/positioning-differentiator/SKILL.md
cp skills/03-messaging-architect.md ~/.claude/skills/messaging-architect/SKILL.md
cp skills/04-narrative-voice.md ~/.claude/skills/narrative-voice/SKILL.md
```

### Option B: Install individual skills

Copy only the skills you need. Each skill works standalone, though the full pipeline delivers the best results.

### Option C: One-liner install

```bash
git clone https://github.com/leadsops/brand-strategy-framework.git /tmp/bsf && \
for skill in strategic-foundation positioning-differentiator messaging-architect narrative-voice; do \
  mkdir -p ~/.claude/skills/$skill && \
  cp /tmp/bsf/skills/*${skill}*.md ~/.claude/skills/$skill/SKILL.md; \
done && rm -rf /tmp/bsf
```

## Usage

### Full Pipeline (recommended)

Run the skills in sequence, providing your research documents:

```
You: /strategic-foundation
     [attach or paste your customer research]

You: /positioning-differentiator
     [Claude uses the foundation output + your competitive knowledge]

You: /messaging-architect
     [Claude uses foundation + positioning outputs]

You: /narrative-voice
     [Claude synthesizes everything into brand voice]
```

### Individual Skills

Each skill can be used independently if you already have the prerequisite inputs:

- **Just need positioning?** Run `/positioning-differentiator` with your existing persona research
- **Refreshing brand voice?** Run `/narrative-voice` with your current messaging docs
- **New campaign?** Run `/messaging-architect` with your positioning strategy

## What You Get

After running the full pipeline, you'll have:

| Document | Pages | Audience |
|----------|-------|----------|
| Strategic Foundation Analysis | 1-2 | Strategy team |
| Positioning & Differentiation Strategy | 1-2 | Marketing leadership |
| Messaging Architecture | 2-3 | Marketing, sales, content teams |
| Narrative Voice Guide | 1-2 | Copywriters, content creators |

## Tips for Best Results

1. **Start with real research.** The framework is only as good as the input. Customer interviews and survey data produce the best results.
2. **Run the full pipeline.** Each step adds a layer of strategic clarity. Skipping steps weakens downstream outputs.
3. **Review each output before moving on.** Edit and refine the output of each step — it becomes the input for the next.
4. **Keep outputs in your project.** Save each output as a file in your project so Claude can reference them in future conversations.

## Requirements

- [Claude Code](https://claude.ai/code) CLI installed and configured
- Claude Code skills support (available in current versions)

## Author

Created by [Mike Schiessl](https://www.linkedin.com/in/mikeschiessl/) — AI Growth Architect helping B2B SaaS companies build better brand strategies with AI.

## License

MIT License — use freely, attribution appreciated.
