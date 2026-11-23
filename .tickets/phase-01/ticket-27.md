---
id: P01-T27
title: Defaults at first open and publication
plan_ref: "Phase 1, step 1.17"
requirement: R-112
mode: afk
host: any
blocked_by: [P01-T26, P01-T06]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.17 —"}
  - {path: design/SPECIFICATION.md, section: "R-112 —"}
  - {path: design/ARCHITECTURE.md, section: "I-16"}
  - {path: design/DECISIONS.md, section: "D-26 —"}
  - {path: crates/mutable-gui/src/editor/mod.rs}
  - {path: crates/mutable-gui/src/persist.rs}
  - {path: crates/mutable-gui/src/doc/mod.rs}
  - {path: crates/mutable-gui/src/render/drawn.rs}
  - {path: crates/mutable-gui/src/model/instance.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
  - {path: crates/mutable-gui/tests/editor_draw.rs}
writes: [crates/mutable-gui/src/editor/mod.rs, crates/mutable-gui/src/editor/defaults.rs]
tests: [crates/mutable-gui/tests/editor_defaults.rs, crates/mutable-gui/tests/editor_draw.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test editor_defaults --test editor_draw"
red_check: true
---
## Behaviour

`EditorState::resolve(&mut self, infos: &[ParamInfo])` resolves the document once per
instance; the first `frame` calls it with `params.params()`. An empty cell gives the developer
default: the generated layout with Studio Dark, no assets, the first page, `initial_window` of
its canvas, encoded and `StateCell::publish`ed (R-112). A string is decoded with
`doc::decode_instance`; one that fails gives the generated default and is kept with
`StateCell::keep_unreadable` (owner, 2026-11-23). At the start of every frame a changed
`generation()` decodes again: an unreadable new string is kept the same way, and a readable one
replaces the document and, if the cell was kept, calls `discard_kept` (as Step 2.15 states). `EditorState::set_current_page(PageId)` makes a page current and
publishes; every later page or window change publishes.

## Acceptance

- [ ] R-112: before any frame `cell.load()` is `""`; after the first frame it decodes to the
  generated layout, Studio Dark, no assets, the first page and window 752 × 204 (one float).
- [ ] A cell preloaded with an encoded two-page instance (second page current, window 900 ×
  520) draws the second page's elements, and its string is unchanged after the frame.
- [ ] `store_incoming` of another encoded instance between frames → the next frame draws it.
- [ ] `set_current_page(second)` → `cell.load()` decodes with `current_page` the second page.
- [ ] A cell holding `not json` → the generated default is drawn, `cell.is_kept()` is true,
  and `cell.load()` stays `not json`, also after `set_current_page`.
- [ ] After a good first frame, `store_incoming("not json")` and a frame → `is_kept()` true, and a
  later `set_current_page` leaves `load()` at `not json`; then `store_incoming` of an encoded
  instance and a frame → it is drawn, `is_kept()` is false, and `set_current_page` publishes.
- [ ] A preloaded knob bound to `absent` → drawn `unbound` true, `missing` `Some("absent")`; a
  knob whose binding is null → `unbound` true, `missing` `None`.
- [ ] A second `resolve` call changes nothing; the `editor_draw.rs` tests still pass.

## Out of scope

- The embedded default and the unreadable-state notice (Steps 2.11–2.14); input (P01-T28).
