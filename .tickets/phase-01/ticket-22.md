---
id: P01-T22
title: Binding range mapping
plan_ref: "Phase 1, step 1.14"
requirement: R-033
mode: afk
host: any
blocked_by: [P01-T21]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.14 —"}
  - {path: design/SPECIFICATION.md, section: "R-033 —"}
  - {path: crates/mutable-gui/src/lib.rs}
  - {path: crates/mutable-gui/src/model/layout.rs, lines: "1-80"}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/perform/mod.rs, crates/mutable-gui/src/perform/binding.rs]
tests: [crates/mutable-gui/tests/perform_binding.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test perform_binding"
red_check: true
---
## Behaviour

`perform::binding::travel_to_normalized(&Binding, t: f32) -> f32` maps a control's travel
(0–1, clamped) onto the binding's range: `min + (max − min)·t`, or `max − (max − min)·t` when
reversed. `perform::binding::normalized_to_travel(&Binding, v: f32) -> f32` is its inverse,
clamped to 0–1.

## Acceptance

- [ ] R-033: range 0.25–0.75 reversed: t = 1.0 → 0.25, t = 0.0 → 0.75, t = 0.5 → 0.5.
- [ ] Range 0.25–0.75 not reversed: t = 1.0 → 0.75, t = 0.0 → 0.25; t = 1.5 → 0.75 and
  t = −0.2 → 0.25 (clamped).
- [ ] `normalized_to_travel`: 0.5 → 0.5 and 0.9 → 1.0 (clamped) on 0.25–0.75; 0.25 → 1.0 on
  0.25–0.75 reversed; the 0–1 binding is the identity both ways.
- [ ] `lib.rs` gains only `pub mod perform;`; `perform/mod.rs` only `pub mod binding;`.

## Out of scope

- Gestures (P01-T23) and drag rules (P01-T24).
