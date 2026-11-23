---
id: P01-T10
title: Contrast ratio
plan_ref: "Phase 1, step 1.6"
requirement: R-104, R-105
mode: afk
host: any
blocked_by: [P01-T04, P01-T09]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.6 —"}
  - {path: design/SPECIFICATION.md, section: "R-104 —"}
  - {path: design/SPECIFICATION.md, section: "R-105 —"}
  - {path: crates/mutable-gui/src/lib.rs}
  - {path: crates/mutable-gui/src/model/theme.rs}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/theme/mod.rs, crates/mutable-gui/src/theme/contrast.rs]
tests: [crates/mutable-gui/tests/theme_contrast.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test theme_contrast"
red_check: true
---
## Behaviour

`theme::contrast(a: Rgba, b: Rgba) -> f32` is the WCAG 2.2 contrast ratio of two colours
(relative luminance from sRGB channels linearized with the 0.04045 threshold; alpha ignored),
and `theme::is_readable(ratio: f32) -> bool` is `ratio >= 4.5`.

## Acceptance

- [ ] Black on white and white on black are both 21.0 ± 0.05.
- [ ] `#777777` on white is 4.48 ± 0.01 and not readable; `#767676` on white is 4.54 ± 0.01 and
  readable (R-105).
- [ ] A colour against itself is 1.0; `#000000ff` and `#00000000` against white give the same
  ratio (alpha ignored).
- [ ] Both functions are reachable as `mutable_gui::theme::contrast` and
  `mutable_gui::theme::is_readable`; `lib.rs` gains only `pub mod theme;`.

## Out of scope

- The built-in themes (P01-T11) and the theme editor's display of ratios (Phase 9).
