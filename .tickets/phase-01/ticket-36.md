---
id: P01-T36
title: Reference plugin parameters declared
plan_ref: "Phase 1, step 1.24"
requirement: none
mode: afk
host: mac
blocked_by: [P01-T35]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.24 —"}
  - {path: DEV_PLAN.md, section: "Reference plugin parameters"}
  - {path: DEV_PLAN.md, section: "Identifiers"}
  - {path: examples/reference-plugin/Cargo.toml}
  - {path: examples/reference-plugin/src/lib.rs}
  - {path: examples/reference-plugin/tests/process_smoke.rs}
  - {path: crates/mutable-gui-nice/src/lib.rs}
  - {path: crates/mutable-gui-nice/src/persist.rs}
  - {path: tools/validate-clap.sh}
writes: [examples/reference-plugin/Cargo.toml, examples/reference-plugin/src/lib.rs, examples/reference-plugin/src/params.rs]
tests: [examples/reference-plugin/tests/params.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-reference && cargo xtask bundle mutable-gui-reference --release && sh tools/validate-clap.sh && python3 tools/check-stack.py"
red_verify: "cargo test -p mutable-gui-reference --test params"
red_check: true
---
## Behaviour

`examples/reference-plugin/src/params.rs` declares `RefParams` with the 63 parameters of
"Reference plugin parameters" in that order, ranges, defaults and enum labels as listed; the
groups are `#[nested(group = "…")]` structs; `#[persist = "mutable-gui"] pub ui: PersistedUi`.
`RefParams::new(ui: PersistedUi)` is what P01-T39 calls with `gui.persisted()`;
`RefParams::default()` is `new(PersistedUi::default())` (Step 2.12 needs it), and `RefFx`
uses it until P01-T39.

## Acceptance

- [ ] `param_map()` ids equal the 63 ids of the table in order; group strings are `""` for the
  first 4 and `Filter`, `Drive`, `Compressor`, `Modulation`, `Output` for 12, 8, 17, 12 and 10.
- [ ] The test holds the table's id and plain default for all 63 parameters and checks each:
  a float's default previewed as a plain value within 1e-3 (`cutoff` 1,240, `threshold` −18,
  `ratio` 4, `out_level` −1.5, `out_pan` 0, …), a boolean's and an enum's default value.
- [ ] Each float's range ends match the table, and those marked skewed use
  `FloatRange::Skewed` with `FloatRange::skew_factor(-2.0)` (`cutoff` at normalized 0.5
  previews below 10,010 Hz, the linear midpoint).
- [ ] Enum labels: `quality` Eco, Normal, High (default Normal); `filter_mode` LP, BP, HP, Notch;
  `filter_slope` `12 dB`, `24 dB`; `drive_type` Tanh, Hard, Fold; `comp_detect` Peak, RMS;
  `comp_character` Clean, Warm, Punch; LFO shapes Sine, Triangle, Saw, Square (LFO 2 default Saw).
- [ ] `bypass` is the bypass parameter (`make_bypass()`); `serialize_fields()` holds key `mutable-gui`.
- [ ] The reference `Cargo.toml` gains the dependency `mutable-gui-nice` (path
  `../../crates/mutable-gui-nice`); `lib.rs` gains `pub mod params;` and re-exports `RefParams`;
  `process_smoke.rs` still passes; clap-validator reports no failure.

## Out of scope

- Value texts and parsers (P01-T37); the DSP (P01-T38); the editor (P01-T39).
