# PM Framework Glossary

Quick reference for frameworks and concepts used across pmstack skills.

---

## Prioritization Frameworks

**RICE** — Reach, Impact, Confidence, Effort. Quantitative scoring framework where each feature is scored on four dimensions and ranked by (Reach x Impact x Confidence) / Effort. Best for data-informed backlogs. Used in `/prioritize`.

**ICE** — Impact, Confidence, Ease. Simplified version of RICE. Each dimension scored 1-10, multiplied together. Best for quick ranking sessions where precision isn't critical. Used in `/prioritize`.

**MoSCoW** — Must have, Should have, Could have, Won't have. Categorical prioritization for scope negotiation. Forces explicit decisions about what's non-negotiable vs. deferrable. MUST items should be ≤60% of total effort. Used in `/prioritize`.

**Kano Model** — Classifies features by their relationship to user satisfaction: Basic (expected — absence disappoints), Performance (more is better — linear), Excitement (unexpected delight), Indifferent (users don't care), Reverse (some users dislike). Used in `/prioritize`.

**Weighted Scoring** — Custom criteria with percentage weights that sum to 100%. Each item scored 1-5 on each criterion. Most flexible framework — define your own dimensions. Used in `/prioritize`.

---

## Product Frameworks

**INVEST** — Independent, Negotiable, Valuable, Estimable, Small, Testable. Quality criteria for user stories. A story that fails any dimension should be rewritten or split. Used in `/stories`.

**Jobs to be Done (JTBD)** — Framework for understanding user motivation. Users "hire" products to make progress in their lives. Focus on the job (the progress), not the product (the tool). Originated by Clayton Christensen. Used in `/prd`.

**The Mom Test** — Rob Fitzpatrick's framework for customer conversations. Don't ask "Would you use this?" (people are polite). Instead ask "How do you solve this today?" (reveals truth). Used in `/prd`.

---

## Communication Frameworks

**Pyramid Principle** — Barbara Minto's framework for business communication. Lead with the conclusion, then support with evidence. Not "A, B, C, therefore X" — instead "X, because A, B, C." Used in `/brief`.

**RACI** — Responsible (does the work), Accountable (owns the outcome), Consulted (provides input), Informed (kept in the loop). Matrix for clarifying roles across activities. Used in `/launch`.

---

## Metrics Concepts

**North Star Metric** — The single metric that best captures the value your product delivers to users. Not revenue (that's an output of value), not DAU (too broad). One metric, reviewed frequently, that drives decisions. Used in `/metrics`.

**Input vs. Output Metrics** — Input metrics are things you can directly influence (feature adoption, onboarding completion). Output metrics are results (revenue, retention, NPS). You need both, but inputs tell you WHY outputs move. Used in `/metrics`.

**Guardrail Metrics** — Metrics that should NOT get worse when you optimize your primary metrics. Prevent unintended consequences. Example: optimizing search speed shouldn't degrade search quality. Used in `/metrics`, `/prd`.

**Leading vs. Lagging Indicators** — Leading indicators give early signal (Day 1 activation). Lagging indicators confirm results after time passes (90-day retention). Leading indicators let you course-correct weeks earlier. Used in `/metrics`.

---

## Process Concepts

**Sprint Goal** — A single sentence describing the outcome a sprint will deliver, stated in user terms. Not "complete 8 stories" — "users can search docs in natural language." The team uses this to make trade-offs during the sprint. Used in `/sprint`.

**Rigor Levels** — pmstack supports three levels across all skills: FULL (complete workflow, maximum depth), LEAN (core sections only), REVIEW (evaluate existing artifacts). Default is FULL. Defined in the shared preamble.

**Anti-Goals** — Things explicitly NOT in scope. For every feature in scope, name a natural adjacent feature that is OUT of scope. This is the most underrated section of a PRD — it prevents scope from expanding 3x. Used in `/prd`.
