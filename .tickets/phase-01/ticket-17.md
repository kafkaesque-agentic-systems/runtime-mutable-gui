---
id: P01-T17
title: Knob drawing and state marks
plan_ref: "Phase 1, step 1.10"
requirement: R-032
mode: afk
host: mac
blocked_by: [P01-T16]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.10 —"}
  - {path: DEV_PLAN.md, section: "Test commands"}
  - {path: design/SPECIFICATION.md, section: "R-032 —"}
  - {path: design/ui/kit.js, lines: "1-20"}
  - {path: design/ui/kit.js, lines: "89-150"}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/render/view.rs}
  - {path: crates/mutable-gui/src/theme/resolve.rs}
  - {path: crates/mutable-gui/src/theme/fonts.rs}
  - {path: crates/mutable-gui/src/theme/builtin.rs}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
writes: [crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/knob.rs, crates/mutable-gui/src/render/state.rs]
tests: [crates/mutable-gui/tests/render_knob.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test render_knob"
red_check: true
---
## Behaviour

`render::knob::draw(painter, element, view)` draws a knob as kit.js `knob()` does, in the three
knob styles, with the caption and value line in the bottom 30 canvas units;
`render::knob::model(element, view) -> KnobModel { value_angle, band }` is its testable
geometry. `render::state` draws the focus outline, the unbound dashed outline and the value
bubble, as Step 1.10 gives them. Every colour comes from `view.slot` or the theme's roles.
Pictures are written once with `UPDATE_SNAPSHOTS=1` and then compared; they land through
`scope_allow`.

## Acceptance

- [ ] `model`: `value_angle` in degrees is 135 at value 0, 270 at 0.5, 405 at 1.
- [ ] R-032: base 0.4 with modulated 0.6 gives `band == Some((0.4, 0.6))`; no modulation, or a
  modulated value equal to the base, gives `None`.
- [ ] The dial is `min(w, h − 30)` canvas units times `scale`; the caption is 11 units in
  `mg-body` (`caption` slot), the value line 10.5 units in `mg-value` (`value` slot); an unbound
  knob shows its missing id on the value line.
- [ ] Studio Dark pictures through `snapshot_on_macos`, fonts installed first: `knob-arc`,
  `knob-pointer`, `knob-filled` (each 72 × 100, value 0.62, caption `Cutoff`, value `1.24 kHz`,
  the style set by the element's `knob_style` override); `knob-states` (216 × 124, three knobs
  at y = 24: focused, dragging with its bubble showing `1.24 kHz`, and unbound with missing id
  `env_amount`).
- [ ] Focus outline: focus role, 2 px, 3 units outset, radius 6. Unbound outline: disabled role,
  dashes 4 and 3. Bubble: text-role box, background-role text, 18 units high, 4 above the dial.
- [ ] A scan in the test reads `src/render/knob.rs` and `src/render/state.rs` and finds no
  `Color32::from_` and no `Color32::` constant (`Color32::[A-Z]`); the same scan rejects the
  probe string `Color32::from_rgb(1, 2, 3)`.
- [ ] `render/mod.rs` gains `pub mod knob;` and `pub mod state;`.

## Out of scope

- Input (P01-T24, P01-T28); other kinds (P01-T18 to P01-T20).
