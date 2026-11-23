---
id: P01-T12
title: Tool style constants
plan_ref: "Phase 1, step 1.7"
requirement: none
mode: afk
host: any
blocked_by: [P01-T11]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.7 —"}
  - {path: design/DECISIONS.md, section: "D-36 —"}
  - {path: design/UI.md, section: "Visual language"}
  - {path: design/ui/tokens.css, lines: "1-54"}
  - {path: crates/mutable-gui/src/theme/mod.rs}
  - {path: crates/mutable-gui/src/theme/contrast.rs}
writes: [crates/mutable-gui/src/theme/mod.rs, crates/mutable-gui/src/theme/tool_style.rs]
tests: [crates/mutable-gui/tests/theme_tool_style.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test theme_tool_style"
red_check: true
---
## Behaviour

`theme::tool_style` holds the fixed `--tool-*` values of `design/ui/tokens.css` as
`egui::Color32` and `f32` constants, the one source of the tool layer's look (D-36, I-21): the
colours, scrim, handle, guide, grid and reserved hatch, text sizes 11, 12, 13, spacing
4/8/12/16, row 24, bar 36, rail 44, inspector 264, radii 4/6/10, menu button 24, the shadow and
the quick duration.

## Acceptance

- [ ] Background `#17181B`, raised `#222329`, hover `#2B2D34`, outline `#3A3D45`, text
  `#ECEDEF`, muted `#BEC1C8`, accent `#5AABFF`, on-accent `#0B0C0E`, warning `#F5B841`, danger
  `#FF7A7A`, handle `#FFFFFF`, guide `#FF5FD2`; the test asserts these opaque values.
- [ ] Translucent values, unmultiplied with alpha rounded to the nearest byte: scrim
  (8, 9, 11, 140), grid (255, 255, 255, 18), reserved (90, 171, 255, 46).
- [ ] The shadow is `egui::Shadow { offset: [0, 6], blur: 24, spread: 0, color: black at alpha 115 }`;
  the quick duration is 0.09 s; text sizes 11, 12, 13; spacing 4, 8, 12, 16; row 24; bar 36;
  rail 44; inspector 264; radii 4, 6, 10; menu button 24 (each asserted).
- [ ] Every D-36 pair is ≥ 7.0 by `theme::contrast`: text and muted on background, raised and
  hover (six pairs); accent on background; on-accent on accent; warning and danger on background.
- [ ] `theme/mod.rs` gains `pub mod tool_style;`.

## Out of scope

- Fonts (P01-T13); the active theme, which the tool layer never reads.
