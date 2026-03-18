# pmstack

**pmstack turns Claude from one generic assistant into a team of PM specialists you can summon on demand.**

Ten opinionated workflow skills for product managers. PRD writing, story generation, prioritization, sprint planning, stakeholder comms, competitive analysis, launch planning, and metrics definition — all as slash commands (Claude Code) or project prompts (Claude.ai).

### Without pmstack

- "Write me a PRD" gives you a generic template with lorem ipsum vibes
- Prioritization is a vibes-based spreadsheet exercise
- Sprint planning means copying tickets from last sprint
- Exec updates are written at 11pm the night before
- Competitive analysis is a feature comparison table with checkmarks
- Launch plans are a Google Doc with 47 TBDs

### With pmstack

| Skill | Mode | What it does |
|-------|------|-------------|
| `/prd` | Product Strategist | Write a PRD that starts from the problem, not the solution. Forces user research, success metrics, and failure modes before a single feature is described. |
| `/prd-review` | Chief Product Officer | Tear apart an existing PRD. Find the assumptions hiding as facts, the metrics that don't measure outcomes, the scope that's 3x what it should be. |
| `/stories` | Story Architect | Generate epics, stories, and acceptance criteria from a PRD or feature description. Maps to INVEST principles. Catches missing edge cases and non-functional requirements. |
| `/prioritize` | Prioritization Analyst | Run RICE, ICE, MoSCoW, or Kano on a feature set. Forces honest scoring, catches bias, produces stack-ranked outputs with confidence intervals. |
| `/sprint` | Sprint Captain | Plan a sprint from backlog. Capacity-aware, dependency-mapped, risk-flagged. Produces a sprint goal, committed scope, and stretch items. |
| `/brief` | Comms Strategist | Write exec briefs, board updates, team all-hands scripts, or status reports. Audience-aware — what the CEO needs is not what engineering needs. |
| `/compete` | Competitive Intel | Deep competitive analysis. Positioning maps, battlecards, win/loss patterns, differentiation strategy. Not a feature comparison table — a strategic assessment. |
| `/launch` | Launch Commander | End-to-end launch planning. GTM strategy, channel plan, enablement materials, rollback criteria, success metrics, and the week-by-week execution timeline. |
| `/metrics` | Metrics Architect | Define success metrics that actually measure outcomes. Input/output metrics, leading/lagging indicators, guardrail metrics, and the measurement plan to instrument them. |
| `/retro` | Retrospective Facilitator | Run sprint retrospectives that produce real change. Multiple formats (Start/Stop/Continue, 4Ls, Mad/Sad/Glad, Sailboat), theme analysis, and specific action items with owners. |

## Demo: one feature, full PM lifecycle

```
You:   We need to add AI-powered search to our developer docs platform.
       /prd

Claude: Before we write a single word of spec, let's understand the problem...
        [Forces you through: Who is the user? What's broken today? What does
        success look like? What's the anti-goal?]

        PRD: "AI-Powered Documentation Search"
        [Problem statement → User research gaps → Jobs to be done →
        Success metrics (with baseline + target) → Solution overview →
        Scope (in/out) → Failure modes → Dependencies → Timeline]

You:   /prd-review

Claude: 3 CRITICAL issues, 5 WARNINGS:
        CRITICAL: "Reduce support tickets by 30%" — no baseline provided.
        What's the current ticket volume? Is 30% ambitious or sandbagging?
        CRITICAL: Missing anti-goal. What does this feature NOT do? Without
        this, scope will expand 3x during implementation...

You:   /stories

Claude: Epic: AI Documentation Search (13 stories, 3 tech debt)
        [Each story: title, description, acceptance criteria, edge cases,
        dependencies, estimated complexity, definition of done]

You:   /prioritize

Claude: Running RICE analysis on 13 stories...
        [Forces honest Reach/Impact/Confidence/Effort scoring per story,
        catches optimism bias, produces stack-ranked backlog with rationale]

You:   /sprint

Claude: Sprint 24.3 Plan (capacity: 42 points, committed: 38)
        Sprint Goal: "Users can search docs with natural language and get
        contextual answers with source citations."
        [Committed scope → stretch items → dependencies → risks → ceremonies]

You:   /brief --audience exec

Claude: Executive Summary: AI Documentation Search
        [3-sentence overview → business impact → timeline → ask/decision needed
        → risks → appendix with details for those who want depth]

You:   /compete

Claude: Competitive Landscape: AI-Powered Documentation
        [Positioning map → competitor deep-dives → differentiation matrix →
        battlecard → strategic recommendations]

You:   /launch

Claude: Launch Plan: AI Documentation Search
        [GTM strategy → channel plan → enablement checklist → rollback criteria
        → success metrics → week-by-week timeline → RACI → launch day runbook]

You:   /metrics

Claude: Metrics Framework: AI Documentation Search
        [North star metric → input metrics → output metrics → guardrails →
        leading indicators → measurement plan → instrumentation spec →
        dashboard wireframe → review cadence]
```

## Who this is for

Product managers who want consistent, high-rigor workflows instead of starting from a blank page every time. Technical PMs who use Claude Code get slash commands. Non-technical PMs get the same prompts as Claude.ai project system prompts.

This is not a prompt pack for beginners. It is an operating system for PMs who ship.

## Install

### Claude Code (for technical PMs)

```bash
# Clone to your skills directory
git clone https://github.com/vektoai/pmstack.git ~/.claude/skills/pmstack

# Add to your CLAUDE.md
echo "## pmstack
Use pmstack skills for PM workflows: /prd, /prd-review, /stories, /prioritize, /sprint, /retro, /brief, /compete, /launch, /metrics" >> ~/.claude/CLAUDE.md
```

### Claude.ai (for non-technical PMs)

1. Create a new Claude.ai Project
2. Copy the contents of any `SKILL.md` file into the Project's system prompt
3. Start a conversation within the project and use the skill

Each skill works standalone — no dependencies between them. Use one or use all.

## Philosophy

### The PM Rigor Gap

Most PM tools optimize for speed: fill in the template, ship the doc, move on. pmstack optimizes for rigor: make sure you're building the right thing, for the right people, with the right success criteria, before you write a single line of spec.

Every skill forces you through the uncomfortable questions first:
- **Who is the user?** Not "developers" — which developers, doing what, blocked by what?
- **What's broken today?** Not "we don't have X" — what specific pain does the user feel?
- **How do we know it worked?** Not "adoption" — what metric, what baseline, what target?
- **What are we NOT doing?** Not "out of scope: TBD" — explicit anti-goals that prevent scope creep.

### Cognitive Modes

Like gstack, pmstack is built on the idea that different tasks require different thinking modes:

- **Generative mode** (`/prd`, `/stories`, `/launch`): Create structured outputs from ambiguous inputs
- **Analytical mode** (`/prd-review`, `/prioritize`, `/metrics`, `/retro`): Evaluate, score, and challenge existing work
- **Communication mode** (`/brief`, `/compete`): Transform complex context into audience-appropriate narratives
- **Planning mode** (`/sprint`, `/launch`): Sequence work against constraints (capacity, dependencies, time)

Mixing these modes in one conversation produces mediocre everything. Separating them produces excellent each.

## License

MIT
