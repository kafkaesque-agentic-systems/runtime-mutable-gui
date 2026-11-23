---
id: P01-T06
title: Instance document encode and decode
plan_ref: "Phase 1, step 1.3"
requirement: R-124
mode: afk
host: any
blocked_by: [P01-T04, P01-T05]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.3 —"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: design/SPECIFICATION.md, section: "Data model"}
  - {path: design/SPECIFICATION.md, section: "R-124 —"}
  - {path: design/ARCHITECTURE.md, section: "I-14"}
  - {path: design/ARCHITECTURE.md, section: "I-20"}
  - {path: crates/mutable-gui/src/model/layout.rs}
  - {path: crates/mutable-gui/src/model/element.rs}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui/src/model/instance.rs}
  - {path: crates/mutable-gui/src/doc/mod.rs}
  - {path: crates/mutable-gui/src/doc/error.rs}
writes: [crates/mutable-gui/src/doc/mod.rs, crates/mutable-gui/src/doc/element.rs, crates/mutable-gui/src/doc/instance.rs]
tests: [crates/mutable-gui/tests/doc_instance.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test doc_instance"
red_check: true
---
## Behaviour

`doc::encode_instance(&InstanceState) -> String` and
`doc::decode_instance(&str) -> Result<InstanceState, DocError>` turn an instance state into its
JSON document and back, as Step 1.3 describes; `doc::element` encodes and decodes one element.
The workspace's serde_json has no `preserve_order`, so a `Value` map writes its keys sorted:
the leading `format` and `version` and the element key order come from serializing structs.

## Acceptance

- [ ] A two-page instance holding one element of each of the 16 built-in kinds (one of them a
  group of two knobs), with `caption`, `title` and `tracking` set on some and absent on others,
  decodes back from its encoding equal to the original.
- [ ] The encoding starts with `{"format":"mutable-gui/instance","version":1,`; its `layout`
  value starts with `{"format":"mutable-gui/layout","version":1,` and its `theme` value with
  `{"format":"mutable-gui/theme","version":1,`.
- [ ] An encoded knob starts `{"id":"…","kind":"knob","frame":` and has keys in the order id,
  kind, frame, colours, shape (absent when `None`), then its body fields; a custom element's keys
  are id, kind, kind_version, frame, colours, props.
- [ ] The document with `"version":2` gives an error whose text is
  `was made by a newer version (2; this one reads up to 1)`; `"format":"mutable-gui/package"`
  gives `DocError::Invalid` with path `format`; an element of kind `slider` gives
  `DocError::Invalid` whose text contains `slider`.
- [ ] An `org.vendor.wavetable` element with `kind_version` 3 and props `{"bank":"A","pos":0.25}`
  decodes as `Custom` with status `Unknown`; encoding it back gives equal kind, kind_version and
  props (I-20).
- [ ] A `current_page` that names no page decodes as the first page's id (choice 7).
- [ ] R-124: three knobs bound to `absent_a`, `absent_b`, `absent_c` decode as three knobs bound
  to those same ids.

## Out of scope

- Limits, unknown-field naming, migrations and asset decoding (Steps 2.1–2.4).
