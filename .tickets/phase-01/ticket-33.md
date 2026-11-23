---
id: P01-T33
title: Adapter parameter source
plan_ref: "Phase 1, step 1.21"
requirement: none
mode: afk
host: any
blocked_by: [P01-T32]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.21 —"}
  - {path: design/ARCHITECTURE.md, section: "I-06"}
  - {path: crates/mutable-gui-nice/Cargo.toml}
  - {path: crates/mutable-gui-nice/src/lib.rs}
  - {path: crates/mutable-gui-nice/tests/smoke.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/nice.rs}
  - {path: crates/mutable-gui-testkit/tests/recording.rs}
writes: [crates/mutable-gui-nice/Cargo.toml, crates/mutable-gui-nice/src/lib.rs, crates/mutable-gui-nice/src/params.rs]
tests: [crates/mutable-gui-nice/tests/params.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-nice && python3 tools/check-stack.py"
red_verify: "cargo test -p mutable-gui-nice --test params"
red_check: true
---
## Behaviour

`mutable_gui_nice::params::NiceParamSource::new(params: Arc<dyn Params>, gui: GuiContext)`
is the core's `ParamSource` over nice-plug: it reads `param_map()` once into `ParamInfo`s in
declaration order, reads values and texts from the `ParamPtr`s and sends gestures through
`GuiContext::raw_begin_set_parameter`, `raw_set_parameter_normalized` and
`raw_end_set_parameter`, as Step 1.21 states. `params::infos(&dyn Params) -> Vec<ParamInfo>`
builds the list without a `GuiContext`. Each `unsafe` block carries `// SAFETY:` naming the
guarantee: the `ParamPtr` comes from `param_map()` of the `Arc<dyn Params>` this source holds (I-06).

## Acceptance

- [ ] Test `Params` with four fields in this order: a `#[nested(group = "Filter")]` struct whose
  only parameter is `cutoff` (linear 0–1,000, default 440, unit ` Hz`, formatter `{:.0}`); then,
  at the top level, `enabled` (bool, true), `mode` (enum of 4 variants) and `secret` (float,
  `.hide()`). `infos` gives ids
  `cutoff, enabled, mode, secret`; group paths `["Filter"], [], [], []`; kinds Float, Bool,
  Enum, Float; `values` None, `Some(2)`, `Some(4)`, None; `cutoff` default 0.44 and unit ` Hz`;
  `secret` hidden.
- [ ] Through a `RecordingGuiContext`, `begin`, `set("cutoff", 0.25)`, `end` record
  `[Begin("cutoff"), Set("cutoff", 0.25), End("cutoff")]` and `base("cutoff")` becomes 0.25.
- [ ] `format("cutoff", 0.44)` is `440 Hz`; `parse("cutoff", "250")` is 0.25; unknown ids give
  `None` and gestures on them do nothing.
- [ ] The adapter's `Cargo.toml` gains the dev-dependencies
  `mutable-gui-testkit = { path = "../mutable-gui-testkit", features = ["nice"] }` and
  `egui.workspace = true` (P01-T35's harness test needs it); `lib.rs`
  gains `pub mod params;`; the whole adapter suite passes.

## Out of scope

- `PersistedUi` (P01-T34); the editor (P01-T35).
