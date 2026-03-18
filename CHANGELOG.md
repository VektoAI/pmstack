# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] - 2026-03-18

### Added
- `/retro` — Retrospective Facilitator mode with 4 formats (Start/Stop/Continue, 4Ls, Mad/Sad/Glad, Sailboat), theme analysis, recurring theme detection, and action items with owners
- `--refine` mode for `/prioritize` — re-score existing prioritized lists with updated data, showing rank movement and score deltas
- `--audience` flag documentation for `/brief` — explicit flag syntax for jumping to EXEC, BOARD, TEAM, STATUS, or EMAIL mode
- `shared/glossary.md` — PM framework glossary defining RICE, ICE, MoSCoW, Kano, INVEST, JTBD, Pyramid Principle, RACI, North Star, and more
- Skill chaining guidance in shared preamble — how to pass data between skills in Claude Code and Claude.ai

## [1.0.0] - 2026-03-18

### Added
- Initial release of pmstack with 9 PM workflow skills
- `/prd` — Product Strategist mode for PRD writing (FULL, LEAN, ONE-PAGER modes)
- `/prd-review` — Chief Product Officer mode for rigorous PRD review
- `/stories` — Story Architect mode for epic and user story generation
- `/prioritize` — Prioritization Analyst mode (RICE, ICE, MoSCoW, Kano, Weighted Scoring)
- `/sprint` — Sprint Captain mode for capacity-aware sprint planning
- `/brief` — Comms Strategist mode (EXEC, BOARD, TEAM, STATUS, EMAIL)
- `/compete` — Competitive Intel mode with battlecards and positioning maps
- `/launch` — Launch Commander mode (MAJOR, STANDARD, MINOR tiers)
- `/metrics` — Metrics Architect mode with North Star framework
- Shared preamble with context gathering, AskUserQuestion format, and anti-patterns
- README with install instructions for Claude Code and Claude.ai
- ARCHITECTURE.md documenting design decisions and cognitive mode theory
