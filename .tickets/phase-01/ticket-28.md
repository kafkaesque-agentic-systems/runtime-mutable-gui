---
id: P01-T28
title: Perform-mode input in the editor
plan_ref: "Phase 1, step 1.16"
requirement: R-014, R-015, R-018, R-020, R-022, R-023, R-024, R-025
mode: afk
host: any
blocked_by: [P01-T27, P01-T25]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.16 —"}
  - {path: DEV_PLAN.md, section: "Guards"}
  - {path: design/SPECIFICATION.md, section: "R-023 —"}
  - {path: design/SPECIFICATION.md, section: "R-024 —"}
  - {path: design/SPECIFICATION.md, section: "R-025 —"}
  - {path: design/ARCHITECTURE.md, section: "I-04"}
  - {path: crates/mutable-gui/src/editor/mod.rs}
  - {path: crates/mutable-gui/src/perform/mod.rs}
  - {path: crates/mutable-gui/src/perform/gesture.rs}
  - {path: crates/mutable-gui/src/perform/knob.rs}
  - {path: crates/mutable-gui/src/perform/stepped.rs}
  - {path: crates/mutable-gui/src/perform/page_tabs.rs}
  - {path: crates/mutable-gui/src/render/canvas.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
  - {path: crates/mutable-gui/tests/editor_defaults.rs}
writes: [crates/mutable-gui/src/perform/mod.rs, crates/mutable-gui/src/editor/mod.rs]
tests: [crates/mutable-gui/tests/editor_perform.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test editor_perform --test editor_defaults --test editor_draw"
red_check: true
---
## Behaviour

`perform::frame` routes a primary press on the topmost control under the pointer, in canvas
units through `perform::binding::travel_to_normalized` and `normalized_to_travel`: knob drags (begin on press, a set per move, `end_all` on
release), switch clicks, segment clicks, dropdown selectors (a popup `egui::Area` listing the
entries; choosing one sets it) and page tabs (`set_current_page`). Each click change is begin,
one set, end. `EditorState::editor_closed(&mut self, params: &dyn ParamSource)` ends every open
gesture; `editor_opened` keeps the document and the current page. GD-7: a control ignores input
for a parameter the plugin does not have.

## Acceptance

- [ ] R-015, R-023: one float `cutoff` at 0.2 (canvas 752 × 204) in a 752 × 204 harness; a
  drag from (68, 122) up 100 px sets it to 0.7 ± 0.005 and records `Begin`, one or more `Set`,
  `End`, nothing after.
- [ ] In a 1,504 × 408 window the same knob needs 200 px up for the same 0.7 (canvas units).
- [ ] R-033: a preloaded knob bound 0.25–0.75 reversed to a float at 0.75: a drag up 200
  canvas units sets 0.25 ± 0.005.
- [ ] R-018, R-024: a switch on boolean `key_track` at 0: one click records exactly
  `[Begin, Set(1.0), End]`; a second click sets 0.0.
- [ ] R-020: a dropdown on an enum `Sine`, `Saw`, `Square` at 0: clicking it opens a popup whose
  entries kittest finds by label; clicking `Square` records exactly `[Begin, Set(1.0), End]`
  and closes the popup.
- [ ] A preloaded segmented selector on a 4-value enum (160 × 28): clicking the third segment
  records `[Begin, Set(2/3), End]`.
- [ ] R-022: clicking the second tab of a three-page instance makes it current and the cell
  decodes with that `current_page`.
- [ ] R-025: `editor_closed` while the knob is held records one `End("cutoff")`.
- [ ] R-014: page 2 current, `editor_closed` then `editor_opened` → the next frame draws page 2.
- [ ] Two overlapping knobs: a press in the overlap moves only the later (top) one; a press on a
  label records nothing.
- [ ] GD-7 (Step 1.16 Guards): dragging a preloaded knob bound to `absent`, and clicking a
  switch whose binding is null, record nothing.

## Out of scope

- Fine drag, keyboard and the control menu (Phase 4); the menu button (P01-T30, P01-T31).
