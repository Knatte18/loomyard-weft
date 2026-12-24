```yaml
lens: code-affected-set
outcome: reported
```

Task: round 1 fork review of `0901d98a3..HEAD`, lens code-affected-set: find what the diff's changes force outside the lines it touches.

**Affected sets, per change**

1. **Declared PATTERN change** (never land a task an open action holds). Covered.
   - The `PATTERN.md` line and `pattern/PATTERN-landing.md` (opening and `## Held landings`) both landed.
   - PATTERN-action-scripts, PATTERN-dobby-runs and PATTERN-daemon-wakeups hold nothing I found the change makes false.
2. **`Task.Holds`, key `holds`.** Covered, except findings 4 and 5.
   - Code: replay fields, clone, prune, rename, removal guard, cycle check, stamp and locks, refusal on other kinds, JSON brief, upsert keys.
   - Text: upsert help, `doc.go`, board-entry-types-spec, hub-view, overview.
   - Raddle filing moves only `depends_on`, and `doc.go` states that.
3. **`WaitedOnBy(tasks, action)` signature and the ` (held)` mark.** Covered. The one non-test caller outside the package (`internal/actionengine/report.go:92`) is updated, and the hub view and board page render the strings unchanged.
4. **`parentlock.Wait.Hold` and the new `lym loom status` note.** Not fully covered.
   - Updated: `reviewstatus.go` and its test, and batten's `DeclaredWait`.
   - Still correct: `looparm.go` and `battencli/wire.go`, which treat any live record as activity.
   - Missed: `contracts/specs/loom-status-spec.md` (finding 1).
5. **`pause --after Finalize` now also ends the hold wait.** Not fully covered. `landingshed/doc.go` and the halt reason are updated. Missed: loom-status-spec (finding 2) and the `lym loom pause` help (finding 3).
6. **Board status `landing · Finalize · <handles>`.** Behaviour covered: readers go through `RunStatusProducer`, which drops the detail. One comment is incomplete (finding 6).
7. **A held run takes no run place.** Covered: callers, `HubSlots` doc, dobbyengine `doc.go` and passes comment, overview, PATTERN-landing. The `max_runs` template comments say "drives at once", and I raise nothing on them.
8. **Config key `holds_landings`.** Covered: spec, unknown-key message, template, doc, test, overview.
9. **`landing.deploy` versus an action.** Covered in the landing template, action template and overview.
10. **`HoldDeps` seam.** Covered: envkit, seam directives, intentionally-nil lists, landingdeps populated check, unbounded-wait ratchet.
11. **Test helper `requireHaltNoLanding`.** Covered. It lost its uses in `finalize_recheck_test.go` but is still used in `finalize_gate_test.go` (lines 270, 281, 309, 376, 500).
12. **Stencils.** None found that lists an action's fields, so none is left stale.
13. **Commit messages.** Five commits with no departure trailers, and I found none required.

**Findings**

1. **MEDIUM, consistency**: `contracts/specs/loom-status-spec.md`, section "The `waiting` key".
   - Summary: the spec does not describe the held-landing wait or its note.
   - The spec defines the wait record as one "a landing row writes while it waits for the parent lock", and gives one rendering, `<producer>: waiting for the parent lock on <branch> held by <slug> <elapsed>`.
   - The code now writes the same record with no lock wanted yet, and renders `<producer>: the landing is held by <holder> <elapsed>`.
   - Fix: add the held-landing wait to item 2 and its rendering beside line 198.
   - Evidence: `loom-status-spec.md:181,198`; `internal/loomcli/reviewstatus.go` (`parentLockWaiting`); `internal/landingshed/finalize_hold.go` (`holdWait.show`). `git diff --stat` shows the spec untouched.

2. **LOW, consistency**: `contracts/specs/loom-status-spec.md:101,115`.
   - Summary: the `pause_after` rule names only the parent lock wait as ended mid-row.
   - The spec calls this the "one exception" to `pause_after` standing until a routed outcome. `waitForHold` now also ends on it, halts the run and spends the pause.
   - Fix: name the wait for a held landing in both sentences.
   - Evidence: `internal/landingshed/finalize_hold.go` (`waitForHold`, `holdPausedReason`).

3. **LOW, consistency**: `internal/loomcli/cli.go:479`, `lym loom pause` help.
   - Summary: the help omits that `--after Finalize` ends a held-landing wait.
   - It says "--after naming a row that waits for the parent lock also ends that wait" and that resume "waits for the lock again". An operator with a held run is not told the same command stops it.
   - Fix: add the held landing to that paragraph.
   - Evidence: `cli.go:479-482`; `finalize_hold.go` (`holdPausedReason`).

4. **LOW, consistency**: `internal/boardcli/text.go:115`.
   - Summary: the text output of `lym board list` shows an action's script but not its holds.
   - The JSON brief carries `holds`, and the README, hub view and board page mark held tasks. The decision record does not ask for this output, so this is a parity gap only.
   - Fix: print `holds <slugs>` after the script.
   - Evidence: `text.go:115-117`.

5. **NIT, consistency**: `internal/boardengine/replay.go:749,863`.
   - Summary: a refused hold is reported as a dependency.
   - `refusedDependency` now also returns a held slug, but both messages still read "depends on %q, whose own change was refused". For a hold, that sends the reader to `depends_on`.
   - Fix: word it to cover both, such as "names %q, whose own change was refused".
   - Evidence: `replay.go:747-749,862-863`.

6. **NIT, consistency**: `internal/boardengine/runlock.go:23`.
   - Summary: the comment on `RunStatusShowing` gives the implementer row as the only user of the detail.
   - Finalize now shows the holding actions' handles there too.
   - Evidence: `runlock.go:22-24`; `finalize_hold.go` (`showStatus`).

No BLOCKING finding. I ran no tests or builds, changed nothing and made no throwaway repository.

**Tool calls (6)**

1. Grep of docs, contracts, pattern files, templates and `doc.go` files for run-place, `max_runs` and declared-wait text. The context lacked the texts outside the diff.
2. Grep for texts and Go code naming action fields, the parent lock wait, `pause --after` and `WaitedOnBy`. The context lacked the full set of readers.
3. Read of the dobbyengine knock-off seams, plus greps for board key constants and `· Finalize` statuses. The context lacked other users of the keys and the status.
4. Grep of contracts and overview for `depends_on` and landing-queue text, plus the `battencli/wire.go` activity comment. The context lacked rule texts that might need `holds`.
5. Diff stat, then loom-status-spec, the pause help, `reviewstatus.go` and board-entry-types-spec. Call 2 showed the spec and help describe the changed wait, and the context lacked their text. The last two re-read context I already had.
6. Grep for `requireHaltNoLanding`, then `finalize_hold.go`, landingwait, reportengine, `text.go`, `runlock.go`, `replay.go`, `looparm.go` and package docs. The context lacked the helper's other uses and the exact lines to cite. `finalize_hold.go` was a re-read.
