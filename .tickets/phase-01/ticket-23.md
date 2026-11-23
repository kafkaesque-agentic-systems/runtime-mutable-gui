---
id: P01-T23
title: Gesture tracker
plan_ref: "Phase 1, step 1.14"
requirement: none
mode: afk
host: any
blocked_by: [P01-T22]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.14 —"}
  - {path: design/ARCHITECTURE.md, section: "I-04"}
  - {path: design/SPECIFICATION.md, section: "R-025 —"}
  - {path: crates/mutable-gui/src/perform/mod.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
writes: [crates/mutable-gui/src/perform/mod.rs, crates/mutable-gui/src/perform/gesture.rs]
tests: [crates/mutable-gui/tests/perform_gesture.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test perform_gesture"
red_check: true
---
## Behaviour

`perform::gesture::GestureTracker` keeps the set of open parameter ids so that every begin is
matched by exactly one end (I-04): `begin(src: &dyn ParamSource, id)`, `set(src, id, v)`,
`end(src, id)` and `end_all(src)`, used on release and on editor close (R-025).

## Acceptance

- [ ] `begin` twice on `cutoff` records one `Begin("cutoff")`.
- [ ] `set(src, "cutoff", 0.5)` with nothing open records `Begin("cutoff")` then
  `Set("cutoff", 0.5)`; a second `set` records one more `Set` and no `Begin`.
- [ ] `end` of an open id records `End` once; `end` of an id that is not open records nothing.
- [ ] With `resonance` and `cutoff` open, `end_all` records `End("cutoff")` then
  `End("resonance")` (sorted), each once; a second `end_all` records nothing.
- [ ] `perform/mod.rs` gains `pub mod gesture;`.

## Out of scope

- Which input opens a gesture (P01-T28).
