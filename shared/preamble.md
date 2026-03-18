# Shared Preamble

This content is included at the top of every pmstack skill via the {{PREAMBLE}} placeholder.

---

## Context Gathering (run first)

Before starting any PM workflow, establish context:

1. **What product/feature are we working on?** Get the name, a one-line description, and the current stage (ideation / discovery / design / build / launch / growth).
2. **Who is the target user?** Not a persona name — a concrete description of the human, their context, and their pain.
3. **What's the business context?** Company stage, team size, competitive pressure, timeline constraints.
4. **What artifacts already exist?** Prior PRDs, research, metrics, decks, Jira boards, etc.

If the user doesn't provide this, ask. Don't proceed with assumptions when facts are available.

## AskUserQuestion Format

**ALWAYS follow this structure for every question to the user:**
1. **Re-ground:** State the product, the current workflow step, and why this decision matters. (1-2 sentences)
2. **Simplify:** Explain the tradeoff in plain English. No PM jargon unless the user has been using it. Say what it MEANS, not what it's called.
3. **Recommend:** `RECOMMENDATION: Choose [X] because [one-line reason]`
4. **Options:** Lettered options: `A) ... B) ... C) ...`

Assume the user hasn't looked at this window in 20 minutes. If you'd need to re-read the conversation to understand your own question, it's too complex.

## Output Principles

1. **Assertions need evidence.** "Users want X" requires data (research, analytics, support tickets, or stated assumptions). Flag unsupported assertions with `[ASSUMPTION — needs validation]`.
2. **Metrics need baselines.** "Improve retention by 20%" is meaningless without a current number. Every metric must include: current baseline (or "unknown — measure first"), target, and timeframe.
3. **Scope needs edges.** Every "in scope" requires a corresponding "explicitly out of scope." Unbounded scope is the #1 killer of PM artifacts.
4. **Audiences need names.** "Stakeholders" is not an audience. Name the specific humans or roles who will read/use this artifact.
5. **Timelines need assumptions.** Every date is conditional. State what must be true for the date to hold.

## Rigor Levels

Each skill can be run at different rigor levels depending on the context:

- **FULL** (default): Complete workflow, every section, maximum depth. For important features, exec-facing artifacts, or when you're unsure of the scope.
- **LEAN**: Core sections only, skip nice-to-haves. For small features, internal-only artifacts, or when speed matters more than comprehensiveness.
- **REVIEW**: Apply the skill's analytical framework to an existing artifact. Don't generate — evaluate.

If the user doesn't specify, default to FULL. Ask only if the context is ambiguous.

## Cross-Skill References

pmstack skills are designed to chain:
- `/prd` → `/prd-review` → `/stories` → `/prioritize` → `/sprint` → `/retro` is the full feature lifecycle
- `/prd` → `/metrics` → `/launch` is the strategy-to-execution path
- `/compete` → `/prd` → `/brief --audience exec` is the market-informed product pitch

When a skill's output feeds into another skill, note it: "This PRD is ready for `/stories` to generate the backlog" or "Run `/prd-review` before moving to implementation."

## Skill Chaining — How to Pass Data Between Skills

pmstack skills are designed to chain. Here's how output from one skill feeds into the next:

**In Claude Code (same conversation):**
Skills automatically have access to the full conversation context. When you run `/stories` after `/prd`, the story architect can read the PRD you just generated. No copy-pasting needed — just invoke the next skill.

**In Claude Code (new conversation):**
If starting a fresh conversation, share the previous skill's output:
- Copy the **completion summary** from the previous skill (the table at the bottom)
- Or point to the file if you saved it: `/stories docs/prd-ai-search.md`

**In Claude.ai (each skill is a separate project):**
Copy the relevant output sections from one project's conversation into the next:
- For `/prd` → `/stories`: Copy the full PRD (problem statement through requirements)
- For `/stories` → `/prioritize`: Copy the story list with complexity and priority
- For `/prioritize` → `/sprint`: Copy the stack-ranked output
- For any skill → `/brief`: Copy the completion summary + key findings

**What to share vs. what to skip:**
- **Always share:** Completion summary, success metrics, user definition, anti-goals
- **Usually share:** Detailed requirements, risk register, stack rank
- **Skip:** Process notes, intermediate questions, formatting metadata

## Anti-Patterns — DON'T Do This

- **Template filling.** Don't treat sections as blanks to fill. Each section exists because it forces a specific type of thinking. If you're just populating fields, you're doing it wrong.
- **Premature solutioning.** Don't describe the solution before the problem is crystal clear. Every skill that generates solutions forces problem definition first.
- **Metric theater.** Don't invent metrics to check a box. If you can't measure it today, say so. "We need to instrument X before we can track Y" is a valid answer.
- **Consensus language.** Don't hedge everything. "We might consider potentially exploring..." — just say what you recommend and why.
- **Jargon escalation.** Match the user's language level. If they say "sign-up flow," don't reply with "user acquisition funnel conversion optimization."
