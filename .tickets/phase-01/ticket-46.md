---
id: P01-T46
title: Phase 1 check sheet
plan_ref: "Phase 1, step 1.29"
requirement: none
mode: afk
host: any
blocked_by: [P01-T41, P01-T43]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.29 —"}
  - {path: DEV_PLAN.md, section: "Step 1.30 —"}
  - {path: DEV_PLAN.md, section: "Phase 1 —"}
writes: [docs/qa/phase-01.md]
tests: []
verify: "grep -q '^Signed off: no' docs/qa/phase-01.md && grep -c '^Result: not run' docs/qa/phase-01.md | grep -q '^7$'"
red_check: false
---
## Behaviour

`docs/qa/phase-01.md` is the owner's check sheet for Phase 1: seven numbered checks in Bitwig
5.3.13 on macOS 26.7.1, each followed by a line `Result: not run`, and a last line
`Signed off: no`.

## Acceptance

- [ ] The seven checks, in this order: (1) Reference FX opens on the generated `Reference FX`
  page in Studio Dark; (2) dragging Cutoff records one undoable edit in Bitwig's history; (3)
  the Key Track switch and the Mode dropdown change their parameters; (4) Bitwig automation of
  Cutoff moves the knob while playing; (5) resizing the window to its smallest and largest stops
  at scales 0.5 and 4 with bars; (6) saving, closing and reopening the project shows the same
  page and window size; (7) the S-13 picture `.tickets/.work/ui-compare/S-13.png` matches the mockup.
- [ ] Each check says where to look and what counts as a pass; the sheet points to `README.md`
  and `docs/RUNBOOK.md` for installing.
- [ ] Exactly seven lines `Result: not run`; the last line is `Signed off: no`.

## Out of scope

- Performing the checks (P01-T47).
