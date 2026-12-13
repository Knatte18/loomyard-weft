```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (lens code-scope).

**Per change → decision**

| Change | Traces to |
|---|---|
| Committer name and email in `gitrepo`/`fabriccore` `ChainCommit`, chain read and its test | D2, D3 (card 1) |
| `PlanBoltSquash`, `SquashedChain`, group and plan types, tests | D2 (card 2) |
| Keeping the folded prefix as it is, instead of rebuilding it | D2's stable commit ids (plan Shared Decisions) |
| `CheckSquashedChain` with its kept-prefix and baseline-skew refusals | D3 (card 2, which names `ErrBoltSquashBaselineSkew`) |
| `BoltSquashRule`/`Verdict`, facts, action kinds and fields, `Snapshot` field, `OutcomeLeaseRejected` | D5, D3 (card 2) |
| `ImportChain` | D3 (card 3) |
| `ExpireUnreachableReflog` | D7 (card 3); see the note below on `--rewrite` |
| `gitrepoboundary_test.go` pins | forced by the two new methods |
| `expireRealignedReflogs`, its call in `realignBolt`, the `broadreconcile_test.go` assertions | D7 (card 4) |
| `boltsquash.go` verb, runners, `outcomeClassOf` case, `Bolt.squash` hooks and `export_test.go`, flow test | D1, D3, D5 (card 5) |
| Destructive-guard allowlist and mutating-result rows, `builderCallCap` 64 → 66, `KindRemoteBranchUpdated` doc | forced by the verb and its test (card 5) |
| `bolt_squash` config field, category, template line, config test | D4 (card 8) |
| `hubBoltSquash`, the `dobbydeps.go` assignment, replay-loss recording | D4, D8 (card 8) |
| `KindBoltSquash` and the `Important` doc sentence | D8 (card 6) |
| Dobby job, `State.BoltSquash`, `Deps` field, re-exec wait, tests | D4, D8, Added after Discussion (card 7) |
| `docs/overview.md`, the `doc.go` edits, the `dobbyprime.go` header | forced, stale-doc lines in Delivers |
| `PATTERN.md`, `PATTERN-bolt-squash.md`, fabric-boundary and fabric-core backgrounds | the record's `## PATTERN changes` (card 9) |
| Format commit `f1938b7e3` | forced |

**Per decision → changes**

| Decision | Built by |
|---|---|
| D1 | the verb in `boltsquash.go`, which takes the layout's namespace |
| D2 | the identity read and the fold rule |
| D3 | `ImportChain`, `CheckSquashedChain` and the rule's import step |
| D4 | the config key, the dobby job and the wiring |
| D5 | the rule, the verb and the runners |
| D7 | `ExpireUnreachableReflog`, `expireRealignedReflogs` and the call in `realignBolt` |
| D8 | the event kind, `finishBoltSquash` and the wiring |
| D9 | No diff hunk is expected. The note was filed: the event record shows `weft-archive-tag-expiry` created as a note (E3) by the run's weaver on 2026-12-11. `ly:triage` turned it into task T4 on 2026-12-13, which is not the run's doing. |
| Added after Discussion (2026-12-11) | the default-off switch and `boltSquashDue` (the first tick of a new UTC day, then hourly retries) |

**Findings:** none. Every change traces to a decision or is forced by one that does, and every decision is built.

`ExpireUnreachableReflog` adds `--rewrite` (`internal/gitrepo/historywrites.go`), which D7 and card 3 omit from the command they quote. I do not count it as unrequested scope. From git's reflog walk (not run here), without it a kept entry's old value would still name a dropped commit, and D7's "no old commit reachable from any ref or reflog" criterion would fail.

Outside this lens, for the handler: `builderCallCap` is widened (`internal/fabricengine/builderbudget_test.go`), and no commit in the range carries a `Loosened-Check:` trailer. The rubric's "Loosened checks" bullet applies to that.

I created no throwaway repository.

**Tool calls:**
1. `lym board get` for `weft-archive-tag-expiry`: D9's note is outside the diff and was not in my context.
2. `grep` over `doc.go` and docs files for dobby daily work and housekeeping lines: to find a stale line the diff missed, which the manifest did not cover.
3. `grep` of the Bolt event record for the note's history: the note now reads as a task, and my context did not say who changed it.
