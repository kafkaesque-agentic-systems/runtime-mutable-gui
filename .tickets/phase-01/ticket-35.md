---
id: P01-T35
title: Adapter builder and editor
plan_ref: "Phase 1, step 1.23"
requirement: R-059, R-060, R-112
mode: afk
host: any
blocked_by: [P01-T34, P01-T29]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.23 —"}
  - {path: design/SPECIFICATION.md, section: "R-059 —"}
  - {path: design/ARCHITECTURE.md, section: "Boundaries"}
  - {path: crates/mutable-gui-nice/Cargo.toml}
  - {path: crates/mutable-gui-nice/src/lib.rs}
  - {path: crates/mutable-gui-nice/src/params.rs}
  - {path: crates/mutable-gui-nice/src/persist.rs}
  - {path: crates/mutable-gui-nice/tests/params.rs}
  - {path: crates/mutable-gui/src/editor/mod.rs}
  - {path: crates/mutable-gui/src/render/canvas.rs}
writes: [crates/mutable-gui-nice/src/lib.rs, crates/mutable-gui-nice/src/builder.rs, crates/mutable-gui-nice/src/editor.rs]
tests: [crates/mutable-gui-nice/tests/builder.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-nice"
red_verify: "cargo test -p mutable-gui-nice --test builder"
red_check: true
---
## Behaviour

`MutableGui::builder(name, clap_id, version)` with `.embedded_default(&'static [u8])`,
`.menu_corner(Corner)`, `.design_mode(bool)`, `.build() -> MutableGui`; `MutableGui` holds
`Arc<Mutex<EditorState>>` (std, editor and host main thread only, poison recovered with
`PoisonError::into_inner`) and the `Arc<StateCell>`; `config() -> &EditorConfig`, `persisted()`,
`editor(params: Arc<dyn Params>) -> Option<MutableGuiEditor>`. `MutableGuiEditor` implements
nice-plug's `Editor` (`type Handle = EguiEditorHandle`). Its `prepare() -> WindowSize` resolves
with `params::infos(&*params)` under the lock and returns `window()`; `spawn` calls it, builds a
fresh `EguiEditorState::from_size` of that logical size (nice-plug-egui 0.6.0 has no size
setter), and a fresh `create_egui_editor(…)` with `resize_hint_for(canvas)`, kept until the next
spawn. The egui app is a public `MutableGuiApp` (from `MutableGuiEditor::app()`), whose
`NiceEguiApp` methods delegate to `open(source: NiceParamSource)` (then `editor_opened`),
`frame(ui)`, `resize(WindowSize)` (baseview's logical size) and `close()` (`editor_closed`).

## Acceptance

- [ ] `config()` defaults: `Corner::BottomRight`, design mode on; `.menu_corner(TopLeft)` and
  `.design_mode(false)` are kept.
- [ ] `resize_hint_for(752 × 436)`: `can_resize`, both axes, `preserve_aspect_ratio` false, aspect
  1:1, `SizeConstraints::Logical` min 376 × 218, max 3,008 × 1,744. R-059:
  `resize_hint_for(800 × 500).adjust_size(…)` at scale 1.0 answers 240 × 150 with 400 × 250 and
  4,000 × 2,500 with 3,200 × 2,000.
- [ ] `persisted().cell()` twice and the editor state's cell are one `Arc` (`Arc::ptr_eq`).
- [ ] Test `Params` with one float `gain`: the cell is `""` until `prepare()`, which returns
  752 × 204 and publishes a document (R-112); `editor(params)` is `Some`.
- [ ] An app opened with a `NiceParamSource` over a `RecordingGuiContext`, run in a 752 × 204
  harness: a drag up 100 px on the knob records `Begin`, `Set`…, `End` for `gain`; holding the
  knob and calling `close()` records `End("gain")`.
- [ ] R-060: `resize(900 × 300)` then `prepare()` returns 900 × 300.
- [ ] `lib.rs` exports `MutableGui`, `MutableGuiEditor`, `MutableGuiApp` and `Corner`.

## Out of scope

- Opening a real window (checked in Bitwig, P01-T47); taps and custom kinds (later phases).
