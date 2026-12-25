```yaml
lens: code-affected-set
outcome: reported
```

Task: as the code-affected-set lens, find what the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **`OwnAccountFile` renamed to `OwnSettingFile`:** callers are `placeaccount.go`, `pawlwiring.go`, `autonomyset.go` and `recordsfamily_beam_test.go`. No old name is left in `internal`, `cmd`, `docs`, `pattern`, or the hub's stencils and specs. Covered.
2. **`AutonomyQuietly` now returns a state:** callers are `barpush.go` and `viewcli/header.go`. Covered.
3. **`ReadAutonomyState` behind `AutonomyWithRefusal` and `AutonomyWithRefusalFromBoard`:** `beammodes.go`, `dobbydeps.go` and `orchcli/notify.go` keep their signatures and results. Covered.
4. **`SetAutonomy` writes when the asked level is only inherited:**
   - The callers are the bar click and the hub view's prime setter. The prime always counts as its own, so its no-write case is unchanged.
   - The sentence in `docs/hub-view.md:174-176` still holds. Covered.
5. **Removing the level as a click value:**
   - The landing's config notice already leaves out `beam.autonomy` for every landing (`internal/landingshed/confignotice.go:18-19`), so a dropped level is not reported. Covered.
   - The `set-autonomy` row of the settlement table, and its rendering in the overview, are **not covered** (finding 1).
6. **State line words and label:**
   - The set is `barstate.go`, `bar.go`, `panebin.go`, their tests, `reedengine/doc.go:196`, `reedcli/doc.go:11` and the three tmux recordings.
   - The words and labels are covered, but one recording changed in an unrelated way (finding 2).
7. **`inherited` and `from` in `lym beam autonomy`:**
   - The verb's help, `beamcli/doc.go`, the overview and the view test are updated.
   - The stencils and specs that cite the verb only use its table rows. Covered.
8. **A new beam drops `beam.autonomy`:**
   - `pawlwiring.go`, `pawlengine/doc.go`, `deps.go`, `beamcli/doc.go` and the overview are updated.
   - `docs/reference/claude-accounts.md:111-115` covers only the account keys and stays true.
   - The `lym beam create` help is **not covered** (finding 3).
9. **PATTERN entries:**
   - `PATTERN-config-layers` and `PATTERN-autonomy-table` stay true.
   - No PATTERN change is declared.
10. **Commit messages:**
    - There are no departure trailers, and none are needed.
    - The `fix:` commit only re-records fixtures, so it needs no root cause.

**Findings**

1. **LOW, consistency: `internal/stopclass/actions.go`, `ActionSetAutonomy` text (also `docs/overview.md:3244`).**
   - Summary: the row that keeps the level for the operator says only "set beam.autonomy in a worktree's beam.yaml". Removing the key is now one of the toggle's three values and can change the level in force, but the row does not name it.
   - The sibling row `set-action-script` says "set or unset". The row is enforced only by the orch's role text, so its wording is the rule. An orch could read an `--unset autonomy` as falling under `set-other-key`, which is the orch's own step.
   - Evidence: `internal/stopclass/actions.go` (`ActionSetAutonomy`, `ActionSetOtherKey`, `ActionSetActionScript`), `docs/overview.md:3244` and `:3249`.
   - Fix: write "set or unset" in the row, and render the overview table again.

2. **LOW, consistency: `internal/testkit/tmuxrec/testdata/session-not-started.json:866-867`.**
   - Summary: the new recording replaces a successful `cap-memory` answer with a failure ("the scope lym-pane-{pid:4}.scope is inactive, so process {pid:4} never joined it").
   - The toggle change does not cause this, and the commit message does not mention it. Replays of this scenario now take the uncapped-pane path. The other two recordings still hold the successful answer.
   - Evidence: lines 866-867 of that file; `session-paste.json:866-867`; `capMemory` in `internal/testkit/tmuxrec/tmuxrec.go`, which replays the recorded error.
   - Fix: record that one scenario again until the cap succeeds, with `lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write &lt;dir&gt;`.

3. **NIT, consistency: `internal/beamcli/cli.go:750`.**
   - Summary: the `lym beam create` help says what a new beam starts with, but names only `beam.pull_request`. The package doc beside it now also says that the beam starts with no `beam.autonomy` and inherits its level.
   - Evidence: `internal/beamcli/cli.go:750`, and `internal/beamcli/doc.go` as the diff leaves it.
   - Fix: add one sentence saying that the beam inherits `beam.autonomy` until it is set there.

**Tool calls (5)**

1. Grep for `OwnAccountFile` and new-beam wording, for callers and docs outside the diff.
2. Grep for texts naming the verb, the toggle or the unset, across `pattern`, docs, stencils and specs. My context held only a truncated listing.
3. Read `autonomytoggle_test.go` and searched the `reedengine` and `reedcli` package docs, which I had not read.
4. Read the `beam create` help, the overview's table rows, `claude-accounts.md:108-116` and the recording test's command. The first two greps pointed there.
5. Grep for config keys in the landing and fabric code, then a read of `confignotice.go` and `landingdeps.go`, to see whether a landing carries or reports the dropped key. This took two shell calls, so the total is 6.

I created no throwaway repository.
