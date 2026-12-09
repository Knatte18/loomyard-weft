```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced the callers, tests, docs and rule documents that read or describe it.

## Per-change affected set

1. **`runpusher.StartMilestone` / `MarkMilestone` replace `Start` at the transition commit seams**
   - Callers: `battencli/commitstatus.go:175` and `loomcli/wiring.go:233` are switched, and their doc comments are updated. Covered.
   - Every other `Start`/`StartIfAhead` site is left on plain `Start` on purpose, as the summary says: `beamcli/dobbydeps.go`, `battencli/land.go:169`, `catchup.go`, `wire.go`, `loomcli/landingdeps.go:1149`, `runpusher/parent*.go`.
   - Docs: `runpusher/doc.go`, `PATTERN-pair-remote.md` and the `PATTERN.md` entry are updated, but they claim the board and landing pushes "mark one too". That claim is wrong; see F1.
2. **Removal of `awaitInterval`/`nextRound`/`roundAt` (wall-clock rounds)**
   - Stale wording searched across `internal/`, `pattern/` and `PATTERN.md`. No `nextRound`, `roundAt` or `awaitInterval` reference is left.
   - Mentions of the "push round" that remain (`gitrepo`, `fabriclayout/refnames.go:170`, `runpusher/doc.go:52`) describe gitrepo's per-repository round, which still holds. Covered.
   - Exception: the `--round-window` paragraph of the `loomcli/pusher.go` help text is left without its referent; see F4.
3. **New `fabric.push_max_age_min` key and `PushTiming.MaxAge`**
   - The key is in `config.go`, `ConfigSpec` (machine), `template.yaml`, `configreg_test.go` wantMachineKeys and the `loomcli/pusher_test.go` timing assertion. Covered.
   - The template comment's floor wording matches `floored` (`config.go:75-82`) and its sibling `push_notice_after_min`. Covered.
   - The interval and ceiling comments around it are now partly stale; see F3.
4. **`Deps.NetworkFailure` and the recordAttempt network branch**
   - Set in `NewDeps`, faked in `run_test.go`. The pusher help text, `runpusher/doc.go` and `PATTERN-pair-remote.md` are updated. Covered.
5. **`waitForPushNow` renamed to `waitForWake`, now watching `milestone.json`**
   - The only reference is in `NewDeps`. `newdeps_integration_test.go` is updated, and the `PATTERN-daemon-wakeups.md` pusher bullet is updated.
   - That bullet's age basis is slightly off; see F5.
6. **pushledger `milestone.json`, `MarkMilestone`, `LastMilestone`, `MilestonePath`, and `clearRecord` renamed to `timeRecord`**
   - `readEntries` skips the milestone file. `doc.go`, the file header and the tests are updated.
   - The leaf import set is unchanged, since only `state` and `lock` are used. Covered.
7. **gitexec host gate (`hostgate.go`, `runCoreWithin` split, `subcommandAt`)**
   - Callers of `subcommand` are unchanged in behaviour. The gitexec `doc.go` "Host wait" section and the `runCoreWithin` doc are updated.
   - The new raw `exec.Command("git","config")` sits inside gitexec's own core, so the `//gitexec:raw` rule (which pins `RunGit`/`r.run` calls) does not apply. Covered.
   - Rule documents: the wait is not listed in `PATTERN-daemon-wakeups`, and its cap does not follow that entry's rule for waits an agent blocks on; see F2.
8. **New `internal/hostwait` and `lymdirs.HostWaitDirName`**
   - `PATTERN-lym-files.md` (machine-wide state) and `PATTERN-pair-remote.md` are updated. Records go through `internal/state` with the lock beside each record, as that entry requires. Covered.
9. **Declared PATTERN changes**
   - None are declared in this round's directive, so there is nothing to check.
10. **Commit messages**
    - The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and the answer key asks for no bug fix. Nothing to flag.

## Findings

**F1. MEDIUM · consistency · `internal/runpusher/run.go:509-511` (`awaitDue`) against `runpusher/doc.go`, `pattern/PATTERN-pair-remote.md` and `PATTERN.md`**
- The docs and the change description say the board's and the landing target's pushes "go out at once and mark one too". A push-now attempt does not do that: `awaitDue` returns on `entry.PushNow` before `nextDue`, so it never marks a milestone.
- A landing sets PushNow on the landing entry: `battencli/land.go` `PushLanded` (lines ~160-166) and `loomcli/landingdeps.go` `landLocally`/`markPushNow` (`loomcli/pusher.go:180`).
- The board owner write pushes synchronously, outside every pusher, so it marks no milestone either.
- Either the code or the wording that says these pushes mark a milestone is wrong.

**F2. BLOCKING · design · `internal/hostwait/hostwait.go` (`Gate.Wait`) and `internal/gitexec/hostgate.go` (`awaitHost`)**
- The new host wait blocks every synchronous git network call for up to `LongestWait` (30 minutes, a constant). It also loops while other processes lengthen the wait. That includes calls inside verbs an agent blocks on.
- `PATTERN-daemon-wakeups` says: "a wait an agent blocks on takes its cap from the keep-warm resolver … never a constant" (`pattern/PATTERN-daemon-wakeups.md:3`, `:207`).
- The background lists neither this wait nor a cap for it.
- This conflicts with the goal's "every git network call waits". The constraint wins, so I'm raising it rather than silently picking one.
- Fix: cap the wait from the keep-warm resolver for agent-facing callers, or file the conflict for the parent.

**F3. LOW · consistency · `internal/fabricengine/template.yaml:5-6`**
- The `push_interval_s` comment ("seconds between two pushes of one branch lym owns while pushing works") still reads as the push cadence. Records targets now push at milestones or the max age, and the interval is only the minimum spacing.
- The `push_ceiling_s` comment ("the most seconds a retry of a failed push or network call waits") is now contradicted by the machine-wide host wait. That wait holds a network call for up to 30 minutes, past the ceiling.

**F4. LOW · consistency · `internal/loomcli/pusher.go:53-57` (help text)**
- The diff removed the sentence about "the hub's push rounds". The next sentence, "With --round-window … they wait a few seconds there for the round's other pushes", now has no antecedent for "they" or "there".

**F5. LOW · consistency · `pattern/PATTERN-daemon-wakeups.md:127`**
- It says "at most `fabric.push_max_age_min` from when its work became owed".
- `nextDue` (`run.go:555`) counts the max age from the later of FirstOwed and LastAttempt.
- The `runpusher` doc and the change description already state the right basis.

No throwaway repositories created.

Tool calls:
1. Grep for stale wording of the removed push-round timing and for every `push_interval_s` reference: the docs and rule files outside the diff were not in my context.
2. Grep for docs and tests that list fabric keys, for `floored`, and for host-wait mentions: needed to check the config affected set beyond the diff.
3. Grep of the leaf-package rule and any import-set test naming gitexec: needed to check whether gitexec's new hostwait import breaks a closed import set.
4. Read of `testkit/enforcement_test.go`, the head of `PATTERN-leaf-packages.md` and the `floored` grep: confirming the import-rule scope and the floor helper.
5. Read of `fabricengine/config.go` (the `floored` body) and the `PATTERN-gitrepo-client-boundary` raw-site rule: checking the template floor wording and whether the raw `git config` spawn needs a pin.
6. Read of the head of `PATTERN-daemon-wakeups.md` and its keep-warm rule lines: checking the new wait against that entry.
