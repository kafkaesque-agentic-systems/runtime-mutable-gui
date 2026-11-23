---
id: P01-T25
title: Page tab hit test
plan_ref: "Phase 1, step 1.15"
requirement: R-022
mode: afk
host: any
blocked_by: [P01-T24, P01-T20]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.15 —"}
  - {path: crates/mutable-gui/src/perform/mod.rs}
  - {path: crates/mutable-gui/src/render/page_tabs.rs}
  - {path: crates/mutable-gui/tests/perform_rules.rs}
writes: [crates/mutable-gui/src/perform/mod.rs, crates/mutable-gui/src/perform/page_tabs.rs]
tests: [crates/mutable-gui/tests/perform_rules.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test perform_rules"
red_check: true
---
## Behaviour

`perform::page_tabs::tab_at(rect: egui::Rect, pages: usize, orientation: Orientation, pos:
egui::Pos2) -> Option<usize>` finds the tab under a point, using the same geometry as
`render::page_tabs::tab_rects`, so a click lands on the tab that is drawn there.

## Acceptance

- [ ] (0, 0)–(300, 30), 3 pages, horizontal: (150, 15) → 1 (the second of three at its centre);
  (10, 15) → 0; (310, 15) → `None`.
- [ ] (0, 0)–(100, 90), 3 pages, vertical: (50, 75) → 2.
- [ ] For each rect of `tab_rects`, `tab_at` at its centre gives its index.
- [ ] `perform/mod.rs` gains `pub mod page_tabs;`.

## Out of scope

- Changing the current page (P01-T28).
