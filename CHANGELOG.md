# Changelog

## v3 (current)
- Fixed the "detailed build prompts produce worse UI" failure mode: build prompts restructured as **experience dense, structure sparse** — detail budget goes to the core interaction; everything else is explicitly fake-able.
- Added a mandatory **Interaction pattern** line to the prototype brief. The pattern is named during sparring with human judgment (e.g. "inline edit, Linear-style"); an un-nameable pattern is treated as a usability-risk signal.
- Added a **tool fork**: self-contained single prompt for Claude artifacts / v0 / Lovable / Bolt; a `DESIGN.md` companion file for Cursor (inline instructions decay over long sessions; a re-read file does not).
- Added a default design-direction block with explicit "nevers", replaceable by the user's own token contract.
- Brief now lists the PRD sections it deliberately does not cover, as a post-validation checklist.

## v2
- Hardened the Phase 0 gate and the anti-pattern self-checks.
- Prototype brief gained kill criterion and success-signal constraints (measurable in a 15-min test with ~5 users).

## v1
- Initial four-phase loop: Frame → Diverge → Attack → Bridge.
