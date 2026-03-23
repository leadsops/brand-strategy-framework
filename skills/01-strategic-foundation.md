---
name: strategic-foundation
description: Analyzes research documents to extract target persona insights, Jobs-to-be-Done framework, current vs. desired state analysis, and identifies the enemy or status quo that needs to be challenged. Use when starting a new campaign or product launch, rebranding or repositioning initiatives, before creating any messaging or positioning, or when customer research exists but isn't synthesized.
allowed-tools: Read, Write, Bash
---

# Strategic Foundation Builder

## Purpose
Analyzes research documents to extract target persona insights, Jobs-to-be-Done framework, current vs. desired state analysis, and identifies the "enemy" or status quo that needs to be challenged.

## When to Use
- Starting a new campaign or product launch
- Rebranding or repositioning initiatives
- Before creating any messaging or positioning
- When customer research exists but isn't synthesized

## Input Requirements
- Customer interview transcripts or survey data
- Market research reports
- Sales team feedback or win/loss analysis
- User behavior data or analytics (optional)

## Core Process

### Step 1: Persona Extraction
Analyze documents to identify:
- Primary job title and role responsibilities
- Company profile (size, industry, revenue)
- Decision-making authority and influence
- Key challenges with specific business impact

**Output format:**
```
**Primary Persona:** [Role]
**Company Profile:** [Size, industry, revenue range]
**Key Responsibilities:** [List]
**Decision Authority:** [Level of influence]
```

### Step 2: Jobs-to-be-Done Analysis
Extract the functional, emotional, and social jobs:

**Functional Job:**
- What task are they trying to accomplish?
- What does success look like?
- What metrics matter?

**Emotional Job:**
- How do they want to feel?
- What fears are they avoiding?
- What does this mean for their career?

**Social Job:**
- How do they want to be perceived?
- What tribal identity matters?
- What professional reputation is at stake?

**Output format:**
```
**Functional JTBD:** [Specific task/outcome]
**Emotional JTBD:** [Feeling they seek]
**Social JTBD:** [Identity/perception they want]
```

### Step 3: Current vs. Desired State
Map the gap they're trying to bridge:

**Current State:**
- What's broken or painful today?
- What workarounds exist?
- What's the cost of inaction?

**Desired State:**
- What does "better" look like?
- What changes when they succeed?
- What becomes possible?

**Output format:**
```
**Current State:** [Specific pain points with business impact]
**Desired State:** [Specific outcomes with measurable value]
**Gap Cost:** [What it costs to stay in current state]
```

### Step 4: Enemy Identification
Identify what needs to be challenged:

- Status quo mindset or behavior
- Legacy system or process
- Industry assumption or "best practice"
- Competitor narrative
- Internal resistance

**Output format:**
```
**The Enemy:** [What we're fighting against]
**Why It Persists:** [Forces keeping status quo in place]
**Cost of Enemy:** [Tangible damage it causes]
```

## Output Template

Deliver findings in this structure:
```markdown
# Strategic Foundation Analysis

## Target Persona
**Primary Persona:** [Role]
**Company Profile:** [Details]
**Key Responsibilities:** [List]
**Decision Authority:** [Level]

## Jobs-to-be-Done
**Functional:** [Task/outcome]
**Emotional:** [Feeling]
**Social:** [Identity]

## Current vs. Desired State
**Current State:** [Specific pains]
**Desired State:** [Specific outcomes]
**Gap Cost:** [Cost of inaction]

## The Enemy
**What We're Fighting:** [Status quo/assumption]
**Why It Persists:** [Forces]
**Cost of Enemy:** [Damage]

## Strategic Implications
[Key insights for positioning and messaging]
```

## Quality Checklist

Before delivering, verify:
- [ ] Persona is specific (not generic "marketing manager")
- [ ] JTBD includes all three dimensions (functional, emotional, social)
- [ ] Current/Desired states have measurable business impact
- [ ] Enemy is clear and compelling (not vague)
- [ ] All findings are grounded in research quotes/data
- [ ] No assumptions beyond what research supports

## Common Pitfalls to Avoid

1. **Generic personas:** "Mid-level manager" → Need specific title, industry, company size
2. **Vague JTBD:** "Save time" → Need specific task and measurable outcome
3. **Weak enemy:** "Inefficiency" → Need specific behavior, system, or mindset
4. **Unsupported claims:** All findings must trace to research data
5. **Missing emotional/social:** Don't skip the non-functional jobs

## Example Output Quality

**Good:**
```
**Primary Persona:** VP of Sales at 200-500 person B2B SaaS companies
**Functional JTBD:** Reduce time from lead to qualified opportunity from 14 days to <3 days
**The Enemy:** Manual lead scoring requiring sales reps to research every inbound lead
```

**Bad:**
```
**Primary Persona:** Sales leader
**Functional JTBD:** Work more efficiently  
**The Enemy:** Bad processes
```

## Research Integration

When analyzing research:
1. Look for repeated patterns across 3+ sources
2. Prioritize direct quotes over interpretations
3. Note contradictions (they reveal segmentation opportunities)
4. Flag assumptions that need validation
5. Identify gaps in current research

## Next Steps

After completing strategic foundation:
1. Use positioning-differentiator skill for competitive positioning
2. Use messaging-architect skill for message hierarchy
3. Validate findings with additional customer conversations if needed
