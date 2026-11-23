---
id: P01-T38
title: Reference DSP and the process call
plan_ref: "Phase 1, steps 1.25 and 1.26 (the process call)"
requirement: none
mode: afk
host: mac
blocked_by: [P01-T37]
status: todo
read:
  - {path: DEV_PLAN.md, section: "Step 1.25 —"}
  - {path: DEV_PLAN.md, section: "Step 1.26 —"}
  - {path: design/ARCHITECTURE.md, section: "I-01"}
  - {path: examples/reference-plugin/src/lib.rs}
  - {path: examples/reference-plugin/src/params.rs, lines: "1-120"}
  - {path: examples/reference-plugin/tests/process_smoke.rs}
writes: [examples/reference-plugin/src/lib.rs, examples/reference-plugin/src/dsp.rs]
tests: [examples/reference-plugin/tests/dsp.rs, examples/reference-plugin/tests/process_smoke.rs]
verify: "cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test -p mutable-gui-reference && cargo xtask bundle mutable-gui-reference --release && sh tools/validate-clap.sh"
red_verify: "cargo test -p mutable-gui-reference --test dsp --test process_smoke"
red_check: true
---
## Behaviour

`dsp::Dsp::new(sample_rate)` preallocates everything; `Dsp::process(&mut self, p: &DspParams,
left: &mut [f32], right: &mut [f32]) -> f32` (the block's largest gain reduction in dB) applies
input gain, a state-variable filter (mode, cutoff modulated by LFO 1 × `cutoff_lfo`,
resonance), drive `drive_curve(drive_db, x) = tanh(g·x) / tanh(g)` with `g = 10^(drive_db / 20)`,
a peak compressor (threshold, ratio, attack, release, makeup), output level and dry/wet mix;
`bypass` copies input to output bit for bit. `DspParams` is a plain struct of plain values.
`RefFx::process` reads `DspParams` once per block from the 16 parameters Step 1.24 names and
calls `Dsp::process`; no allocation, lock or system call in either.

## Acceptance

- [ ] With `bypass` on, a 512-frame stereo input (a ramp left, seeded noise right) comes out
  bit-identical.
- [ ] 512 frames of silence stay silence with default parameters, and the returned reduction is 0.
- [ ] `drive_curve(d, 1.0) == 1.0` for d in {0, 8.8, 24}; `drive_curve(8.8, x)` strictly
  increases over x = −1.0 to 1.0 in steps of 0.01.
- [ ] Two fresh `Dsp`s over the same input and parameters give bit-identical output.
- [ ] `process_smoke.rs` now asserts: `RefFx` with default parameters turns the 64-frame ramp
  into finite samples that differ from the input; with `bypass` set to on through its
  `ParamPtr`, the ramp passes through unchanged.
- [ ] `lib.rs` gains `pub mod dsp;` and the process call; clap-validator reports no failure.

## Out of scope

- The allocation test of the processing (Step 3.14); the editor (P01-T39).
