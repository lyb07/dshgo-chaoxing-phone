# Changelog

## 0.4.0

- Deduplicated `SKILL.md` capability checks, agent roles, and schema fields, aligning all contracts with `references/phone-contracts.md`.
- Added dual-layout support for both scrollable long-form pages and single-question paginated pages (with answer sheet navigation and last-question submit-button mutation guard).
- Added practical execution optimizations: one-screen dual-purpose reads (`detail=false` by default), auto-skipping already-answered questions, image screenshot recognition before fallback, batching uncertain questions to the end, and automatic breakpoint resume.
- Added final per-question verification covering missed questions, misalignment, and answer save status.
- Added graceful runtime fallbacks for lightweight page fingerprints (when SHA-256 `pageHash` is unavailable) and single-agent execution (when isolated subagents are unavailable).

## 0.3.0

- Added dshgo capability checks and explicit phone-tool contracts.
- Defined deterministic pageHash, collect, and handoff behavior.
- Fixed verified/fillable counting when human-review items exist.
- Added synchronized failure and consensus assertions.
