---
id: P01-T09
title: Generated default layout
plan_ref: "Phase 1, step 1.5"
requirement: R-003, R-004, R-005, R-006
mode: afk
host: any
blocked_by: [P01-T03, P01-T08]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.5 —"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: DEV_PLAN.md, section: "Guards"}
  - {path: design/SPECIFICATION.md, section: "R-003 —"}
  - {path: design/SPECIFICATION.md, section: "R-004 —"}
  - {path: design/SPECIFICATION.md, section: "R-005 —"}
  - {path: design/SPECIFICATION.md, section: "R-006 —"}
  - {path: design/UI.md, section: "S-13"}
  - {path: design/ui/S-13-generated.html, lines: "11-40"}
  - {path: crates/mutable-gui/src/lib.rs}
  - {path: crates/mutable-gui/src/model/layout.rs}
  - {path: crates/mutable-gui/src/model/element.rs}
  - {path: crates/mutable-gui/src/params.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/generate.rs]
tests: [crates/mutable-gui/tests/generate.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test generate"
red_check: true
---
## Behaviour

`generate::layout(plugin_name: &str, params: &[ParamInfo]) -> Layout` builds the generated
default of S-13 exactly as Step 1.5 states: pages, cells, element frames, canvas, grid and
deterministic ids. Tests use `FakeParamSource` with plugin name `Synth`.

## Acceptance

- [ ] R-003: 3 ungrouped floats, then groups `Filter` and `Amp` of 2 floats each → pages
  `Synth`, `Filter`, `Amp`, each binding exactly its own parameters.
- [ ] R-004: one float, int, boolean and 3-value enum → knob, knob, switch, selector
  (`dropdown`), bound to the matching ids with `min` 0, `max` 1, not reversed.
- [ ] R-005: a group `Mod` of 100 floats → pages `Mod`, `Mod 2`, `Mod 3` with 48, 48, 4 knobs.
- [ ] R-006: one hidden, one hidden-in-generic and one plain float → only the plain one placed.
- [ ] Every page starts with a label (24, 16, 200 × 28, text `Synth`, heading, size 14, left)
  then page tabs (232, 16, 496 × 30, horizontal).
- [ ] Control 0 is a knob at (32, 72, 72 × 100) with no caption; control 8 is at (32, 188).
- [ ] A boolean as control 1: label (116, 94, 80 × 18, its name, body, size 11, centre) and
  switch (138, 118, 40 × 28, caption `""`); an enum of 2–32 values as control 1: the same label and
  a dropdown selector (116, 118, 80 × 26, caption `""`); an enum of 33 values gets a knob.
- [ ] 17 controls → canvas 752 × 436; one control → 752 × 204; grid step 8, snap on.
- [ ] No parameters → one page `Synth` holding only the label and tabs, canvas 752 × 200.
- [ ] All parameters grouped → no `Synth` page (choice 6).
- [ ] Two calls give equal layouts; all page and element ids are distinct version-4 UUIDs.
- [ ] GD-4 (Step 1.5 Guards, owner 2026-11-23): controls are placed in declaration order only
  while the layout stays within 64 pages and 2,000 elements, counting each page's label and tabs.
  A group of 4,000 floats → 40 pages, 1,920 knobs, `element_count()` 2,000; 1,000 booleans in
  one group → 979 switches, 2,000 elements; 70 groups of one float → 64 pages (the first 64 groups).
- [ ] `lib.rs` gains only `pub mod generate;`.

## Out of scope

- Drawing and themes; the embedded developer default (Phase 2); the notice naming parameters left
  out by GD-4 (Phase 2, with Step 2.10's notices).
