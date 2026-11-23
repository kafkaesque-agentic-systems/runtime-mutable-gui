---
id: P01-T39
title: Reference plugin editor and project round trip
plan_ref: "Phase 1, step 1.26"
requirement: R-110
mode: afk
host: mac
blocked_by: [P01-T38]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.26 —"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: design/SPECIFICATION.md, section: "R-110 —"}
  - {path: design/DECISIONS.md, section: "D-49 —"}
  - {path: examples/reference-plugin/Cargo.toml}
  - {path: examples/reference-plugin/src/lib.rs}
  - {path: examples/reference-plugin/src/params.rs, lines: "1-80"}
  - {path: crates/mutable-gui-nice/src/lib.rs}
  - {path: crates/mutable-gui-nice/src/builder.rs}
  - {path: crates/mutable-gui-nice/src/params.rs, lines: "1-60"}
  - {path: crates/mutable-gui-nice/src/persist.rs}
  - {path: crates/mutable-gui/src/editor/mod.rs, lines: "1-120"}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
  - {path: crates/mutable-gui-testkit/src/nice.rs}
writes: [examples/reference-plugin/src/lib.rs, examples/reference-plugin/Cargo.toml]
tests: [examples/reference-plugin/tests/common/mod.rs, examples/reference-plugin/tests/round_trip.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-reference && cargo xtask bundle mutable-gui-reference --release && sh tools/validate-clap.sh && python3 tools/check-stack.py"
red_verify: "cargo test -p mutable-gui-reference --test round_trip"
red_check: true
---
## Behaviour

`RefFx` holds a `MutableGui` built with `Reference FX`, `org.mutable-gui.reference`, `0.1.0`
(no embedded default); its `RefParams` take `ui: gui.persisted()`; `type Editor =
MutableGuiEditor`; `editor()` returns `gui.editor(self.params.clone())`. The shared test helpers
in `tests/common/mod.rs` (owner, 2026-11-23) are what every later reference test builds on:
`FixtureOptions { embedded_default: Option<&'static [u8]>, menu_corner: Corner, design_mode: bool }`
with `Default` = (`None`, `BottomRight`, `true`);
`reference_fixture(options: FixtureOptions) -> (EditorState, NiceParamSource)` over a fresh
`RefParams` and a `RecordingGuiContext`; `reference_fixture_with(params: Arc<RefParams>, options)`
over given ones; `reference_harness(size: egui::Vec2, fixture) -> Harness<'static, (EditorState,
NiceParamSource)>` at `pixels_per_point` 1.0, running `state.0.frame(ui, &state.1)` each frame.

## Acceptance

- [ ] `common/mod.rs` starts with `#![cfg(test)]` (D-49) and `#![allow(dead_code)]`, since each
  test binary uses only part of it; the fixture's `EditorState` and `RefParams` share one cell.
- [ ] R-110: fixture over `RefParams` A in a 752 × 436 harness; click the third tab (`Drive`);
  `window_resized(900 × 520)`; `A.serialize_fields()`; a fresh `RefParams` B
  `deserialize_fields` that map; `reference_fixture_with(B)` and one frame: B's cell decodes to
  an `InstanceState` equal to A's (layout, theme, assets, current page `Drive`, window 900 × 520).
- [ ] The reference `Cargo.toml` gains the dev-dependencies `mutable-gui-testkit` (path
  `../../crates/mutable-gui-testkit`, `features = ["nice"]`) and `egui.workspace = true`.
- [ ] `process_smoke.rs`, `params.rs` and `dsp.rs` still pass; clap-validator reports no
  failure (its state tests include the persisted field).

## Out of scope

- The S-13 picture (P01-T40); the embedded default (Step 2.13).
