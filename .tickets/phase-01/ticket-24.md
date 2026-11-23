---
id: P01-T24
title: Knob drag and stepped rules
plan_ref: "Phase 1, step 1.15"
requirement: R-015
mode: afk
host: any
blocked_by: [P01-T23]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.15 —"}
  - {path: design/SPECIFICATION.md, section: "R-015 —"}
  - {path: crates/mutable-gui/src/perform/mod.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui/src/model/element.rs, lines: "1-60"}
writes: [crates/mutable-gui/src/perform/mod.rs, crates/mutable-gui/src/perform/knob.rs, crates/mutable-gui/src/perform/stepped.rs]
tests: [crates/mutable-gui/tests/perform_rules.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test perform_rules"
red_check: true
---
## Behaviour

Pure input rules over canvas units. `perform::knob::drag(start_travel, dy_canvas, fine) -> f32`
adds `−dy / 200` (upward is negative `dy` and increases the value), divided by 10 when `fine`,
clamped to 0–1. `perform::stepped::toggle(info, base) -> f32` returns the other of two values;
`entry_value(info, k) -> f32` is `k / (values − 1)`; `entry_at(rect: egui::Rect, values: u32,
presentation: Presentation, pos: egui::Pos2) -> Option<u32>` hit-tests segments.

## Acceptance

- [ ] `drag(0.2, −100.0, false)` = 0.7; `drag(0.2, −100.0, true)` = 0.25; `drag(0.9, −100.0,
  false)` = 1.0; `drag(0.5, 50.0, false)` = 0.25 (each ± 1e-6).
- [ ] `toggle` of a two-state parameter at 0.0 is 1.0 and at 1.0 is 0.0; toggling twice returns
  to the first value.
- [ ] `entry_value` of a 3-value parameter at k = 2 is 1.0; of a 4-value one at k = 1 is 1/3.
- [ ] `entry_at((0, 0)–(300, 28), 3, Segments, …)`: (10, 14) → 0, (150, 14) → 1, (299, 14) → 2,
  (150, 40) → `None`; with `Dropdown` it is always `None`.
- [ ] `perform/mod.rs` gains `pub mod knob;` and `pub mod stepped;`.

## Out of scope

- Page tabs (P01-T25); routing pointer input to these rules (P01-T28).
