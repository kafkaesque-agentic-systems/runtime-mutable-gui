---
id: P01-T41
title: README at Phase 1 truth
plan_ref: "Phase 1, step 1.28"
requirement: none
mode: afk
host: any
blocked_by: [P01-T40]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.28 —"}
  - {path: README.md}
  - {path: docs/RUNBOOK.md, section: "2. Build, run, install"}
writes: [README.md]
tests: []
verify: "grep -q 'Bitwig' README.md && grep -q 'Plug-Ins/CLAP' README.md && ! grep -q '[<][<]' README.md"
red_check: false
---
## Behaviour

`README.md`'s quick start continues past the bundle: copying
`target/bundled/mutable-gui-reference.clap` to `~/Library/Audio/Plug-Ins/CLAP/`, rescanning in
Bitwig and inserting Reference FX on a track, which opens on its generated pages. The status
section says Phase 1 is built.

## Acceptance

- [ ] The quick start names `~/Library/Audio/Plug-Ins/CLAP/` and Bitwig, with the exact commands.
- [ ] The status section names what Phase 1 delivers: the generated default, perform controls
  (knobs, switches, dropdowns, page tabs), the menu button with the page list, scaling 0.5–4.0,
  and state kept in the project.
- [ ] Only the adapter's `MutableGui` and `PersistedUi` are documented as API (DEV_PLAN "Core
  public surface"); no `<<` placeholder remains.

## Out of scope

- The other documents (P01-T42 to P01-T45).
