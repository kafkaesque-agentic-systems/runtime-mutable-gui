---
id: P01-T11
title: Built-in themes from tokens.css
plan_ref: "Phase 1, step 1.6"
requirement: R-107, R-109
mode: afk
host: any
blocked_by: [P01-T10]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.6 —"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: DEV_PLAN.md, section: "Choices this plan makes"}
  - {path: design/SPECIFICATION.md, section: "R-107 —"}
  - {path: design/SPECIFICATION.md, section: "R-109 —"}
  - {path: design/DECISIONS.md, section: "D-28 —"}
  - {path: design/ui/tokens.css}
  - {path: crates/mutable-gui/src/model/theme.rs}
  - {path: crates/mutable-gui/src/theme/mod.rs}
  - {path: crates/mutable-gui/src/theme/contrast.rs}
writes: [crates/mutable-gui/src/theme/mod.rs, crates/mutable-gui/src/theme/builtin.rs]
tests: [crates/mutable-gui/tests/theme_builtin.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test theme_builtin"
red_check: true
---
## Behaviour

`theme::builtin(BuiltinTheme) -> Theme` returns Studio Dark, Studio Light and High Contrast,
written from the `--role-*` values of `design/ui/tokens.css`; `BuiltinTheme::id()` returns
`studio-dark`, `studio-light`, `high-contrast`.

## Acceptance

- [ ] The test reads `concat!(env!("CARGO_MANIFEST_DIR"), "/../../design/ui/tokens.css")` and,
  for `:root` (Studio Dark), `.theme-studio-light` and `.theme-high-contrast`, asserts that each
  of the 20 `--role-<name>: #rrggbb` values equals the theme's colour for that role with alpha
  `ff`, and that each theme holds exactly the 20 roles.
- [ ] Names `Studio Dark`, `Studio Light`, `High Contrast`; ids as above.
- [ ] Surfaces per choice 18: `canvas` and `display` solid background, `panel` solid surface,
  `control` solid surface-raised; typefaces body `Inter`, heading `Inter`, value `Hack`.
- [ ] Shape: radius 8, border 1, knob style arc, track 4, handle 14; High Contrast border 2 and
  track 6.
- [ ] R-107: in High Contrast, `text` and `text-muted` on `background`, `surface` and
  `surface-raised` (six pairs) are each ≥ 7.0 by `theme::contrast`.
- [ ] R-109: `focus` against `background` and against `surface` is ≥ 3.0 in all three themes.
- [ ] `theme/mod.rs` gains `pub mod builtin;` and re-exports `builtin` and `BuiltinTheme`.

## Out of scope

- Resolving roles to egui colours (P01-T15); theme editing (Phase 9).
