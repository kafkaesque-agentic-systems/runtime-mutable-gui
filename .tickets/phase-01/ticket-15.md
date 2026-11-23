---
id: P01-T15
title: Resolved theme
plan_ref: "Phase 1, step 1.9"
requirement: none
mode: afk
host: any
blocked_by: [P01-T13]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.9 —"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: design/ui/tokens.css, lines: "55-84"}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui/src/theme/mod.rs}
  - {path: crates/mutable-gui/src/theme/builtin.rs}
writes: [crates/mutable-gui/src/theme/mod.rs, crates/mutable-gui/src/theme/resolve.rs]
tests: [crates/mutable-gui/tests/theme_resolve.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test theme_resolve"
red_check: true
---
## Behaviour

`theme::resolve::ResolvedTheme::new(&Theme)` turns a theme into what drawing needs: an
`egui::Color32` for every colour role (unmultiplied RGBA), the shape tokens, the `Fill` of
each surface role (`fill(SurfaceRole) -> &Fill`, which P01-T19's panel draws from), and the
egui font family of each typeface role.

## Acceptance

- [ ] For Studio Dark, `colour(ColourRole::Accent1)` is `Color32::from_rgba_unmultiplied(0xFF, 0x9F, 0x43, 0xFF)`
  and `colour(ColourRole::Background)` is `(0x10, 0x11, 0x14, 0xFF)`; every role of
  `ColourRole::ALL` resolves.
- [ ] A theme colour `#ff9f4380` resolves to `from_rgba_unmultiplied(0xFF, 0x9F, 0x43, 0x80)`.
- [ ] `shape()` equals the theme's `ShapeTokens`.
- [ ] For Studio Dark, `fill(Panel)` is solid surface, `fill(Control)` solid surface-raised,
  `fill(Canvas)` and `fill(Display)` solid background.
- [ ] `family(TypefaceRole::Body)`, `Heading`, `Value` are `FontFamily::Name("mg-body")`,
  `"mg-heading"`, `"mg-value"`.
- [ ] `theme/mod.rs` gains `pub mod resolve;`.

## Out of scope

- Element slots and overrides (P01-T16).
