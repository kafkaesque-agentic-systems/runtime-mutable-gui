---
id: P01-T07
title: Parameter source trait
plan_ref: "Phase 1, step 1.4"
requirement: none
mode: afk
host: any
blocked_by: [P01-T05]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.4 —"}
  - {path: DEV_PLAN.md, section: "Core public surface"}
  - {path: design/ARCHITECTURE.md, section: "I-04"}
  - {path: crates/mutable-gui/src/lib.rs}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/params.rs]
tests: [crates/mutable-gui/tests/params_info.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test params_info"
red_check: true
---
## Behaviour

`mutable_gui::params` holds the object-safe `ParamSource` trait, `ParamInfo` and `ParamKind`
exactly as Step 1.4 lists them: the only way the core reads and changes parameters.

## Acceptance

- [ ] `ParamSource` has `params(&self) -> &[ParamInfo]`, `info(&self, id: &str) -> Option<&ParamInfo>`,
  `base`, `modulated` (`Option<f32>`, normalized), `format(&self, id, normalized: f32) -> Option<String>`,
  `parse(&self, id, text: &str) -> Option<f32>`, `begin(&self, id)`, `set(&self, id, normalized: f32)`,
  `end(&self, id)`; a test type implementing it is usable as `&dyn ParamSource`.
- [ ] `ParamInfo { id: String, name: String, group_path: Vec<String>, kind: ParamKind,
  values: Option<u32>, default: f32, unit: String, hidden: bool, hidden_in_generic_ui: bool }`
  derives `Debug, Clone, PartialEq`; `ParamKind` is `Float`, `Int`, `Bool`, `Enum`.
- [ ] `is_two_state()` is true for `values == Some(2)` and false for `Some(3)` and `None`.
- [ ] `step_value(k)` is `k / (values − 1)`: with `Some(4)`, k = 0, 1, 3 give 0.0, 1/3, 1.0;
  with `Some(3)`, k = 2 gives 1.0.
- [ ] `lib.rs` gains only `pub mod params;`.

## Out of scope

- The fake (P01-T08) and the nice-plug source (P01-T33).
