---
id: P01-T03
title: Elements, pages and layout
plan_ref: "Phase 1, step 1.1"
requirement: none
mode: afk
host: any
blocked_by: [P01-T02]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.1 —"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: design/SPECIFICATION.md, section: "Data model"}
  - {path: design/DECISIONS.md, section: "D-47 —"}
  - {path: crates/mutable-gui/src/model/mod.rs}
  - {path: crates/mutable-gui/src/model/layout.rs}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui/tests/model_layout.rs}
writes: [crates/mutable-gui/src/model/mod.rs, crates/mutable-gui/src/model/layout.rs, crates/mutable-gui/src/model/element.rs]
tests: [crates/mutable-gui/tests/model_layout.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test model_layout"
red_check: true
---
## Behaviour

`model::element` holds `Element { id, frame, colours: BTreeMap<String, ColourRole>, shape:
Option<ShapeOverrides>, body: ElementBody }` with one `ElementBody` variant per data-model kind,
each wrapping a body struct with serde derives, plus `Custom(CustomElement { kind, kind_version,
props, status })`, exactly as Step 1.1 lists them. `model::layout` gains
`Page { id, name, elements: Vec<Arc<Element>> }` and `Layout { canvas, grid, pages: Vec<Arc<Page>> }`
(choice 26). Element JSON as a whole is P01-T06's `doc::element`.

## Acceptance

- [ ] `ElementBody::kind_name()` gives `knob`, `fader`, `switch`, `xy_pad`, `macro`, `selector`,
  `menu`, `page_tabs`, `oscilloscope`, `spectrum`, `level_meter`, `gr_meter`, `label`, `panel`,
  `image`, `group` for the 16 built-in bodies and `org.vendor.wavetable` for a custom element of
  that kind.
- [ ] Body structs: `Knob { binding: None, caption: None }` → `{"binding":null}`; with caption
  `"Cutoff"` → `{"binding":null,"caption":"Cutoff"}`; `Oscilloscope { tap: None, window_ms: 50 }`
  → `{"tap":null,"window_ms":50}`; `Image { asset: None, fit: Contain }` →
  `{"asset":null,"fit":"contain"}`; a `Label` with `tracking: None` and a `Panel` with
  `title: None` omit those keys; a knob body with an extra field fails to deserialize.
- [ ] `MenuAction::OpenPage(id)` ↔ `{"open_page":"<id>"}`; `MenuAction::Set { param: "mode", step: 2 }`
  ↔ `{"set":{"param":"mode","step":2}}`.
- [ ] Orientation `vertical`/`horizontal`, Presentation `segments`/`dropdown`, Align
  `left`/`centre`/`right`, Fit `contain`/`cover`/`stretch`; each derives
  `Debug, Clone, Copy, PartialEq, Eq` (later tickets take them by value).
- [ ] `ShapeOverrides` (radius, border, knob_style, track_thickness, handle_size; `u32` except
  `knob_style`) with every field `None` → `{}`; with `knob_style: Some(Pointer)` →
  `{"knob_style":"pointer"}`.
- [ ] A group of two knobs: `count()` 3, `depth()` 2; a knob: 1 and 1; a group holding a group
  holding a knob: depth 3.
- [ ] `Layout::element_count()` of two pages, one holding two knobs and one holding a group of two
  knobs, a label and a panel, is 7.
- [ ] `CustomStatus` (`Known`, `Unknown`) has no serde derive; `model/mod.rs` gains `pub mod element;`.

## Out of scope

- Encoding a whole element or page (P01-T06); value ranges (Phase 2).
