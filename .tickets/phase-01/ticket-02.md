---
id: P01-T02
title: Ids, frames and bindings
plan_ref: "Phase 1, step 1.1"
requirement: none
mode: afk
host: any
blocked_by: [P01-T01]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.1 —"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: design/SPECIFICATION.md, section: "Data model"}
  - {path: crates/mutable-gui/Cargo.toml}
  - {path: Cargo.toml}
  - {path: crates/mutable-gui/src/model/mod.rs}
writes: [crates/mutable-gui/Cargo.toml, crates/mutable-gui/src/model/mod.rs, crates/mutable-gui/src/model/layout.rs]
tests: [crates/mutable-gui/tests/model_layout.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test model_layout && python3 tools/check-stack.py"
red_check: true
---
## Behaviour

`model::layout` holds the leaf types of a layout: `PageId`, `ElementId` and `AssetId`
(newtypes over `uuid::Uuid`), `Size { width: u32, height: u32 }`, `Grid { step: u32, snap: bool }`,
`Frame { x: i32, y: i32, width: u32, height: u32 }` (choice 2) and
`Binding { param: String, min: f32, max: f32, reversed: bool }`. Each derives
`Debug, Clone, PartialEq` and serde with `#[serde(deny_unknown_fields)]` and snake_case
fields; `Size`, `Grid` and `Frame` also derive `Copy, Eq`, since later tickets take them by
value (pedantic `needless_pass_by_value`). P01-T03 adds `Page`, `Layout` and the elements.

## Acceptance

- [ ] `Binding { param: "cutoff", min: 0.25, max: 0.75, reversed: true }` serializes to
  `{"param":"cutoff","min":0.25,"max":0.75,"reversed":true}` and deserializes back equal; the same
  object with an extra `"curve":1` fails to deserialize.
- [ ] `Frame { x: -8, y: 72, width: 72, height: 100 }` ↔ `{"x":-8,"y":72,"width":72,"height":100}`;
  an object with `"w":72` in place of `"width"` fails.
- [ ] `Size` ↔ `{"width":752,"height":436}` and `Grid` ↔ `{"step":8,"snap":true}`, each refusing
  an extra field.
- [ ] `ElementId` holding `6f1c2b9e-4d3a-4f6b-9c1e-2a7d5e8f0b13` serializes to that plain string
  and back; the three ids also derive `Copy, Eq, Hash, PartialOrd, Ord`.
- [ ] `crates/mutable-gui/Cargo.toml` gains exactly `uuid.workspace = true` under
  `[dependencies]`; `model/mod.rs` gains `pub mod layout;`; `python3 tools/check-stack.py` exits 0.

## Out of scope

- `Page`, `Layout`, `Element` (P01-T03); range checks such as choice 2's limits (Phase 2).
