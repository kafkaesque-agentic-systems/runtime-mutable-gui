# Ticket review: Phase 1

Date: 2026-11-23
Reviewer model: Claude Sonnet 5.5 (sub-agent, fresh context, given only the review brief)
Tickets written by: Claude Opus 5.5
Scope: `.tickets/phase-01/ticket-01.md` to `ticket-47.md`, all `todo`.

## Review as received

Review of `.tickets/phase-01/` (all 47 todo). I changed no file. `python3 tools/devpipe/run.py lint tickets` gives 0 errors. Its 10 warnings only note shared files, and `blocked_by` already serialises every writer of a shared file. The `uuid`/`serde`/`thiserror` dependencies, the testkit re-export of `egui_kittest`, the nice-plug 0.4.2 and nice-plug-egui 0.6.0 APIs the tickets name, and the T01–T47 order all check out. Findings follow, worst first.

**P01-T26, P01-T27, P01-T28 — blocks the ticket — Q6 (ticket wording; the plan is right)**
- A one-float generated layout is 752 × 204, not 752 × 200. Step 1.5 says the canvas is `max(200, 64 + 116 × rows + 24)`, which for one row is 204. T09 pins only the 200 floor for zero parameters, so no ticket states 204 for one float.
- T26: "in a 752 × 200 window the knob's rect is (32, 72)–(104, 172); in 1,504 × 400 … (64, 144)–(208, 344); in 752 × 300 … (32, 122)–(104, 222)". With a 204 canvas these give scale 0.98 and 1.96. The 752 × 300 case gives y = 120 (offset 48), not 122.
- T27: "window 752 × 200 (one float)" would be 752 × 204.
- T28: a 100 px drag in a 752 × 200 window is 102 canvas units, which gives 0.71 and misses the ±0.005 tolerance. "In a 1,504 × 400 window … 200 px up" has the same flaw.
- Smallest change: use windows 752 × 204, 1,504 × 408 and 752 × 304 (knob rect in the last: (32, 122)–(104, 222)), and window 752 × 204 in T27.

**P01-T10, T14, T20, T24, T25 (fix in T02, T03, T04) — blocks the ticket — Q1**
- T02 gives `Size`, `Grid` and `Frame` only `Debug, Clone, PartialEq`; T04 does the same for `Rgba` and `WindowSize`. T03 states no derive list for `Orientation`, `Presentation`, `Align` and `Fit`.
- The fixed signatures take them by value without consuming them: T10 `contrast(a: Rgba, b: Rgba)`; T14 `fit(canvas: Size, …)`, `window_for_request(canvas: Size, requested: WindowSize)`, `initial_window(canvas: Size)`, `resize_limits(canvas: Size)`; T20 `tab_rects(…, orientation: Orientation)`; T24 `entry_at(…, presentation: Presentation, …)`; T25 `tab_at(…, orientation: Orientation, …)`.
- Workspace clippy pedantic `needless_pass_by_value` then fails `-D warnings` for non-`Copy` types. These tickets cannot add `Copy` because `layout.rs`, `element.rs`, `instance.rs` and `theme.rs` are not in their `writes:`.
- Smallest change: add `Copy, Eq` to the derives in T02 (`Size`, `Grid`, `Frame`), `Copy` to the T03 enums, and `Copy, Eq` to T04 (`Rgba`, `WindowSize`). T01 already does this for its enums. Also say `Corner` derives `Copy` in T26.

**P01-T19 — blocks the ticket — Q1**
- Acceptance: "A panel whose surface fill is `{"solid": "surface"}` is filled with the surface colour". Drawing needs `Theme.surfaces`.
- T15 `ResolvedTheme` holds only role colours, shape tokens and font families, and `ElementView` carries only `&ResolvedTheme`. T15 owns `resolve.rs` and T19 cannot edit it.
- Smallest change: T15 adds `surface(SurfaceRole) -> Color32` resolved from `Theme.surfaces` (solid fills only in Phase 1), with a test: Studio Dark `panel` is the surface colour, `control` is surface-raised, `canvas` and `display` are the background.

**P01-T13 — wrong result — Q5 and Q3**
- "lays out … in each of the five families and the `ICON_MENU` glyph" does not say which family carries the glyph.
- `egui_material_icons::font_insert()` registers the font only in `Proportional` (lowest priority) and `material-icons`. The `mg-*` chains defined in the ticket have no icon font, and egui_kittest panics on a missing glyph.
- Smallest change: say the glyph is laid out in `FontFamily::Name("material-icons")` or `Proportional`, or add the icon font to the `mg-tool` chain.
- `install` calls `set_fonts` and then `add_font`. In egui 0.37 `add_font` skips the insert when the current definitions already hold `material-icons`. If the replacement is still pending in that pass, the icon font is lost on the reinstall T26 performs after `editor_opened`.
- Add an acceptance line: call `install` twice, then lay out `ICON_MENU`.

**P01-T35 — wrong result — Q3 and Q5**
- The only tests are the config accessor, `resize_hint_for`, `Arc::ptr_eq` and `editor(params).is_some()`. These Acceptance lines have no check: "`build` keeps a `NiceParamSource` … calls `editor_opened`"; "`ui` runs `frame`"; "`resized` calls `window_resized`"; "`editor_closed` calls `editor_closed`"; `spawn` calling `resolve` (R-112) and opening at `window()` (R-060).
- This is the plan's step-1.23 behaviour in name only; a missing `resolve` or `editor_closed` call passes `verify` and surfaces only in T47.
- Smallest change: put the app logic in a type taking `&dyn ParamSource` and the shared state, then test it with `FakeParamSource` (open, drag, close records `End`; resized then published; first open publishes).
- "`resized` calls `window_resized`" does not say whether to store baseview's `WindowSize.logical` or `.physical`. The spec stores logical pixels, and `from_size(window(), 1.0)` needs an explicit `LogicalSize`. This comes from the ticket and plan 1.23 wording. Say "logical" in T35.
- `window_for_request` (T14) is never called by T35, although T29 says "used by the adapter". R-059's "request answered with size for scale 0.5" is delivered at runtime by `ResizeHint::adjust_size`, which no test exercises. Add a T35 test: `resize_hint_for(800 × 500).adjust_size(240 × 150 …)` gives 400 × 250. Drop the "used by the adapter" claim from T29, or call the function.
- `NiceEguiApp: Send + 'static` forces `EditorState: Send`. T26–T31 do not require this and T35 cannot touch core files. Add `assert_send::<EditorState>()` to the T26 test.

**P01-T04 — unclear — Q5 (ticket wording)**
- The `Fill` JSON `"angle_deg":90` has no stated type. If it is `f32`, re-encoding writes `90.0`. As text or as a `serde_json::Value` that differs from `90`, and "re-encodes to an equal value" does not say which comparison is meant.
- Smallest change: declare `angle_deg: f32` and assert `decode(encode(x)) == x`, or write `90.0` in the fixture.

**P01-T12 — unclear — Q5 (ticket wording)**
- The test pins colours, shadow, 0.09 s, menu button and row. It does not pin text sizes 11/12/13, spacing 4/8/12/16, bar 36, rail 44, inspector 264 or radii 4/6/10. It does not pin scrim `rgba(8,9,11,0.55)`, grid `rgba(255,255,255,0.07)` or reserved `rgba(90,171,255,0.18)`. Alpha rounding is unspecified (only the shadow gets 115).
- Smallest change: list those constants with their u8 alphas (140, 18, 46), or say "every `--tool-*` value of tokens.css".

**P01-T21 — unclear — Q5 and Q6 (plan 1.13 and ticket)**
- Nothing says what `store_incoming` does to the kept mark. If it leaves the mark set, a valid state the host loads later (R-116) is shown but every later `publish` is ignored.
- Smallest change: add an acceptance line, `keep_unreadable(..)` then `store_incoming("x")`, with the chosen `is_kept()` result.

**P01-T27 — wrong result — Q3**
- "At the start of every frame a changed `generation()` decodes again" and "one that fails … is kept" are tested only for the first resolve.
- Add: after a good first frame, `store_incoming("not json")`, then a frame, gives `is_kept()` true and a later `set_current_page` leaves `load()` unchanged. Otherwise the editor overwrites the user's unreadable bytes (R-118, I-16).

**P01-T28 — wrong result — Q3**
- The ticket claims `travel_to_normalized` and `normalized_to_travel`, but every test uses the identity 0–1 binding. A knob that ignores `min`, `max` and `reversed` passes.
- Add a drag on a binding 0.25–0.75 reversed from full travel, giving 0.25 (R-033).

**P01-T33 — unclear — Q5 (ticket wording)**
- "declared in this order: `#[nested(group = "Filter")]` holding `cutoff` …, `enabled` …, `mode` …, `secret`" reads as four fields in the group. The expected group paths are `["Filter"], [], [], []`.
- Rewrite: `cutoff` in a nested group "Filter"; `enabled`, `mode` and `secret` at the top level.

**P01-T36, P01-T37 — wrong result — Q3**
- T36: "Each float's default … equals the table" is checked only for six floats.
- T37: "Every float has a formatter of its row's kind" has no test; only about 20 values are asserted.
- Add one loop over all floats: `normalized_value_to_string(default, true)` is non-empty and carries the row's unit, and `string_to_normalized_value` of that text (and of the number alone) round-trips to the default.

**P01-T17, T18, T19, T20, T21, T30, T31 — unclear — Q3**
- These Acceptance lines have no check in `verify`: "no `Color32` literal" (T17–T20); "no active-theme lookup" (T30, T31); "`persist.rs` holds no `Mutex`/`RwLock`/`serde_json`" (T21); "An unbound switch or selector draws every slot in the disabled colour" (T18; no picture shows it); "repaints are requested only while it fades" (T30).
- T34 already has a source-scan test with a probe proving it can fail. Reuse that pattern. For T30, assert `ctx.has_requested_repaint()` once idle. For T18, inspect the painted shapes or add an unbound picture.

**P01-T09 — unclear — Q6 (plan step 1.5, not the ticket)**
- Step 1.5 has no Guards statement. GD-4 caps a layout at 64 pages and 2,000 elements, and step 2.1 will refuse a larger one.
- The generator can exceed that. About 980 booleans (label plus switch each) give more than 2,000 elements, and 3,100 floats give more than 64 pages. The plugin's own published state would then be unreadable in Phase 2.
- Smallest change: add to step 1.5 and T09 whether the generator caps or truncates, and with what notice.

**P01-T31 — unclear — Q5**
- The menu "opens above the button". For `TopLeft` and `TopRight` that is off-screen, and only the default corner is tested. Say where it opens for the other corners.
- It also asserts no check mark on the current page, although `ICON_CHECK` is specified.

**P01-T42, T43, T44 — unclear — Q3**
- T42: the current `docs/ARCHITECTURE.md` already contains `I-05`, `I-06` and `EditorState::frame`, so three of its five greps pass now and `red_check` is false.
- T43: `grep -q '0.5'` has an unescaped dot.
- Add greps for `chrome_editor_menu.rs`, `persist_cell.rs` and `ElementView`/`entries`.
- The T42 "invariants in force" list (I-03, I-05, I-06, I-12, from plan 1.28) omits I-02 (T34 scan), I-04 (T23), I-14 and I-20 (T06) and I-21 (T30, T31), which have tests in this phase.

**Whole phase**
- No plan step is split badly. T35 joins the builder and the editor, and T16 joins the view, the drawn record and `caption_text`, but both follow one plan step each.
- Questions 2 and 4: I found no ticket whose behaviour an earlier ticket already supplies, and none that changes a count another test makes.
- Step 1.8's `window_for_request` and R-059 are covered in name only (see T35).
- Plan steps 1.23 (adapter wiring, R-060, R-025 and R-112 at adapter level) and 1.19's "animation frames only during the fade" are covered in name only (see T35 and the structural-checks finding).
- For T35's "accessor of the Engineer's choice": later steps that assert the builder options (2.13 onward) cannot name it. Fix the accessor name now.

## What was done

- **T26, T27, T28 (752 × 204).** Accepted. Windows are now 752 × 204, 1,504 × 408 and 752 × 304. T27 uses window 752 × 204. T09 gained "one control → 752 × 204".
- **T02, T03, T04, T26 (`Copy`).** Accepted. `Size`, `Grid`, `Frame`, `Rgba` and `WindowSize` derive `Copy, Eq`. The four T03 enums and `Corner` derive `Copy, Eq`.
- **T19 / T15 (surface fill).** Accepted, in a slightly different form. T15's `ResolvedTheme` keeps the theme's fills (`fill(SurfaceRole) -> &Fill`) and tests Studio Dark's four. T19 draws from `view.theme.fill(surface)`. It is a fill and not a single colour, so non-solid fills stay possible in Phase 9.
- **T13 (icon glyph).** Accepted. `ICON_MENU` is laid out in `material-icons`. A second `install` followed by the glyph is now an Acceptance line.
- **T35 (adapter wiring).** Accepted, and T35 was rewritten:
  - `config()` is the fixed accessor name.
  - `prepare()` resolves and returns `window()`. It is tested for R-112 (publishes) and R-060 (returns the resized size).
  - The egui app is a public `MutableGuiApp` with `open`, `frame`, `resize` and `close`. A harness test records a drag's gestures and the `End` on `close()`.
  - `resize` takes the logical size.
  - R-059 is tested through `ResizeHint::adjust_size`.
  - T26 asserts `EditorState: Send`.
  - T29 no longer claims the adapter calls `window_for_request`.
  - T33 adds `egui` as an adapter dev-dependency for this harness.
- **T04 (`angle_deg`).** Accepted. `angle_deg` and `amount` are `f32`, and the line asserts that decoding the encoding gives the value again.
- **T12 (tool constants).** Accepted. Every size is listed, plus the three translucent colours with alphas 140, 18 and 46.
- **T21 (kept mark).** Settled from the plan. Step 1.13 gives `store_incoming` no effect on the mark, and Step 2.15 says the editor "leaves preserving" when a new string reads. T21 asserts the mark stays. T27 now calls `discard_kept` when a later readable string arrives, and tests the later-unreadable and later-readable cases.
- **T27 (later loads).** Accepted, as above.
- **T28 (sub-range drag).** Accepted. Added R-033: a knob bound 0.25–0.75 reversed, at 0.75, dragged up 200 units, gives 0.25.
- **T33 (wording).** Accepted. Rewritten.
- **T36, T37 (all floats).** Accepted:
  - T36's test holds the 63-row default table and checks every row.
  - T37 loops over every float, checking that the default text carries its unit and that parsing that text round-trips.
  - The review's "number alone" round trip was not taken: `1.24` alone parses as Hz, not kHz.
- **T17–T21, T30, T31 (structural checks).** Accepted:
  - Each of these tickets now has a source scan in its test, with a probe string that the scan rejects.
  - T18 gained a `controls-unbound` picture.
  - T30 requires `harness.run()` to settle with the pointer near and far.
  - T31 asserts that the current row is marked selected.
- **T42, T43 (docs greps).** Accepted. T42 greps for `persist_cell.rs`, `chrome_editor_menu.rs`, `entries` and I-21, which fail today, and lists I-02, I-04, I-14, I-20 and I-21. T43's grep is `0[.]5`.
- **T09 (generator beyond GD-4).** Traced to plan step 1.5. The owner answered on 2026-11-23: cap now and add the notice later.
  - Step 1.5 gained a Guards line: controls are placed in declaration order while the layout stays within 64 pages and 2,000 elements; Phase 2 adds the notice with Step 2.10.
  - T09 tests three cases: 4,000 floats give 40 pages and 2,000 elements; 1,000 booleans give 979 switches; 70 one-float groups give 64 pages.
- **T31 (menu in the top corners).** Traced to plan step 1.20. The owner answered on 2026-11-23: the menu opens toward the window's centre, aligned to the button's outer edge. Step 1.20's Builds and T31 say so, and T31 tests `BottomRight` and `TopLeft`.
- **Owner, 2026-11-23, not from the review.** Step 1.16 gained a Guards line: GD-3 holds, and GD-7 applies. T28 tests GD-7 on an absent parameter and on a null binding.
- **Owner, 2026-11-23: plan corrections approved.** Each affected step of Phase 1 in `DEV_PLAN.md` carries a `- Ticketing:` line with them. The 47-ticket granularity is approved.
- **Also fixed while waiting for the review.** `blocked_by` edges: T30 now waits for T26 (`Corner`), not T29. T31 waits for T30 and T29. T35 waits for T34 and T29.
