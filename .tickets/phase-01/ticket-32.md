---
id: P01-T32
title: Recording GUI context for nice-plug tests
plan_ref: "Phase 1, step 1.21"
requirement: none
mode: afk
host: any
blocked_by: [P01-T08]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.21 —"}
  - {path: design/DECISIONS.md, section: "D-49 —"}
  - {path: crates/mutable-gui-testkit/Cargo.toml}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
  - {path: Cargo.toml}
writes: [crates/mutable-gui-testkit/Cargo.toml, crates/mutable-gui-testkit/src/lib.rs, crates/mutable-gui-testkit/src/nice.rs]
tests: [crates/mutable-gui-testkit/tests/recording.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo clippy -p mutable-gui-testkit --features nice --all-targets -- -D warnings && cargo test -p mutable-gui-testkit --features nice --test recording && python3 tools/check-stack.py"
red_check: true
---
## Behaviour

The testkit's feature `nice` adds `nice::RecordingGuiContext`, an implementation of
nice-plug's `GuiContextInner` (nice-plug-core 0.4.2, `src/context/gui.rs`) that records begin,
set and end as the testkit's `GestureEvent`s, naming each parameter by its id from
`param_map()`, and applies sets through `ParamPtr::_internal_set_normalized_value`. Signatures
other tickets call: `RecordingGuiContext::new(params: Arc<dyn Params>) -> Arc<RecordingGuiContext>`,
`RecordingGuiContext::gui_context(self: &Arc<Self>) -> GuiContext`, `events(&self) -> Vec<GestureEvent>`.

## Acceptance

- [ ] The testkit's `Cargo.toml` gains `nice-plug = { workspace = true, optional = true }` and
  `[features] nice = ["dep:nice-plug"]`; `lib.rs` gains `#[cfg(feature = "nice")] pub mod nice;`.
- [ ] A test `Params` with a `FloatParam` `gain` (linear 0–1, default 0.5): through
  `gui_context()`, `raw_begin_set_parameter`, `raw_set_parameter_normalized(…, 0.25)` and
  `raw_end_set_parameter` record `[Begin("gain"), Set("gain", 0.25), End("gain")]`, and the
  parameter's `unmodulated_normalized_value()` becomes 0.25.
- [ ] A `ParamPtr` not in the map records nothing; `set_state`, `get_state` and
  `request_restart` record nothing and change nothing.
- [ ] The test file starts with `#![cfg(feature = "nice")]`; every `unsafe` block carries
  `// SAFETY:`; no `unwrap`, `expect` or `panic` (library code, D-49).

## Out of scope

- `NiceParamSource` (P01-T33); the adapter's dev-dependency on this feature (P01-T33).
