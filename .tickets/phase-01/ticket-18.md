---
id: P01-T18
title: Switch and selector drawing
plan_ref: "Phase 1, step 1.11"
requirement: R-020
mode: afk
host: mac
blocked_by: [P01-T17]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.11 —"}
  - {path: DEV_PLAN.md, section: "Icons"}
  - {path: design/SPECIFICATION.md, section: "R-020 —"}
  - {path: design/ui/kit.js, lines: "1-20"}
  - {path: design/ui/kit.js, lines: "182-225"}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/render/view.rs}
  - {path: crates/mutable-gui/src/render/knob.rs}
  - {path: crates/mutable-gui/src/render/state.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
  - {path: crates/mutable-gui/tests/render_knob.rs}
writes: [crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/switch.rs, crates/mutable-gui/src/render/selector.rs]
tests: [crates/mutable-gui/tests/render_switch_selector.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test render_switch_selector"
red_check: true
---
## Behaviour

`render::switch::draw(painter, element, view)` draws kit.js `toggle()`: a pill track in `on` or
`off` with `outline`, the thumb in `thumb`, the caption to its right in `caption`.
`render::selector::draw(painter, element, view)` draws `segments` (equal segments, the
`view.selected` one filled `selected` with `selected_text`, the others `text` on `background`
with `outline`) and `dropdown` (a field with the selected entry and an `ICON_EXPAND_MORE`
chevron), its labels from `view.entries`. `render::selector::entries(info: &ParamInfo, params:
&dyn ParamSource) -> Vec<String>` gives the plugin's text for each step value (R-020); P01-T26
fills views with it.

## Acceptance

- [ ] `entries` for an enum `Sine`, `Saw`, `Square` is `["Sine", "Saw", "Square"]`; for a
  boolean it is `["Off", "On"]` (the fake's texts at 0.0 and 1.0).
- [ ] Studio Dark pictures through `snapshot_on_macos`, fonts installed first: `switch`
  (140 × 28, on, caption `Key track`), `selector-segments` (160 × 28, entries `LP`, `BP`, `HP`,
  `Notch`, the second selected), `selector-dropdown` (80 × 26, `Saw` selected).
- [ ] Picture `controls-unbound` (160 × 64): an unbound switch above an unbound segmented
  selector, every slot in the disabled colour.
- [ ] The test's colour scan (as in `render_knob.rs`) finds no `Color32::from_` or `Color32::`
  constant in `src/render/switch.rs` and `src/render/selector.rs`.
- [ ] `render/mod.rs` gains `pub mod switch;` and `pub mod selector;`.

## Out of scope

- The dropdown's popup list and clicks (P01-T28).
