```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record's board entry.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries and no `## Rulings`.
- **G1:** one button per autonomy level, `off`, `halts` and `full`, with the current level marked.
- **G2:** a click on a button sets that level at once.
- **G3:** spread the status bar over two rows so the added buttons fit, for example buttons on one row and status fields on the other.

**Changes and what each traces to**
- **C1, three autonomy buttons.** `bar.go`: `autonomyButtonPrefix`, `AutonomyButtonOff`/`Halts`/`Full`, the three button formats and `autonomyButtonsFormat` with the `auto` label. Only the current level's button is lit. Traces to G1.
- **C2, click dispatch carries the clicked button.** `bindings.go` `autonomyButtonCondition`, the prefix match `autonomy-*`. `panebin.go` `composeAutonomyClickCommand` passes `#{q:mouse_status_range}` to `AutonomySetVerb`. Traces to G2.
- **C3, the `beam autonomy-set &lt;button&gt;` verb replaces `autonomy-step`.** In `beamcli/autonomytoggle.go`: `autonomyButtonLevels` and `setAutonomy`. The write-nothing branch when the orch already reads the level is part of setting that level, since a click sets the level and does not step past it. In `beamcli/cli.go`: the registration. Traces to G2.
- **C4, the action row gets its own line.** `bar.go` splits the old line 3 into `statusFormatToggles` (status-format[2]) and `statusFormatActions` (status-format[3]). `windowsize.go` adds `statusFormats` and the loop in `statusFormatPinArgvs`, and pins `status` to `len(statusFormats)`. Traces to G3. The bar already had three lines, so "two rows" is read as spreading the crowded third line over two rows: toggles and autonomy buttons on one, the action row on the other. The entry calls its split an example, and the reading serves its purpose that the added buttons fit (`bar.go:15-16`, `bar.go:252-260`).
- **C5, renames.** `AutonomyToggle*` becomes `AutonomyButton*`, and `autonomyToggleWords` becomes `autonomyButtonWords` in `reedcli/barpush.go`. Forced by C1, since each word now also names its button's range.
- **C6, docs and comments.**
  - Docs: `docs/overview.md` at lines 727, 979 and 2304.
  - Package docs: `reedengine/doc.go`, `reedcli/doc.go` and `beamcli/doc.go`.
  - File and symbol comments: `slacktoggle.go`, `buttonrow.go`, and the comments in `bindings.go` and `windowsize.go`.
  - Forced by C1–C4, whose wording they would otherwise leave stale.
- **C7, tests and recordings.**
  - `reedengine`: `bar_test.go`, `bindings_test.go`, `bindings_integration_test.go`, `windowsize_test.go`, `attach_test.go` and `panebin_test.go`, plus the name comment in `bar_integration_test.go`.
  - `reedcli`: `barpush_test.go` and `smoke_selvage_keepalive_test.go`.
  - `beamcli`: `autonomytoggle_test.go` and `autonomytoggle_integration_test.go`.
  - The four `tmuxrec/testdata` recordings.
  - Forced by C1–C5, which change the asserted formats, call counts, verbs and `status` value.

**Goal points and the changes that build them**
- G1: C1, with C5 and C6 following from it.
- G2: C2 and C3.
- G3: C4.

**Findings:** none. Every change traces to a goal point or is an edit a traced change forces, and every goal point is built. No `Pattern-Departure:` trailer is present or needed.

Tool calls: none. I created no throwaway repositories.
