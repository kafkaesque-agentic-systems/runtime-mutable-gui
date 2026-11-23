---
id: P01-T14
title: Canvas transform and window sizes
plan_ref: "Phase 1, step 1.8"
requirement: R-058, R-059, R-061
mode: afk
host: any
blocked_by: [P01-T04, P01-T10]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.8 —"}
  - {path: design/SPECIFICATION.md, section: "R-058 —"}
  - {path: design/SPECIFICATION.md, section: "R-059 —"}
  - {path: design/SPECIFICATION.md, section: "R-061 —"}
  - {path: crates/mutable-gui/src/lib.rs}
  - {path: crates/mutable-gui/src/model/layout.rs, lines: "1-80"}
  - {path: crates/mutable-gui/src/model/instance.rs}
writes: [crates/mutable-gui/src/lib.rs, crates/mutable-gui/src/render/mod.rs, crates/mutable-gui/src/render/canvas.rs]
tests: [crates/mutable-gui/tests/render_canvas.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui --test render_canvas"
red_check: true
---
## Behaviour

`render::canvas::CanvasTransform::fit(canvas: Size, window: egui::Rect)` scales the canvas
uniformly by `min(window.w / canvas.w, window.h / canvas.h)`, centred, and reports the uncovered
bars. The window-size rules other tickets call are, with these signatures:
`window_for_request(canvas: Size, requested: WindowSize) -> WindowSize`,
`initial_window(canvas: Size) -> WindowSize`,
`resize_limits(canvas: Size) -> (WindowSize, WindowSize)`.

## Acceptance

- [ ] R-058: a 1,200 × 400 canvas in a 600 × 600 window at the origin has scale 0.5,
  `canvas_rect()` (0, 200)–(600, 400) and `bars()` [(0, 0)–(600, 200), (0, 400)–(600, 600)].
- [ ] An 800 × 500 canvas in 1,000 × 500 has scale 1.0 and bars (0, 0)–(100, 500) and
  (900, 0)–(1,000, 500); an exact fit has no bars.
- [ ] `to_screen` maps canvas (1,200, 400) to (600, 400) in the first case; `to_canvas` inverts it.
- [ ] R-059: for an 800 × 500 canvas, a request of 240 × 150 (scale 0.3) gives 400 × 250; 4,000 ×
  2,500 (scale 5) gives 3,200 × 2,000; 900 × 520 is returned unchanged.
- [ ] R-061: `initial_window(800 × 500)` is 800 × 500.
- [ ] `resize_limits(752 × 436)` is (376 × 218, 3,008 × 1,744).
- [ ] `lib.rs` gains only `pub mod render;`; `render/mod.rs` only `pub mod canvas;`.

## Out of scope

- Drawing the bars and the window-size memory (P01-T26, P01-T29); the host's resize hint (P01-T35).
