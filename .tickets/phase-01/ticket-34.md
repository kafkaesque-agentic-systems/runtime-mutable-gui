---
id: P01-T34
title: Persisted field
plan_ref: "Phase 1, step 1.22"
requirement: none
mode: afk
host: any
blocked_by: [P01-T33, P01-T21]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.22 —"}
  - {path: DEV_PLAN.md, section: "Step 2.12 —"}
  - {path: design/ARCHITECTURE.md, section: "I-02"}
  - {path: design/ARCHITECTURE.md, section: "I-03"}
  - {path: design/DECISIONS.md, section: "D-26 —"}
  - {path: crates/mutable-gui-nice/src/lib.rs}
  - {path: crates/mutable-gui-nice/src/params.rs, lines: "1-40"}
  - {path: crates/mutable-gui/src/persist.rs}
writes: [crates/mutable-gui-nice/src/lib.rs, crates/mutable-gui-nice/src/persist.rs]
tests: [crates/mutable-gui-nice/tests/persist.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-nice"
red_verify: "cargo test -p mutable-gui-nice --test persist"
red_check: true
---
## Behaviour

`mutable_gui_nice::PersistedUi` wraps an `Arc<StateCell>` and implements nice-plug's
`PersistentField<'a, String>`: `set` calls `StateCell::store_incoming`, `map` applies the
function to `&*cell.load()`, and nothing else happens in either (I-03). Signatures other
tickets call: `PersistedUi::new(cell: Arc<StateCell>)`, `cell(&self) -> &Arc<StateCell>`,
`Clone`, and `Default` (a fresh empty cell, which `RefParams::default()` needs in Step 2.12).

## Acceptance

- [ ] I-02: a test scans every file under `crates/mutable-gui-nice/src/` and finds no
  `set_state(`; the same scan over a probe folder under `env!("CARGO_TARGET_TMPDIR")` holding a
  file with `set_state(` reports that file, proving the scan can fail.
- [ ] A derived `Params` with `#[persist = "mutable-gui"] ui: PersistedUi` and one `FloatParam`:
  after `cell.publish("hello")`, `serialize_fields()` holds key `mutable-gui` with value
  `"hello"` as a JSON string (`\"hello\"`).
- [ ] `deserialize_fields` of that map into a second instance → its cell loads `hello` with
  generation 1.
- [ ] `PersistedUi::default()` holds a cell that loads `""`; two clones share one cell (`Arc::ptr_eq`).
- [ ] `lib.rs` gains `pub mod persist;` and `pub use persist::PersistedUi;`.

## Out of scope

- The builder and editor (P01-T35); the reference plugin's field (P01-T36).
