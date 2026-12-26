```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points (lens code-scope).

**Changes → decisions**

Goal points, all from the board entry (the record has no `Added after Discussion` entry):
- G1: shorten and rewrite the background files to scribe.
- G2: what a background file keeps, and what goes.
- G3: text that stands nowhere else moves to a `doc.go`.
- G4: no rule, exception or bound lost or changed.
- G5: check the text against the code. The text follows the code only where the code is plainly right; otherwise the text stays and the case is named.
- G6: scribe prose and code rules.
- G7: entry and file names stay, and heading links are checked.
- G8: review the `PATTERN.md` entries.
- G9: size cap, its message and its value.
- G10: every file passes the cap, with no exception list.
- G11: figures and text/code differences in the change description.
- G12: how the work is divided among subagents.

| Change | Traces to |
|---|---|
| Rewrites of the files under `pattern/` | G1, G2, G6 |
| Enforcement and "review alone" lines added where they were missing | G2 |
| Corrections toward the code (bolt-squash realign, owner-machine passes, cli-cobra invocable rule, reed-panes box reading, sole-parsers list, child-processes test, and others) | G5 |
| `PATTERN-daemon-wakeups`: list of waits that "keep a fixed interval while they spawn" | G5 in part; finding 1 |
| `PATTERN-daemon-wakeups`: list of files outside `unboundedWaitFiles` | G2 (bound); finding 2 |
| `PATTERN.md`, five entry lines | G8, with G5 for bolt-squash and pair-remote. The config-layers addition states a rule its background already held. |
| `maxBackgroundBytes`, `KindOversizeBackground`, `orphans` → `checkBackgrounds` | G9 |
| `TestCheck` row "oversize background file" | forced by G9 |
| `internal/pattern/doc.go`: cap sentence and paragraph on what a background file holds | forced by G9; states G2 |
| `internal/lymcwd/enforcement_test.go`: comment line removed | forced by G2, since `PATTERN-fabric-boundary` no longer lists `internal/hubforge` |

**Decisions → changes**

- G1, G2, G6, G8: built, as in the table.
- G3: no `doc.go` move in the diff. I sampled removed passages and found them in the code's docs:
  - the hermetic tmux server config, in `tmuxkit`'s package doc
  - the object store and retry behaviour, in `internal/gitrepo/gogit.go`
  - registered hub templates, in `internal/hubforge/template.go`
  - the subtest count definition, in `internal/testreach/testcounts.go`
  - the cost baselines, in `gatecli`'s package doc
  - the machine-wide state directories (those I saw), on the constants in `internal/lymdirs/dirs.go`

  The sample gives no finding. It is no proof for the text I did not sample.
- G4: built except finding 1. I did not compare every rule, since that is outside this lens.
- G5: built except finding 1.
- G7: built. The one cross-file heading link, `PATTERN-test-speed.md#test-economy`, still has its heading.
- G9: built. The cap is 10,240 bytes and the longest file is 9,868, under the 12 KB limit. The message names the file, its size and the way forward.
- G10: built, with no exception list.
- G11: built in `_lym/landing/summary.md`.
- G12: process only; the diff cannot show it.

**Findings**

1. **MEDIUM, class `scope`**, `pattern/PATTERN-daemon-wakeups.md`, the "Backoff" bullet under "Unbounded waits".
   - **Summary:** the rewrite adds an exception to the backoff rule for shuttle's `Wait` and `lym orch watch`, which the old text did not exempt.
   - **Evidence, old text:** any wake that spawns a process or captures a pane had to double its wait. Shuttle's `Wait` (old line 61) and `lym orch watch` (old line 17) were listed as waits under that rule, with no fixed-interval note. The load-turn hold, the discovery loop and the Windows feed already had their fixed intervals stated, so those three are no change.
   - **Evidence, code:** `internal/orchengine/watchloop.go:19` says "most ticks spawn tmux", and line 165 says `Run` calls `Tick` "every poll interval". I found no comment in the lines I read that says why it should not back off. The code breaks the rule as written, so it is not "plainly right".
   - **Why it matters:** the entry says "Shortening is no occasion to change a rule", and otherwise to "leave the text and name the case in the change description". The summary lists this case under "The text now follows the code".
   - **Fix:** drop shuttle's `Wait` and `lym orch watch` from the exception list, and report the difference to the run's parent as an unresolved text/code case.

2. **LOW, class `scope`**, `pattern/PATTERN-daemon-wakeups.md`, last bullet under "Bound, left to review".
   - **Summary:** the bullet adds an inventory of ten or so current files that `unboundedWaitFiles` leaves out. The entry says "lists of current files" go.
   - **Evidence:** the bound itself, that the list does not hold every unbounded wait, is properly kept. The file names go stale without warning as soon as one is added to `unboundedWaitFiles` (`cmd/lym/daemonwakeups_test.go:24`).
   - **Fix:** keep the bound sentence and drop the file names.

No unrequested code change found.

**Tool calls (3)**

1. Doc comments of `tmuxkit`, `gogit.go`, `hubforge` and `testreach`, plus a keyword search of the saved `gatecli` doc: to test G3, since the manifest did not hold these.
2. Doc comments in `lymdirs`, `netdirs`, `shuttleengine` and `housekeeping.go`, and `placement-rules.md`: the same check. The output was cut to a preview, and I rely only on the `lymdirs` part I saw.
3. `internal/orchengine/watchloop.go`, the poll interval lines of `internal/shuttleengine`, the comments in `lymnet/peerservice/discovery.go` and the old daemon-wakeups lines: to judge the new exception, since the manifest held only the file list.

I created no throwaway repository.
