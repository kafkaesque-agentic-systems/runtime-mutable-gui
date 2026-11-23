---
id: P01-T08
title: Fake parameter source
plan_ref: "Phase 1, step 1.4"
requirement: none
mode: afk
host: any
blocked_by: [P01-T07]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.4 —"}
  - {path: design/DECISIONS.md, section: "D-49 —"}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
  - {path: crates/mutable-gui-testkit/Cargo.toml}
writes: [crates/mutable-gui-testkit/src/lib.rs, crates/mutable-gui-testkit/src/fake_params.rs]
tests: [crates/mutable-gui/tests/fake_params.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test fake_params"
red_check: true
---
## Behaviour

The testkit's `FakeParamSource` is an in-memory `ParamSource` that tests build in a few lines
and that records every gesture as a `GestureEvent`. Both are exported at the testkit root
(`mutable_gui_testkit::{FakeParamSource, GestureEvent}`). The testkit is library code: no
`unwrap`, `expect` or `panic` (D-49).

## Acceptance

- [ ] Built by chaining from `FakeParamSource::new()`: `float(id, name, group_path: &[&str], default)`,
  `int(id, name, group_path, values: u32, default)`, `boolean(id, name, group_path, default: bool)`,
  `enumeration(id, name, group_path, labels: &[&str], default_index: u32)`, `hidden(id)`,
  `hidden_in_generic(id)`, `formatter(id, impl Fn(f32) -> String + 'static)`,
  `parser(id, impl Fn(&str) -> Option<f32> + 'static)`.
- [ ] `params()` keeps declaration order; float → `Float`, `values` None; `int(…, 5, 0.5)` →
  `Int`, `Some(5)`; boolean → `Bool`, `Some(2)`; `enumeration(…, &["Sine", "Saw", "Square"], 1)`
  → `Enum`, `Some(3)`, default 0.5; `hidden` and `hidden_in_generic` set their flags.
- [ ] `base` is the default until changed; `modulated` equals `base` unless `set_modulated` was
  called; an unknown id gives `None` from `info`, `base`, `modulated`, `format` and `parse`.
- [ ] Default `format`: the enum label (`Saw` at 0.5), `On` / `Off` for a boolean at 1.0 / 0.0,
  else `{:.2}` of the normalized value (`0.20` at 0.2); a `formatter` returning `440 Hz` overrides
  it; `parse` uses the `parser` and gives `None` without one.
- [ ] `begin("cutoff")`, `set("cutoff", 0.7)`, `end("cutoff")` make `events()` equal
  `[Begin("cutoff"), Set("cutoff", 0.7), End("cutoff")]`, and `set` makes `base` 0.7.
- [ ] `set_base`, `set_modulated` and `events` take `&self`, so a test changes values while a
  harness closure borrows the source.

## Out of scope

- `RecordingGuiContext` (P01-T32).
