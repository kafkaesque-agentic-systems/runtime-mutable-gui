---
id: P01-T20
title: Page tabs, fallback and the drawing dispatch
plan_ref: "Phase 1, step 1.12"
requirement: R-022
mode: afk
host: mac
blocked_by: [P01-T19]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.12 —"}
  - {path: design/ui/kit.js, lines: "234-247"}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/render/view.rs}
  - {path: crates/mutable-gui/src/render/knob.rs}
  - {path: crates/mutable-gui/src/render/switch.rs}
  - {path: crates/mutable-gui/src/render/selector.rs}
  - {path: crates/mutable-gui/src/render/label.rs}
  - {path: crates/mutable-gui/src/render/panel.rs}
  - {path: crates/mutable-gui/src/model/element.rs}
  - {path: crates/mutable-gui/tests/render_decor.rs}
writes: [crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/page_tabs.rs, crates/mutable-gui/src/render/fallback.rs]
tests: [crates/mutable-gui/tests/render_decor.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test render_decor"
red_check: true
---
## Behaviour

`render::page_tabs::draw` draws one tab per name of `view.entries`, equal widths (horizontal)
or heights (vertical), the `view.selected` tab in `current` with `current_text`, the others in
`text` with `outline`. `render::page_tabs::tab_rects(rect: egui::Rect, count: usize,
orientation: Orientation) -> Vec<egui::Rect>` is that geometry (P01-T25 hit-tests with it).
`render::fallback::draw` draws a dashed outline in text-muted with the kind name.
`render::draw_element(painter: &egui::Painter, element: &Element, view_for: &mut dyn FnMut(&Element) -> ElementView)`
draws knob, switch, selector, label, panel and page tabs with their modules, a group as its
members in order, and every other kind with the fallback, until its own step (3.12, 4.7, 7.7).

## Acceptance

- [ ] `tab_rects` of (0, 0)–(300, 30), 3, horizontal → x ranges 0–100, 100–200, 200–300; of
  (0, 0)–(100, 90), 3, vertical → y ranges 0–30, 30–60, 60–90.
- [ ] `draw_element` on a group holding a label and a fader calls `view_for` for the group, the
  label and the fader in that order (recorded kinds `["group", "label", "fader"]`).
- [ ] Studio Dark picture `label-panel-tabs` (360 × 240) through `snapshot_on_macos`, fonts
  installed first, everything drawn through `draw_element`: a label, a titled panel, three-page
  tabs with the second current, and a fader drawn by the fallback.
- [ ] The test's colour scan (as in P01-T19) passes over `src/render/page_tabs.rs`,
  `src/render/fallback.rs` and `src/render/mod.rs`.
- [ ] `render/mod.rs` gains `pub mod page_tabs;`, `pub mod fallback;` and `draw_element`.

## Out of scope

- Clicking tabs (P01-T25, P01-T28); drawing faders and other kinds properly (later phases).
