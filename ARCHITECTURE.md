# Architecture

## Core Design Decisions

### Why Markdown skills, not a framework

pmstack follows gstack's proven architecture: each "agent persona" is a carefully engineered Markdown prompt file. No orchestration framework, no API layer, no custom UI. This is a deliberate choice:

1. **Zero dependencies.** A SKILL.md file works in Claude Code today, in Claude.ai as a Project system prompt, and in any future Anthropic product that reads Markdown.
2. **Forkable.** Every team's PM process is different. Markdown files are easy to customize. Delete a section, add a checklist, change the output format — no code changes.
3. **Inspectable.** The entire "logic" is visible. No hidden prompt engineering. If a skill gives bad output, you can read the prompt and understand why.
4. **Versionable.** Git blame works. You can see when a section was added, who changed the review criteria, and why.

### Why deep prompts, not short prompts

Each skill is 200-500 lines. This is intentional. Short prompts produce generic output. Long, structured prompts with specific frameworks, explicit anti-patterns, challenge questions, and output formats produce consistent, high-quality output.

The prompt engineering pattern for each skill:
1. **Philosophy** — Why this cognitive mode exists and what thinking it embodies
2. **Prime directives** — Non-negotiable rules that override everything else
3. **Cognitive patterns** — Mental models to internalize (not enumerate)
4. **Step-by-step process** — Structured workflow with explicit inputs and outputs per step
5. **Output format** — Exact templates for the deliverable
6. **Anti-patterns** — What NOT to do (equally important as what to do)
7. **Formatting rules** — Consistency across all uses

### Dual-platform design

pmstack is designed for two environments:

**Claude Code (technical PMs):**
- Skills live in `~/.claude/skills/pmstack/`
- Invoked as slash commands: `/prd`, `/stories`, `/sprint`
- Can read project files, run commands, integrate with repos
- Best for PMs who work alongside engineering and have code access

**Claude.ai (non-technical PMs):**
- Each SKILL.md is copy-pasted into a Claude.ai Project system prompt
- Invoked by starting a conversation in the project
- No file access, no commands — pure conversation
- Best for PMs who work in docs, slides, and spreadsheets

The same prompt works in both environments because skills are written as conversation protocols, not tool-dependent scripts. File-reading and command-running are enhancements, not requirements.

## Skill Interaction Model

Skills are designed to chain but not depend on each other:

```
┌─────────┐    ┌──────────────┐    ┌──────────┐    ┌─────────────┐    ┌────────┐
│ /compete │───→│     /prd     │───→│ /stories │───→│ /prioritize │───→│/sprint │───→│ /retro │
└─────────┘    └──────┬───────┘    └──────────┘    └─────────────┘    └────────┘    └───┬────┘
                      │                                                                 │
                      ├───→ /prd-review (feedback loop)                                 │
                      │                                                     (feeds back into)
                      ├───→ /metrics (success criteria)                     next /sprint
                      │
                      └───→ /launch (GTM plan)
                            │
                            └───→ /brief (stakeholder comms)
```

Each skill produces outputs that the next skill can consume. But each skill also works standalone with user-provided context. You don't HAVE to run `/compete` before `/prd` — but the PRD will be better if you do.

## Cognitive Mode Theory

pmstack is built on the observation that different PM tasks require fundamentally different thinking styles:

| Mode | Skills | Thinking style |
|------|--------|---------------|
| Generative | /prd, /stories, /launch | Create structured outputs from ambiguous inputs |
| Analytical | /prd-review, /prioritize, /metrics, /retro | Evaluate, score, and challenge existing work |
| Communication | /brief, /compete | Transform complexity into audience-appropriate narratives |
| Planning | /sprint, /launch | Sequence work against constraints |

Mixing these modes in one conversation produces mediocre output. When you're in Generative mode, the analytical voice is a distraction. When you're in Analytical mode, the generative impulse to "fix it" gets in the way of honest assessment.

gstack proved this with engineering tasks (founder taste vs. engineering rigor vs. paranoid review). pmstack applies the same principle to product management.

## Productization Path

### Phase 1: Internal (now)
- Use for Vekto AI's own PM workflows
- Refine prompts based on real usage
- Identify which skills get used most and which need iteration

### Phase 2: Open Source
- Publish to GitHub under Vekto AI org
- Build community through PM-focused content
- Collect feedback and contributions

### Phase 3: Product
- Premium skills (industry-specific: SaaS metrics, marketplace metrics, etc.)
- Integration layer (Jira, Linear, Notion — read/write)
- Team features (shared skill configurations, custom frameworks)
- Analytics (which skills are used, time saved, quality improvement)

### Phase 4: Platform
- Custom skill builder (organizations define their own PM workflows)
- Skill marketplace (community-contributed industry/domain skills)
- Enterprise features (SSO, audit, compliance templates)
