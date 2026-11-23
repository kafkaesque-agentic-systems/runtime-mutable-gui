---
id: P01-T13
title: Font installation
plan_ref: "Phase 1, step 1.7"
requirement: none
mode: afk
host: any
blocked_by: [P01-T12]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.7 —"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: design/DECISIONS.md, section: "D-41 —"}
  - {path: crates/mutable-gui/Cargo.toml}
  - {path: crates/mutable-gui/src/theme/mod.rs}
  - {path: crates/mutable-gui/src/theme/builtin.rs}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
  - {path: crates/mutable-gui/tests/harness_smoke.rs}
writes: [crates/mutable-gui/Cargo.toml, crates/mutable-gui/src/theme/mod.rs, crates/mutable-gui/src/theme/fonts.rs]
tests: [crates/mutable-gui/tests/theme_fonts.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test theme_fonts && python3 tools/check-stack.py"
red_check: true
---
## Behaviour

`theme::fonts::definitions(theme: &Theme) -> egui::FontDefinitions` builds egui's default
definitions plus `Inter-Regular` and `Inter-Medium` (`include_bytes!` of `assets/`) and the
families `mg-tool`, `mg-tool-medium`, `mg-body`, `mg-heading`, `mg-value` with choice 21's
fallback chain. `theme::fonts::install(ctx: &egui::Context, theme: &Theme)` calls
`ctx.set_fonts(definitions(theme))`, then `ctx.add_font(egui_material_icons::font_insert())`.

## Acceptance

- [ ] Built-in font names map to egui font keys: `Inter` → `Inter-Regular`, `Inter Medium` →
  `Inter-Medium`, `Hack` → `Hack`, `Ubuntu Light` → `Ubuntu-Light`.
- [ ] For Studio Dark, `mg-body` lists `Inter-Regular`, then `Hack`, then the emoji fonts of
  egui's defaults (the named font is Inter, so it is not repeated); `mg-value` lists `Hack`,
  `Inter-Regular`, then the emoji fonts; `mg-tool` starts with `Inter-Regular` and
  `mg-tool-medium` with `Inter-Medium`.
- [ ] A theme whose value typeface is `Ubuntu Light` gives `mg-value` = `Ubuntu-Light`,
  `Inter-Regular`, `Hack`, emoji fonts; an asset id or unknown name falls back to `Inter-Regular`
  first.
- [ ] A `ui_harness` that installs the fonts lays out `Reference FX ⌘E ↩ › × ★ −18.0 dB` in each
  of the five families, and the `ICON_MENU` glyph in `FontFamily::Name("material-icons")`, and
  runs without egui_kittest's missing-glyph failure.
- [ ] Calling `install` a second time on the same context (as the editor does after it reopens)
  and laying out `ICON_MENU` again still finds the glyph.
- [ ] `crates/mutable-gui/Cargo.toml` gains exactly `egui_material_icons.workspace = true`;
  `theme/mod.rs` gains `pub mod fonts;`; `python3 tools/check-stack.py` exits 0.

## Out of scope

- Font assets from themes (Step 9.3); when the editor calls `install` (P01-T26).
