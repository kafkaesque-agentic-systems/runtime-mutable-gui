---
id: P01-T26
title: Editor draws the current page
plan_ref: "Phase 1, step 1.16"
requirement: R-026, R-031, R-032
mode: afk
host: any
blocked_by: [P01-T09, P01-T20, P01-T22]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.16 —"}
  - {path: DEV_PLAN.md, section: "Core public surface"}
  - {path: design/SPECIFICATION.md, section: "R-026 —"}
  - {path: design/SPECIFICATION.md, section: "R-031 —"}
  - {path: design/DECISIONS.md, section: "D-28 —"}
  - {path: crates/mutable-gui/src/lib.rs}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/render/view.rs}
  - {path: crates/mutable-gui/src/render/drawn.rs}
  - {path: crates/mutable-gui/src/render/canvas.rs}
  - {path: crates/mutable-gui/src/persist.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui/src/model/instance.rs}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/editor/mod.rs]
tests: [crates/mutable-gui/tests/editor_draw.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test editor_draw"
red_check: true
---
## Behaviour

`editor::EditorConfig { plugin_name, clap_id, plugin_version, embedded_default: Option<&'static
[u8]>, menu_corner: Corner, design_mode_enabled: bool }`, `Corner` (`TopLeft`, `TopRight`,
`BottomLeft`, `BottomRight`), `EditorState::new(config, cell: Arc<StateCell>)`,
`frame(&mut self, ui: &mut egui::Ui, params: &dyn ParamSource)`, `drawn(&self) -> &[DrawnElement]`
and `editor_opened(&mut self)`. `frame` installs fonts once per `egui::Context` (again after
`editor_opened`), fills the window with the theme's background, fits the canvas, clips to it,
and draws the current page back to front through `render::draw_element` with views built from
`params` (base, modulated, `format` text, caption, selector entries, page-tab names), recording
one `DrawnElement` per element. It calls what earlier tickets made: `theme::fonts::install`,
`theme::builtin(BuiltinTheme::StudioDark)`, `theme::resolve::ResolvedTheme::new`,
`render::canvas::CanvasTransform::fit`, `render::knob::model` (the band),
`render::selector::entries`, `render::draw_element`, `DrawnElement::new`. Interim document: while the editor holds none, `frame`
generates it with `generate::layout(plugin_name, params.params())`, Studio Dark, no assets, the
first page current and `initial_window(canvas)` (P01-T27 refines it).

## Acceptance

- [ ] A fresh harness over one float `freq` (name `Freq`) draws its first frame without panic;
  `drawn()` kinds are `["label", "page_tabs", "knob"]`.
- [ ] The generated canvas is 752 × 204. In a 752 × 204 window the knob's rect is
  (32, 72)–(104, 172); in 1,504 × 408 it is (64, 144)–(208, 344); in 752 × 304 it is
  (32, 122)–(104, 222).
- [ ] R-026: a formatter returning `440 Hz` at 0.5 and base 0.5 → the knob's `value` 0.5,
  `value_text` `440 Hz`, `caption` `Freq`.
- [ ] R-031: `set_base("freq", 0.25)` between frames → the next frame's knob `value` is 0.25.
- [ ] R-032: base 0.5 and `set_modulated("freq", 0.75)` → the knob's `band` is `Some((0.5, 0.75))`.
- [ ] A 3-value enum's dropdown is recorded with kind `selector`, caption `None` (caption `""`).
- [ ] After `editor_opened()` the next frame draws without panic in a new harness context.
- [ ] `Corner` derives `Debug, Clone, Copy, PartialEq, Eq`; `EditorState` is `Send` (a
  compile-time assertion in the test: the adapter's egui app must be `Send`).
- [ ] `lib.rs` gains only `pub mod editor;`.

## Out of scope

- Input (P01-T28); the state cell and publishing (P01-T27); the menu button (P01-T30, P01-T31).
