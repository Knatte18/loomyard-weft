# Card 5 — reedengine-pure-rule-rows

**Create:**
- `plan:internal/reedengine#TestPruneWindowGroups` -> `func TestPruneWindowGroups(t *testing.T)`
- `plan:internal/reedengine#TestPinArgvs` -> `func TestPinArgvs(t *testing.T)`

**Delete:**
- `internal/reedengine#TestStatusFormats_RunNoJob`

**Uses:**
- `internal/reedengine#pruneWindowGroups`
- `internal/reedengine#shellOptionArgvs`
- `internal/reedengine#statusFormatPinArgvs`

**Intent:**
D2's pure rules with no table get one: `pruneWindowGroups` in `internal/reedengine/ownwindow.go`, which makes no tmux call and gets a table only,
and the argv choices `shellOptionArgvs` and `statusFormatPinArgvs` in `internal/reedengine/windowsize.go`, which get table rows.
No production code changes.

`TestPruneWindowGroups` (tier0, `t.Parallel`) rows over built `ReedState` values:
a group a strand's `Display.Window` names stays; a group no strand names is deleted;
a strand with an empty `Display.Window` keeps no group; a state with no groups stays empty.
`TestPinArgvs` (tier0, `t.Parallel`) holds the rows of both argv choices:
`shellOptionArgvs` with an empty shell path yields nothing, and with a path yields the session-scoped `default-shell` and `default-command` pins on the target, never `-g`;
`statusFormatPinArgvs` yields six argvs, written out as literal rows rather than by iterating `statusFormats`:
`set-option -g status-format[0]` to `status-format[3]` naming `statusFormatButtons`, `statusFormatSessions`, `statusFormatToggles` and `statusFormatActions` in that order,
then `status-style` and `status-interval`, each with `-g`.
It takes in `TestStatusFormats_RunNoJob`'s assertion that no pinned value runs a job (`#(`), so that test is deleted.
The rows claim the index, scope and order of each pin; the format text is outside their claim, so they name it by its constant.
The plan tier0 budget: it adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** test-only; one tier0 test in `bar_test.go` folds into a new table, no production code changes.

**Commit:** 5: reedengine: table the window-group prune and the pin argvs
