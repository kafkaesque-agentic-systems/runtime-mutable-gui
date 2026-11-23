---
id: P01-T04
title: Theme, instance and package model
plan_ref: "Phase 1, step 1.2"
requirement: none
mode: afk
host: any
blocked_by: [P01-T03]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.2 —"}
  - {path: design/SPECIFICATION.md, section: "Data model"}
  - {path: crates/mutable-gui/src/model/mod.rs}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui/src/model/layout.rs}
  - {path: crates/mutable-gui/src/model/element.rs, lines: "1-80"}
  - {path: crates/mutable-gui/tests/model_theme.rs}
writes: [crates/mutable-gui/src/model/mod.rs, crates/mutable-gui/src/model/theme.rs, crates/mutable-gui/src/model/instance.rs]
tests: [crates/mutable-gui/tests/model_theme.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test model_theme"
red_check: true
---
## Behaviour

`model::theme` gains `Rgba([u8; 4])`, `Fill`, `ShapeTokens` and `Theme`; `model::instance` holds
`Asset`, `AssetKind`, `WindowSize`, `InstanceState`, `Package`, `Source` and `ElementsDoc`, as
Step 1.2 lists them. All derive `Debug, Clone, PartialEq`; serde-read structs refuse unknown
fields; `Rgba` and `WindowSize` also derive `Copy, Eq` (later tickets take them by value).

## Acceptance

- [ ] `Rgba([0xff, 0x9f, 0x43, 0xff])` ↔ `"#ff9f43ff"` (lowercase); `"#ff9f43"`, `"ff9f43ff"` and
  `"#ff9f4zff"` fail to deserialize.
- [ ] `angle_deg` and `amount` are `f32`. Each `Fill` shape decodes to the expected value, and
  decoding its encoding gives that value again: `{"solid":"surface"}`,
  `{"gradient":{"from":"accent-1","to":"accent-2","angle_deg":90}}`,
  `{"grain":{"role":"surface","amount":0.2}}`, `{"image":"6f1c2b9e-4d3a-4f6b-9c1e-2a7d5e8f0b13"}`.
- [ ] `ShapeTokens` (`u32` radius, border, track_thickness, handle_size; `KnobStyle` knob_style)
  decodes `{"radius":8,"border":1,"knob_style":"arc","track_thickness":4,"handle_size":14}` and
  refuses an extra field.
- [ ] A `Theme` with two colours, three typefaces, one surface and shape tokens round-trips
  through `serde_json`, its colours keyed by role name (`"accent-1":"#ff9f43ff"`).
- [ ] `AssetKind` ↔ `"font"` | `"png"`; `Asset { id, kind, data: Arc<str> }` ↔
  `{"id":"…","kind":"png","data":"iVBORw0KGgo="}`.
- [ ] `Source` ↔ `{"clap_id":"org.mutable-gui.reference","plugin_version":"0.1.0","library_version":"0.1.0"}`,
  refusing an extra field.
- [ ] `WindowSize { width: u32, height: u32 }`, `InstanceState { layout, theme, assets,
  current_page, window }`, `Package { name, author: Option<String>, created: String, source,
  layout: Option<Layout>, theme: Option<Theme>, assets }` and `ElementsDoc { elements:
  Vec<Element>, assets }` exist; `model/mod.rs` gains `pub mod instance;`.

## Out of scope

- The `format`/`version` envelope and instance encoding (P01-T06); base64 decoding (Phase 2).
