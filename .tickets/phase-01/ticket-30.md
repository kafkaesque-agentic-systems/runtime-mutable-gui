---
id: P01-T30
title: Menu button
plan_ref: "Phase 1, step 1.19"
requirement: R-149
mode: afk
host: any
blocked_by: [P01-T26]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.19 —"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: DEV_PLAN.md, section: "Icons"}
  - {path: design/SPECIFICATION.md, section: "R-149 —"}
  - {path: design/DECISIONS.md, section: "D-37 —"}
  - {path: design/ARCHITECTURE.md, section: "I-21"}
  - {path: design/ui/kit.js, lines: "407-412"}
  - {path: crates/mutable-gui/src/render/mod.rs}
  - {path: crates/mutable-gui/src/theme/tool_style.rs}
  - {path: crates/mutable-gui/src/theme/fonts.rs, lines: "1-60"}
  - {path: crates/mutable-gui/src/editor/mod.rs, lines: "1-80"}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
writes: [crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/chrome/mod.rs, crates/mutable-gui/src/render/chrome/menu_button.rs]
tests: [crates/mutable-gui/tests/chrome_menu_button.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test chrome_menu_button"
red_check: true
---
## Behaviour

`render::chrome::menu_button` draws the 24 px round editor menu button (tool style,
`ICON_MENU`) 8 logical px from both edges of the developer's corner, in an `egui::Area` with
`egui::Order::Foreground`, faint at opacity 0.35 until the pointer is within 64 px of its
centre, then rising to 1.0 over 90 ms (choice 9). It draws only from `theme::tool_style`
(I-21). Signatures P01-T31 calls: `rect(corner: Corner, screen: egui::Rect) -> egui::Rect`,
`target_opacity(pointer: Option<egui::Pos2>, centre: egui::Pos2) -> f32`,
`show(ctx: &egui::Context, corner: Corner) -> egui::Response`.

## Acceptance

- [ ] R-149, screen (0, 0)–(752, 436): `TopLeft` → (8, 8)–(32, 32); `TopRight` → (720, 8)–(744, 32);
  `BottomLeft` → (8, 404)–(32, 428); `BottomRight` → (720, 404)–(744, 428).
- [ ] `target_opacity`: no pointer → 0.35; 65 px from the centre → 0.35; 64 px and 0 px → 1.0.
- [ ] In a `ui_harness` of 752 × 436 with fonts installed, a primary click at the button's
  centre makes `show`'s response report `clicked()`; its `layer_id.order` is `Foreground`.
- [ ] The opacity is animated with the tool style's quick duration (0.09 s): with the pointer
  resting near the button, and again far from it, `harness.run()` settles (repaints stop once
  the fade ends).
- [ ] A scan in the test finds in `src/render/chrome/menu_button.rs` no `Color32::from_`, no
  `Color32::` constant, no `ResolvedTheme` and no `builtin(` (I-21), and rejects the probe
  `ResolvedTheme::new`.
- [ ] `render/mod.rs` gains `pub mod chrome;`; `chrome/mod.rs` declares `pub mod menu_button;`.

## Out of scope

- The editor menu and wiring the button into `EditorState::frame` (P01-T31).
