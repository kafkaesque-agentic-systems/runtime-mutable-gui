---
id: P01-T19
title: Label and panel drawing
plan_ref: "Phase 1, step 1.12"
requirement: none
mode: afk
host: mac
blocked_by: [P01-T18]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.12 —"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: design/ui/kit.js, lines: "298-308"}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/render/view.rs}
  - {path: crates/mutable-gui/src/render/knob.rs}
  - {path: crates/mutable-gui/src/theme/resolve.rs}
  - {path: crates/mutable-gui/src/model/element.rs}
  - {path: crates/mutable-gui/tests/render_switch_selector.rs}
writes: [crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/label.rs, crates/mutable-gui/src/render/panel.rs]
tests: [crates/mutable-gui/tests/render_decor.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test render_decor"
red_check: true
---
## Behaviour

`render::label::draw` draws a label's text in `mg-body`, `mg-heading` or `mg-value` at `size`
canvas units times scale, aligned left, centre or right in its frame, with letter spacing
`tracking`, in its `text` slot. `render::panel::draw` fills the frame with the theme's fill for
the panel's `surface` (`view.theme.fill(surface)`, P01-T15), draws the `outline` border at the theme's border width and radius, and
the `title` upper-cased at (12, 20) in `mg-heading` 10.5 units in the `title` slot.

## Acceptance

- [ ] `label::font_id(typeface, size, scale)` gives family `mg-heading` for heading at
  `size × scale` points (14 at scale 2 → 28), `mg-body` for body, `mg-value` for value.
- [ ] A panel whose surface fill is `{"solid": "surface"}` is filled with the surface colour.
- [ ] Studio Dark picture `label-panel` (240 × 200) through `snapshot_on_macos`, fonts installed
  first: a heading label `REFERENCE FX` (size 15, tracking 2) above a 240 × 160 panel titled
  `Filter`.
- [ ] A colour scan in the test (no `Color32::from_`, no `Color32::` constant) passes over
  `src/render/label.rs` and `src/render/panel.rs` and rejects the probe `Color32::WHITE`.
- [ ] `render/mod.rs` gains `pub mod label;` and `pub mod panel;`.

## Out of scope

- Gradient, grain and image fills (Phase 9; the built-in themes use only solid fills, choice 18).
- Page tabs and the dispatch (P01-T20).
