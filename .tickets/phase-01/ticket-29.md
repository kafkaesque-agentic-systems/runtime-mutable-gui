---
id: P01-T29
title: Window size kept
plan_ref: "Phase 1, step 1.18"
requirement: R-060, R-061
mode: afk
host: any
blocked_by: [P01-T28]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.18 —"}
  - {path: design/SPECIFICATION.md, section: "R-060 —"}
  - {path: design/SPECIFICATION.md, section: "R-061 —"}
  - {path: crates/mutable-gui/src/editor/mod.rs}
  - {path: crates/mutable-gui/src/editor/defaults.rs}
  - {path: crates/mutable-gui/src/render/canvas.rs}
  - {path: crates/mutable-gui/src/persist.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
writes: [crates/mutable-gui/src/editor/mod.rs]
tests: [crates/mutable-gui/tests/editor_window.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test editor_window --test editor_defaults --test editor_perform --test editor_draw"
red_check: true
---
## Behaviour

`EditorState::window(&self) -> WindowSize` reports the window size of the instance state, and
`window_resized(&mut self, WindowSize)` stores it there and publishes. The adapter opens the
window at `window()` (P01-T35).

## Acceptance

- [ ] R-060: after `resolve`, `window_resized(900 × 300)` → `window()` is 900 × 300 and the
  cell decodes with window 900 × 300; after `editor_closed` and `editor_opened` `window()` is
  still 900 × 300.
- [ ] R-061: a new instance over 17 floats (generated canvas 752 × 436) reports `window()`
  752 × 436, its canvas size.
- [ ] A cell preloaded with window 900 × 520 reports 900 × 520 after `resolve`.

## Out of scope

- Clamping host requests: the host clamps through the resize hint (P01-T35); `window_for_request`
  stays the pure rule of R-059 (P01-T14).
