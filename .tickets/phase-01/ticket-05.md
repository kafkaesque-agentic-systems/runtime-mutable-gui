---
id: P01-T05
title: Document error texts
plan_ref: "Phase 1, step 1.3"
requirement: none
mode: afk
host: any
blocked_by: [P01-T01]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.3 —"}
  - {path: DEV_PLAN.md, section: "Notice texts"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: design/ARCHITECTURE.md, section: "I-14"}
  - {path: crates/mutable-gui/src/lib.rs}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/doc/mod.rs, crates/mutable-gui/src/doc/error.rs]
tests: [crates/mutable-gui/tests/doc_error.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test doc_error"
red_check: true
---
## Behaviour

The core has a public `doc` module with `doc::SUPPORTED_VERSION` = 1 and
`doc::error::DocError` (thiserror), one variant per `DocError` text of "Fixed names", each with
that exact `Display` text. Four variant names are fixed because later steps name them:
`Invalid { reason, path }`, `Newer { found, supported }`, `UnknownField { name, path }` and
`MissingRole { role }`; the rest are the Engineer's. A JSON path is a `String`.

## Acceptance

- [ ] `mutable_gui::doc::SUPPORTED_VERSION == 1`; `DocError` is re-exported as `doc::DocError`.
- [ ] The test builds each variant and asserts its `to_string()` exactly (typographic quotes
  “ ” and the comma in 2,000 and 4,096 as shown):
  - 9,961,472 package bytes → `is 9.5 MiB; packages may be at most 8 MiB`
  - 4,718,592 asset bytes → `holds 4.5 MiB of assets; at most 4 MiB are allowed`
  - `has more than 64 pages`; `has more than 2,000 elements`; `nests groups deeper than 16`
  - path `text` → `has a text longer than 4,096 bytes at text`
  - `Newer { found: 2, supported: 1 }` → `was made by a newer version (2; this one reads up to 1)`
  - name `script` → `holds the unknown field “script”`
  - role `accent-3` → `lacks the colour role “accent-3”`
  - font asset `6f1c2b9e-4d3a-4f6b-9c1e-2a7d5e8f0b13` → `has a font asset that cannot be read (6f1c2b9e-4d3a-4f6b-9c1e-2a7d5e8f0b13)`; a PNG asset → `has a PNG asset that cannot be read (…)`
  - reason `a layout needs at least one page`, path `pages` → `is not valid: a layout needs at least one page at pages`
  - message `expected value at line 1 column 1` → `is not a mutable-gui document: expected value at line 1 column 1`
  - kind `org.vendor.wavetable`, property `bank`, reason `is not a string` → `has a org.vendor.wavetable element whose property “bank” is not a string`
- [ ] Byte counts are carried as `u64` and shown in MiB (bytes ÷ 1,048,576) with one decimal.
- [ ] `lib.rs` gains only `pub mod doc;`.

## Out of scope

- Encoding and decoding (P01-T06); which checks raise which error (Phase 2).
