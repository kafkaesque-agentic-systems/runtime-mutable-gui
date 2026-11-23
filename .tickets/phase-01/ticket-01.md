---
id: P01-T01
title: Theme role enums
plan_ref: "Phase 1, step 1.1"
requirement: none
mode: afk
host: any
blocked_by: []
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.1 —"}
  - {path: DEV_PLAN.md, section: "Step 1.2 —"}
  - {path: design/SPECIFICATION.md, section: "Data model"}
  - {path: crates/mutable-gui/src/lib.rs}
  - {path: crates/mutable-gui/Cargo.toml}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/model/mod.rs, crates/mutable-gui/src/model/theme.rs]
tests: [crates/mutable-gui/tests/model_theme.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test model_theme"
red_check: true
---
## Behaviour

The core has a public `model` module whose `theme` submodule holds the four role enums that
elements refer to: `ColourRole`, `SurfaceRole`, `TypefaceRole` and `KnobStyle`, exactly as
Step 1.2 describes them. The rest of the theme model (`Rgba`, `Fill`, `ShapeTokens`, `Theme`)
comes in P01-T04.

## Acceptance

- [ ] `mutable_gui::model::theme::ColourRole` has 20 variants whose serde names, in order, are
  `background`, `surface`, `surface-raised`, `border`, `text`, `text-muted`, `accent-1` …
  `accent-8`, `positive`, `warning`, `negative`, `modulation`, `focus`, `disabled`;
  `ColourRole::ALL` lists them in that order; the test serializes `ALL` and compares the 20 names.
- [ ] `Ord` follows `ALL`: `ALL` is sorted and `ColourRole::Background < ColourRole::Disabled`;
  `"accent-9"` fails to deserialize.
- [ ] `SurfaceRole` serializes as `canvas`, `panel`, `control`, `display`; `TypefaceRole` as
  `body`, `heading`, `value`; `KnobStyle` as `arc`, `pointer`, `filled`; each value round-trips
  through `serde_json`.
- [ ] All four derive `Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash` (they are map
  keys in P01-T04's `Theme`).
- [ ] `lib.rs` gains only `pub mod model;`; `model/mod.rs` declares only `pub mod theme;`.

## Out of scope

- `Rgba`, `Fill`, `ShapeTokens`, `Theme` (P01-T04); ids and layout types (P01-T02).
- Any new dependency.
