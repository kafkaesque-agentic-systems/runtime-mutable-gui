---
id: P01-T21
title: State cell
plan_ref: "Phase 1, step 1.13"
requirement: none
mode: afk
host: any
blocked_by: [P01-T14]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.13 —"}
  - {path: design/ARCHITECTURE.md, section: "I-03"}
  - {path: design/ARCHITECTURE.md, section: "I-16"}
  - {path: design/DECISIONS.md, section: "D-26 —"}
  - {path: crates/mutable-gui/Cargo.toml}
  - {path: crates/mutable-gui/src/lib.rs}
writes: [crates/mutable-gui/Cargo.toml, crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/persist.rs]
tests: [crates/mutable-gui/tests/persist_cell.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test persist_cell && python3 tools/check-stack.py"
red_check: true
---
## Behaviour

`persist::StateCell` is the lock-free hand-off of the serialized instance state between the
editor thread and the host's save and load thread: an `arc_swap::ArcSwap<String>`, an
`AtomicU64` generation and an `AtomicBool` kept mark. Every method takes `&self` and is an
atomic load, store or swap (I-03); none locks, parses or encodes.

## Acceptance

- [ ] `StateCell::new()`: `load()` is `""`, `generation()` 0, `is_kept()` false.
- [ ] `store_incoming("a")` → `load()` `"a"`, generation 1; then `publish("b")` → `"b"`,
  generation still 1.
- [ ] `keep_unreadable(Arc::new("bad"))` → `is_kept()` true and `load()` `"bad"`; `publish("c")`
  leaves `"bad"` (R-118, I-16); `discard_kept()` → `is_kept()` false; `publish("d")` → `"d"`.
- [ ] One thread calls `store_incoming` with 10,000 strings `format!("{i:05}-{i:05}")` while
  another calls `load()` 10,000 times; every loaded string is `""` or two equal halves around `-`.
- [ ] While kept, `store_incoming("e")` swaps the string in (`load()` `"e"`), raises the
  generation and leaves `is_kept()` true: the cell holds no policy, and the editor leaves
  preserving when the new string reads (Step 2.15).
- [ ] `StateCell` is `Send + Sync` (a compile-time assertion); a scan in the test finds no
  `Mutex`, `RwLock` or `serde_json` in `src/persist.rs`, and rejects the probe `Mutex<String>`.
- [ ] `crates/mutable-gui/Cargo.toml` gains exactly `arc-swap.workspace = true`; `lib.rs` gains
  only `pub mod persist;`; `python3 tools/check-stack.py` exits 0.

## Out of scope

- `PersistedUi` (P01-T34); what the editor does with the cell (P01-T27).
