---
id: P01-T47
title: Phase 1 host check and exit demo
plan_ref: "Phase 1, step 1.30 and the exit demo"
requirement: R-110
mode: hitl
host: mac
blocked_by: [P01-T01, P01-T02, P01-T03, P01-T04, P01-T05, P01-T06, P01-T07, P01-T08, P01-T09, P01-T10, P01-T11, P01-T12, P01-T13, P01-T14, P01-T15, P01-T16, P01-T17, P01-T18, P01-T19, P01-T20, P01-T21, P01-T22, P01-T23, P01-T24, P01-T25, P01-T26, P01-T27, P01-T28, P01-T29, P01-T30, P01-T31, P01-T32, P01-T33, P01-T34, P01-T35, P01-T36, P01-T37, P01-T38, P01-T39, P01-T40, P01-T41, P01-T42, P01-T43, P01-T44, P01-T45, P01-T46]
status: todo
read:
  - {path: docs/qa/phase-01.md}
  - {path: README.md}
  - {path: docs/RUNBOOK.md}
writes: [docs/qa/phase-01.md]
tests: []
verify: "grep -q '^Signed off: yes' docs/qa/phase-01.md"
red_check: false
---
## Behaviour

The owner performs the seven checks of `docs/qa/phase-01.md` and the Phase 1 exit demo in
Bitwig 5.3.13 on macOS, following `README.md` and `docs/RUNBOOK.md`, writes `pass` or what
failed on each `Result:` line, and changes the last line to `Signed off: yes` when all pass.

## Acceptance

- [ ] `python3 tools/devpipe/run.py ui compare S-13` is run and its picture judged (check 7).
- [ ] Exit demo: bundle and install Reference FX; insert it on a Bitwig track; see the generated
  pages; drag Cutoff; flip Key Track; set Mode to HP from its dropdown; switch pages from the
  tabs and from the menu button; resize the window to both limits; save, close and reopen the
  project and find the same page and window size.
- [ ] Each of the seven `Result:` lines reads `pass` or names what failed.
- [ ] When all seven pass, the last line reads `Signed off: yes`; a failure becomes a fix
  ticket in this phase before sign-off.

## Out of scope

- Fixing what fails inside this ticket: each failure gets its own ticket.
