---
id: P01-T16
title: Element view and drawn record
plan_ref: "Phase 1, step 1.9"
requirement: R-102
mode: afk
host: any
blocked_by: [P01-T14, P01-T15]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.9 —"}
  - {path: DEV_PLAN.md, section: "Step 1.16 —"}
  - {path: DEV_PLAN.md, section: "Colour slots per element kind"}
  - {path: design/DECISIONS.md, section: "D-47 —"}
  - {path: design/DECISIONS.md, section: "D-43 —"}
  - {path: design/SPECIFICATION.md, section: "R-102 —"}
  - {path: crates/mutable-gui/src/model/element.rs}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui/src/theme/resolve.rs}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
writes: [crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/view.rs, crates/mutable-gui/src/render/drawn.rs]
tests: [crates/mutable-gui/tests/render_view.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test render_view"
red_check: true
---
## Behaviour

`render::view::ElementView` carries what drawing one element needs: screen `rect`, `scale`,
`&ResolvedTheme`, `VisualState` (`Normal`, `Hover`, `Dragging`, `Focused`), `unbound`,
`missing: Option<String>`, `value`, `modulated`, `value_text`, `caption`, plus `entries:
Vec<String>` and `selected: Option<usize>` (a selector's step labels and current step; page
tabs' page names and current page; empty and `None` otherwise). `render::drawn::DrawnElement`
is the record of one drawn element; `DrawnElement::new(element: &Element, view: &ElementView,
band: Option<(f32, f32)>) -> DrawnElement` builds it (P01-T26 calls it).

## Acceptance

- [ ] `view.slot(&knob, "arc")` is Studio Dark accent-1 (`#FF9F43`); with `colours`
  `{"arc": accent-3}` it is `#FF5C7A`; every slot of a knob, a switch's `thumb` (background) and
  page tabs' `current_text` (text) follow "Colour slots per element kind".
- [ ] For an unbound knob every slot is the disabled colour `#5A5E66`.
- [ ] `view.shape(&knob)` equals the theme's tokens; a knob overriding `knob_style: pointer` and
  `radius: 2` resolves pointer and 2 while the theme says arc and 8 (R-102).
- [ ] `caption_text(element, params: &dyn ParamSource) -> Option<String>` (D-47): caption
  `"Freq"` → `Freq`; caption `""` → `None`; no caption on a knob, fader, switch or selector bound
  to `cutoff` named `Cutoff` → `Cutoff`; a macro → `Macro`; an XY pad → `None`; a knob bound to
  an absent id or to null → `None`.
- [ ] `DrawnElement { id, kind, rect, value, value_text, caption, band, unbound, missing }`
  from a knob's view holds its id, kind `knob`, the view's rect, values, texts and flags, and the
  band passed in.
- [ ] `render/mod.rs` gains `pub mod view;` and `pub mod drawn;`.

## Out of scope

- Drawing any kind (P01-T17 onward); filling views from a parameter source (P01-T26).
