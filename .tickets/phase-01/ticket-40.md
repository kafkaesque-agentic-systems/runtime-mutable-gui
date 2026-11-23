---
id: P01-T40
title: S-13 generated default screen
plan_ref: "Phase 1, step 1.27"
requirement: R-003
mode: afk
host: mac
blocked_by: [P01-T39]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.27 —"}
  - {path: DEV_PLAN.md, section: "Test commands"}
  - {path: design/ui/S-13-generated.html, lines: "11-40"}
  - {path: design/UI.md, section: "S-13"}
  - {path: examples/reference-plugin/tests/common/mod.rs}
  - {path: examples/reference-plugin/tests/round_trip.rs}
  - {path: crates/mutable-gui-testkit/src/lib.rs}
  - {path: crates/mutable-gui/src/render/drawn.rs}
writes: [design/UI.md]
tests: [examples/reference-plugin/tests/screen_s13.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-reference --test screen_s13 && python3 tools/devpipe/run.py ui compare S-13"
red_check: false
---
## Behaviour

`examples/reference-plugin/tests/screen_s13.rs` proves S-13 on Reference FX and records its
picture: a reference fixture without an embedded default, a 752 × 436 harness, a click on the
`Modulation` tab, then `snapshot_on_macos(&mut harness, "S-13-generated")`, written once with
`UPDATE_SNAPSHOTS=1` and then compared; the picture lands through `scope_allow`. `design/UI.md`
S-13 gets `Built: examples/reference-plugin/tests/snapshots/S-13-generated.png`. This ticket
adds no product code: the screen is what P01-T09 to P01-T39 build.

## Acceptance

- [ ] The page names are `Reference FX`, `Filter`, `Drive`, `Compressor`, `Modulation`,
  `Output` and the canvas is 752 × 436.
- [ ] After the click on `Modulation`, `drawn()` holds 18 elements in this order and place: label
  `Reference FX` (24, 16, 200 × 28) and page tabs (232, 16, 496 × 30); knobs `LFO 1 Rate` (32, 72)
  and `LFO 1 Depth` (120, 72), each 72 × 100; label `LFO 1 Shape` (204, 94, 80 × 18) and its
  dropdown (204, 118, 80 × 26); label `LFO 1 Sync` (292, 94) and its switch (314, 118, 40 × 28);
  the same four for LFO 2 from x = 384; then knobs `Env Attack`, `Env Release`, `Env Amount`,
  `Mod Smooth` at y = 188, x = 32, 120, 208, 296.
- [ ] The `LFO 1 Rate` knob shows `2.40 Hz` and caption `LFO 1 Rate`.
- [ ] The S-13 `Built:` line names the picture, and `python3 tools/devpipe/run.py ui compare S-13`
  exits 0.

## Out of scope

- Product code changes: if the picture or the places differ from the mockup, stop and report.
