---
id: P01-T37
title: Reference parameter texts and parsers
plan_ref: "Phase 1, step 1.24"
requirement: R-026
mode: afk
host: mac
blocked_by: [P01-T36]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.24 —"}
  - {path: DEV_PLAN.md, section: "Reference plugin parameters"}
  - {path: examples/reference-plugin/src/params.rs}
  - {path: examples/reference-plugin/tests/params.rs}
writes: [examples/reference-plugin/src/params.rs]
tests: [examples/reference-plugin/tests/params.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-reference && cargo xtask bundle mutable-gui-reference --release && sh tools/validate-clap.sh"
red_verify: "cargo test -p mutable-gui-reference --test params"
red_check: true
---
## Behaviour

Every float of `RefParams` gets the formatter and parser of Step 1.24, added to `params.rs` by
edit; the unit is part of the formatter's text and U+2212 is the minus sign. Each parser accepts
a number with or without its unit.

## Acceptance

- [ ] Default texts, from `normalized_value_to_string(default, true)`: `cutoff` `1.24 kHz`,
  `resonance` `35 %`, `filter_env_amount` `+0 %`, `drive` `8.8 dB`, `threshold` `−18.0 dB`,
  `ratio` `4.0 : 1`, `attack` `8 ms`, `release` `120 ms`, `makeup` `+3.5 dB`, `out_level`
  `−1.5 dB`, `mix` `100 %`, `lfo1_rate` `2.40 Hz`, `out_pan` `C`.
- [ ] Other texts: `hp_cutoff` at 20 Hz `20 Hz`; `env_attack` at 0.5 ms `0.5 ms`; `drive_bias`
  at 0 `+0.00`; `out_pan` at −30 `L 30` and at +25 `R 25`; `mod_env_amount` at +40 `+40 %`;
  `input_gain` at −6 dB `−6.0 dB`.
- [ ] Parsers: `cutoff` from `1000` and from `1 kHz` gives the normalized value of 1,000 Hz;
  `input_gain` from `−6 dB` and from `-6` gives 0.375.
- [ ] For every float (one loop over `param_map()`): the default's text ends with its row's
  unit (` dB`, ` Hz` or ` kHz`, ` ms`, ` %`, ` : 1`; pan and bias have none), and parsing that
  text gives the default's normalized value within 1e-3 (`C` for `out_pan` included).
- [ ] clap-validator reports no failure.

## Out of scope

- Enum labels and ranges (P01-T36); the DSP (P01-T38).
