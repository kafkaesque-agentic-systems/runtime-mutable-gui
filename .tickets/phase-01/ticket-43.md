---
id: P01-T43
title: Runbook at Phase 1 truth
plan_ref: "Phase 1, step 1.28"
requirement: none
mode: afk
host: any
blocked_by: [P01-T40]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.28 —"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: docs/RUNBOOK.md}
writes: [docs/RUNBOOK.md]
tests: []
verify: "grep -qi 'resiz' docs/RUNBOOK.md && grep -q 'persisted' docs/RUNBOOK.md && grep -q '0[.]5' docs/RUNBOOK.md && ! grep -q '[<][<]' docs/RUNBOOK.md"
red_check: false
---
## Behaviour

`docs/RUNBOOK.md` tells the owner how to install the bundle in Bitwig, how the window resizes,
and where an instance's state lives.

## Acceptance

- [ ] Installing: the bundle, copy and Bitwig rescan commands, and how to tell Reference FX
  loaded (it opens on the generated `Reference FX` page in Studio Dark).
- [ ] Resizing: the window scales the canvas from 0.5 to 4.0 with bars; a new instance opens at
  the canvas size; the size is kept per instance.
- [ ] State: the instance state is saved in the Bitwig project under the persisted-field key
  `mutable-gui`; a saved string that cannot be read is kept unchanged (until Phase 2 adds the
  notice). No `<<` placeholder remains.

## Out of scope

- The other documents (P01-T41, P01-T42, P01-T44, P01-T45).
