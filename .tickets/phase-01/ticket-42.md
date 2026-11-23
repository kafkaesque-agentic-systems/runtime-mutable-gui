---
id: P01-T42
title: Architecture as built at Phase 1
plan_ref: "Phase 1, step 1.28"
requirement: none
mode: afk
host: any
blocked_by: [P01-T40]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.28 —"}
  - {path: DEV_PLAN.md, section: "Core public surface"}
  - {path: docs/ARCHITECTURE.md}
  - {path: design/ARCHITECTURE.md, section: "Invariants"}
writes: [docs/ARCHITECTURE.md]
tests: []
verify: "grep -q 'I-03' docs/ARCHITECTURE.md && grep -q 'I-12' docs/ARCHITECTURE.md && grep -q 'I-21' docs/ARCHITECTURE.md && grep -q 'persist_cell[.]rs' docs/ARCHITECTURE.md && grep -q 'chrome_editor_menu[.]rs' docs/ARCHITECTURE.md && grep -q 'entries' docs/ARCHITECTURE.md && ! grep -q '[<][<]' docs/ARCHITECTURE.md"
red_check: false
---
## Behaviour

`docs/ARCHITECTURE.md` describes what Phase 1 built: the components model, doc, params,
generate, theme, render (with the chrome), perform, persist, editor, the adapter and the
reference plugin; the main flow from host load through `StateCell` to `EditorState::frame`
and back by publication; the invariants now in force with the test that holds each.

## Acceptance

- [ ] Each component above has a row with its path and responsibility as built.
- [ ] The invariants in force are listed, each with the test or mechanism that holds it: I-02
  (the adapter's `persist.rs` scan), I-03 (`persist_cell.rs`, the adapter's `persist.rs`), I-04
  (`perform_gesture.rs`, `editor_perform.rs`), I-05 (`#![forbid(unsafe_code)]`), I-06 (the
  adapter's `// SAFETY:` comments), I-12 (`chrome_editor_menu.rs`), I-14 and I-20
  (`doc_instance.rs`), I-21 (the chrome tests' scans).
- [ ] "Differences from the design" records `EditorState::frame(&mut self, ui: &mut egui::Ui,
  params: &dyn ParamSource)` in place of `frame(&egui::Context)`, `editor/` as a folder, and
  `ElementView`'s `entries` and `selected` fields; no `<<` placeholder remains.

## Out of scope

- The other documents (P01-T41, P01-T43 to P01-T45).
