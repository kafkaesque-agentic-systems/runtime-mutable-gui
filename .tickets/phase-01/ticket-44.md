---
id: P01-T44
title: Testing guide at Phase 1 truth
plan_ref: "Phase 1, step 1.28"
requirement: none
mode: afk
host: any
blocked_by: [P01-T40]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.28 —"}
  - {path: DEV_PLAN.md, section: "Test commands"}
  - {path: docs/TESTING.md}
  - {path: examples/reference-plugin/tests/common/mod.rs}
writes: [docs/TESTING.md]
tests: []
verify: "grep -q 'S-13' docs/TESTING.md && grep -q 'reference_fixture' docs/TESTING.md && grep -q 'FakeParamSource' docs/TESTING.md && ! grep -q '[<][<]' docs/TESTING.md"
red_check: false
---
## Behaviour

`docs/TESTING.md` describes the tests Phase 1 added: element snapshot pictures under
`crates/mutable-gui/tests/snapshots/`, screen pictures under
`examples/reference-plugin/tests/snapshots/` (S-13 first), harness tests over
`FakeParamSource`, and reference-fixture tests over `RefParams` and `RecordingGuiContext`.

## Acceptance

- [ ] The categories table gains rows for element pictures, editor harness tests, adapter tests
  with `RecordingGuiContext` and reference-fixture tests, each with an example file and command.
- [ ] A section shows how to write a reference test with `reference_fixture`, `FixtureOptions`
  and `reference_harness`, and how S-13's picture is recorded (`UPDATE_SNAPSHOTS=1` once) and
  compared (`python3 tools/devpipe/run.py ui compare S-13`).
- [ ] It says that snapshot PNGs land through `scope_allow` and that regenerating one to get
  green weakens a test. No `<<` placeholder remains.

## Out of scope

- The other documents (P01-T41 to P01-T43, P01-T45).
