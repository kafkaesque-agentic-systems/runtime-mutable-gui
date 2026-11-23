---
id: P01-T31
title: Editor menu with the page list
plan_ref: "Phase 1, steps 1.19 and 1.20"
requirement: R-010, R-011
mode: afk
host: any
blocked_by: [P01-T30, P01-T29]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.19 —"}
  - {path: DEV_PLAN.md, section: "Step 1.20 —"}
  - {path: DEV_PLAN.md, section: "Icons"}
  - {path: design/SPECIFICATION.md, section: "R-010 —"}
  - {path: design/SPECIFICATION.md, section: "R-011 —"}
  - {path: design/ARCHITECTURE.md, section: "I-12"}
  - {path: design/ARCHITECTURE.md, section: "I-21"}
  - {path: design/ui/S-02-editor-menu.html}
  - {path: design/ui/tools.css}
  - {path: crates/mutable-gui/src/editor/mod.rs}
  - {path: crates/mutable-gui/src/render/chrome/mod.rs}
  - {path: crates/mutable-gui/src/render/chrome/menu_button.rs}
  - {path: crates/mutable-gui/src/theme/tool_style.rs}
  - {path: crates/mutable-gui-testkit/src/fake_params.rs}
  - {path: crates/mutable-gui/tests/editor_perform.rs, lines: "1-80"}
writes: [crates/mutable-gui/src/render/chrome/mod.rs, crates/mutable-gui/src/render/chrome/editor_menu.rs, crates/mutable-gui/src/editor/mod.rs]
tests: [crates/mutable-gui/tests/chrome_editor_menu.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test chrome_editor_menu --test chrome_menu_button --test editor_window --test editor_defaults --test editor_perform --test editor_draw"
red_check: true
---
## Behaviour

`EditorState::frame` draws the menu button at `config.menu_corner` after all layout content, in
its foreground layer (I-12); a click opens `render::chrome::editor_menu`, an `egui::Area`
toward the window's centre (above the button in the bottom corners, below it in the top
corners, aligned to the button's outer edge; Step 1.20, owner 2026-11-23) in tool style (background `#17181B`, outline, radius 6, the tool shadow, 24 px rows,
Inter 12 px): a header with the plugin name and `mutable-gui` in muted text, a `PAGES` section
head (11 px, upper case, tracking 0.06 em), and one row per page with a check (`ICON_CHECK`) on
the current one. Choosing a page makes it current through `set_current_page` and closes the
menu (R-011); Escape and a click outside close it. Layout input under the button is ignored.
The S-02 mockup shows the full menu; this ticket builds only its header and page list.

## Acceptance

- [ ] R-010: a preloaded instance whose only element is a panel covering the whole canvas; a
  primary click at the button's centre opens the menu: kittest finds the rows by label (the
  plugin name, `mutable-gui`, `PAGES` and each page name).
- [ ] R-011: on a three-page instance, clicking the third page's row makes it current, closes
  the menu, and the cell decodes with that `current_page`.
- [ ] Placement in a 752 × 436 window: with `BottomRight` the menu's bottom edge is at or above
  the button's top (y ≤ 404) and its right edge at x = 744; with `TopLeft` its top edge is at or
  below the button's bottom (y ≥ 32) and its left edge at x = 8; both lie inside the window.
- [ ] Escape closes the open menu; a primary click outside it closes it and changes no parameter.
- [ ] With a knob under the button's rect, a click on the button records no gesture.
- [ ] The current page's row reports itself selected (its widget info has `selected` true) and
  the other rows do not.
- [ ] The test's scan (as in `chrome_menu_button.rs`: no `Color32::from_`, no `Color32::`
  constant, no `ResolvedTheme`, no `builtin(`) passes over `src/render/chrome/editor_menu.rs` (I-21).
- [ ] `chrome/mod.rs` gains `pub mod editor_menu;`; the earlier editor tests still pass.

## Out of scope

- Every other S-02 entry (design mode, theme, library, import, reset): each arrives with its own step.
- The notice dot (Step 2.10).
