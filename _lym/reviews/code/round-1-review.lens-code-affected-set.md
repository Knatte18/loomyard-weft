```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what each change in the diff forces outside the lines it touches.

**Per change: the affected set I found, and whether it is covered**

- **Moved decision symbols** (`decisionEntry`, `patternFormBroken`, `unknownEntryKey`, `decisionWay*`, `dropsCreateRefusal`, `missingRecordRefusal`, `recordWritePending`, `sha256Hex`) now live in loomcore. Callers updated: `aheadwiring.go`, `events.go`, `decision.go`, `decision_test.go`, `decisionreplace_test.go`. No stale reference is left in code or docs. Covered.
- **Moved trailer and history symbols** (`recordReplacedValue`, `parseRecordReplaced`, `recordHistoryFrom`, `newestReplaceOf`, `cutAtReplace`): callers updated in `driftwiring.go`, `projectrecord.go` and `historyfamily_beamhub_test.go`. `recordhistory_test.go` moved to loomcore. Covered.
- **`resolveSeedDriver` removed and `bootstrapCommitPaths` delegated:** the scan message in `bootstrap_test.go:895` and the comment in `start.go` were updated, as was the `sharedbootstrap_test.go` header. The `TestResolveSeedDriver` and `TestResolveSeedRecipe` names left in `docs/benchmarks/test-redundancy.md:2413` and `docs/research/speed/.../report.md:97` are measurement reports, which are exempt. `shedcli`'s `resolveSeedDriver` is a different function. Covered.
- **`skipsCheck`, `stopVerdict`, `pushCheckPauseReason`, `noLiveDriverMessage`** were replaced by loomcore calls. Callers updated: `prepush.go`, `resume.go`, `tented.go`. `TestSkipsCheck` moved to loomcore. The prose in `loomcli/doc.go` (lines 95–156 and 337–363) still matches the behaviour. Covered.
- **Goto after-move refusals and the park pause** moved to loomcore; callers are `gotoresume.go` and `parkwait.go`. The comment on `parkwait.go` `pauseBeforeRetry` now names another symbol (finding 4).
- **`export_test.go`:** each of its five exports has a user in `driftwiring_test.go`. Covered.
- **`builderCallCap` 324 → 228:** I could not confirm this. A rough grep counts 232 call sites, but it does not match the scan's rules, so the cap test run in the gate decides.
- **PATTERN-loom-core** in `PATTERN.md` and its background file:
  - The declared text was not landed (finding 1).
  - The background file states all four D11 points. Covered.
- **The four other PATTERN.md entries shortened:**
  - The detail dropped from tent-git-writes, shuttle-provider-seam and strand-broker still stands in each background (strand-broker:6, shuttle:32/78/105, tent-git-writes:4-5). Covered.
  - Hub-events: finding 2.
- **The `BOARD_SKIP_PUSH` step removed from `TestPusherDeps_BoardPushCommitsTheBoardWrite`:** removing it took away the only reason the test was serial (finding 3).
- **`recordsFinishedRunEntrySteps` wirings loop now cut to `tests[:w.rows]`:** its new doc line is misworded (finding 5).
- **Commit messages and departures:** no commit in the range carries a `Pattern-Departure:` trailer, though one PATTERN text departs from its declared text (finding 1).

**Findings**

1. **BLOCKING, decision** — `PATTERN.md:45` and `pattern/PATTERN-loom-core.md:3`. The PATTERN-loom-core line is not the declared text.
   - Declared: "Deciding a loom verb: a rule `loomcli` decides lives in `loomcore` as a function over facts the verb read, tested as tier0 rows; `loomcli` keeps reads and effects, tested by broad flow tests through exported verbs on shared hub templates, never by a test of a core row's rule."
   - Landed: a shorter wording that drops "on shared hub templates" and "a core row's rule".
   - No `Pattern-Departure:` trailer states the departure, and the summary does not name it.
   - The two rules conflict. The size guard in `internal/pattern/check.go` (lines 16–19) puts the headroom line at 15,564 bytes. The overview is 15,522 bytes at base and 15,558 at HEAD, so the declared text, about 65 bytes longer, crosses that line unless more is cut from other entries.
   - Fix: land the declared text and make room under the headroom line, or defer to the parent to rule on a changed declared text.
2. **LOW, consistency** — `PATTERN.md` hub-events line and `pattern/PATTERN-hub-events.md:3`. Dropping "and dobby" leaves the rule naming only "each verb's choke point". The background body still says "any other verb or program" and "such as a dobby" (PATTERN-hub-events.md, "Written at the choke point" section). The overview line now reads narrower than the background it summarises, and changes the rule's meaning.
3. **LOW, consistency** — `internal/loomcli/pusher_integration_test.go:20`. `TestPusherDeps_BoardPushCommitsTheBoardWrite` stays non-parallel but the diff removed both its `t.Setenv("BOARD_SKIP_PUSH")` and the comment saying why it was serial. `AllowHTTPTransport` only sets git config on the hub copy (`gitkit.go:78-81`), so nothing process-global remains. Under golang-testing it should call `t.Parallel()`, or say why it does not.
4. **NIT, consistency** — `internal/loomcli/parkwait.go`, `pauseBeforeRetry` doc. The new comment "as loomcore.ParkPause schedules it" states the method in terms of another named symbol, which breaks scribe's self-contained comment rule.
5. **NIT, consistency** — `internal/loomcli/recordsfamily_serial_test.go`, `recordsFinishedRunEntrySteps` doc. "Wire runs every recipe row, and wireLightweight runs only the first" means the table's test rows, not recipe rows, so the comment misnames what is cut.

**Tool calls**

1. Grepped the repo for references to the removed or renamed symbols and test names; my context had only the diff, not the rest of the repository.
2. Read `internal/loomcore/doc.go` and grepped `internal/loomcli/doc.go` for prose on the moved rules; neither file was in my context.
3. Read the overview size limits in `internal/pattern/check.go` and the base and HEAD sizes of `PATTERN.md`, to judge whether the declared text fits under the headroom line.
4. Read the body of the hub-events background, `gitkit.AllowHTTPTransport`, and a rough builder call-site count; I needed the background's rule text and the reason the pusher test is serial.
5. Grepped test users of each `export_test.go` export, to check the D10 claim.

I created no throwaway repositories.
