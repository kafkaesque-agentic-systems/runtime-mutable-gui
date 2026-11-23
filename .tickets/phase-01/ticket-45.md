---
id: P01-T45
title: Changelog at Phase 1 truth
plan_ref: "Phase 1, step 1.28"
requirement: none
mode: afk
host: any
blocked_by: [P01-T40]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.28 —"}
  - {path: CHANGELOG.md}
writes: [CHANGELOG.md]
tests: []
verify: "grep -qi 'generated default' CHANGELOG.md && grep -qi 'persist' CHANGELOG.md && ! grep -q '[<][<]' CHANGELOG.md"
red_check: false
---
## Behaviour

`CHANGELOG.md`'s Unreleased section records what Phase 1 added.

## Acceptance

- [ ] Under "Added": the generated default layout (S-13); perform controls (knob drag, switch,
  dropdown and segmented selectors, page tabs) sending one host gesture each; the menu button
  with the page list; uniform scaling 0.5–4.0 with bars; layout, theme, current page and window
  size persisted in the project; Reference FX with 63 parameters and its DSP.
- [ ] No `<<` placeholder remains.

## Out of scope

- The other documents (P01-T41 to P01-T44).
