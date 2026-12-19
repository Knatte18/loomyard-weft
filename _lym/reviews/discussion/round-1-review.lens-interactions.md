```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked every pair of decisions that act on the same state, file, invariant or criterion.

**Pairs checked**
- D2 × D3 (moved rule versus the completion-signal counts): held for a rule moved to a new file that returns a non-marker value. Broken for the D2 family "the attach disposition of a candidate run": `dispositionCandidate` is already pure, sits in a scanned file and returns a counted marker, so D3 forces it to stay. D2's list contradicts D3 and D2's own tail clause.
- D2 × D2's ratchet step × the `PATTERN-file-length` constraint: held.
- D3 × D6 (enforcement test kept unedited): held.
- D4 × D5 (one rig with capabilities set by options, versus flows that need engines without some capabilities): broken (F1).
- D4 × D6 (tests kept under their names, versus the D4 acceptance bullet that bans fake types in test files): `tenter_test.go` declares `tentAccountsEngine` next to the kept tests. A move into the rig holds by name, but the fold "by options" hits F1.
- D5 corpus deletion and D6 narrow-test deletion × D6 "every recording … each still read by a `tier0` test": broken (F2).
- D5 `tier1` tables × D7 measurement × the D5 process-count criterion × the Constraints snapshot: broken (F3).
- D5 `claudeengine` `tier1` table "under `sh`" × the env-file test it replaces: unverified. That test runs `bash -c`, not `sh`. This is a claim for the bound-breaker lens.
- D5 `codexengine` table × D6's kept guard-coverage check: held.
- D5 sandbox exec case × D2 exit-status row: held.
- D6 deletions × D8 renames: held. D8 changes no PATTERN entry line, and D6 keeps the names the pattern backgrounds cite.
- D6 `//testtiming:keep` rule × D6's kept enforcement tests: held.
- D7 before-call ordering × the Notes rig-card-first ordering: held.
- D1 shrink criterion × D6 keep list × the D1 `bashlookup` exemption: held.
- D2 "package's own fact struct" rows × D6 lower-package answer deletion: held.
- D5 flows "exported `Runner`/`Run` only" × D2's unexported functions: held, since the D2 table tests and the flows are separate tests.
- D4 rewrite of `fixture_test.go` × the `tent-policy-agent-cache` edits of `fixture_test.go` and `tenter_test.go`: a conflict, already raised under Open risks. Held as recorded.

**Findings**

F1 — MEDIUM, design, `_lym/discussion/decision-record.md` D4
- Summary: D4 folds the specialised engines into one `fakeEngine` "set by options for … capabilities". Production finds capabilities by Go type assertion (`engine.(SessionResumer)`, `engine.(AccountSwitcher)` and others), and no option can remove a method from a type. So the paths a capability's absence takes, which D5's flows and D6's kept tests drive, need distinct types. The D4 acceptance bullet together with "one rig … standing `fakeEngine`" rules those types out, or leaves it unsaid whether wrapper types inside the rig are allowed.
- Evidence:
  - `internal/shuttleengine/crashresume.go:31`, `:111`
  - `internal/shuttleengine/accountrelaunch.go:58`
  - `internal/shuttleengine/fakes_test.go:540-546`: "the plain fake keeps satisfying Engine alone"
  - `internal/shuttleengine/tenter_test.go:1055` `tentAccountsEngine`
- Fix: D4 states that capability wrappers live in the rig as types, one per capability, and the acceptance bullet bans them only outside the rig files.

F2 — MEDIUM, consistency, D5 `claudeengine` corpus bullet and D6 Deleted/Kept
- Summary: the `claudeengine` pane and transcript testdata files each have one reading test file. D5 replaces a covered narrow test with "a row over the parser with the inline line it has" and D6 deletes narrow tests, so a reader can go while D6's keep rule demands that "every recording … each still read by a `tier0` test". D6 also deletes unread hand-written fixtures. The record never says which of these files are recordings, so the plan cannot tell whether to keep a file's reader or delete the file.
- Evidence (readers listed by grep):
  - `claudeengine/testdata/pane-*.txt` are read only by `session_test.go` and `startup_test.go`.
  - `fork-*.jsonl` are read only by the `audit_*_test.go` files.
  - `usage-*.jsonl` are read only by `usage_test.go`.
  - `internal/shuttleengine/testdata/pane-scroll-*.txt` are read only by `run_test.go`.
- Fix: D6 says that a deleted test's recording read moves into the row or flow that takes its rule, and the record states which testdata files count as recordings.

F3 — MEDIUM, design, D7 and the D5 acceptance bullet on the `tier1` process count, with the Constraints table
- Summary: D7 reads the before and after `tier1` processes from `lym gate report --slug test-cut-shuttle`'s `package_costs`. For these packages that field holds only `tier: 2` baseline rows, with no `tier1` row and no per-run newest cost. A baseline also moves only at landing, so the D5 criterion "after not above before" compares figures D7's source does not give per run. The Constraints table's "`tier1` processes" 82 and 26 match the `tier2` baselines.
- Evidence: the handler's earlier `lym gate report --slug test-cut-shuttle | jq` output shows `"tier":2`, `base` 82 and 26, and only the keys `baseline`, `package` and `tier`. `PATTERN-test-speed`'s cost-baseline section says a baseline follows its package down at landing.
- Fix: D7 names the verb that reports one call's per-package `tier1` counts and pins its output, or states the measure as the baseline and drops the per-run comparison.

F4 — LOW, consistency, D2 root family list
- Summary: "the attach disposition of a candidate run" is listed as entangled in a run loop. It is already the pure `dispositionCandidate`, tested directly. Its marker returns are in the audited set, so D3 forbids the move, and the entry only misdirects the plan.
- Evidence:
  - `internal/shuttleengine/attach.go:509`
  - `internal/shuttleengine/attach_asking_test.go:48`
  - `internal/shuttleengine/completionsignal_enforcement_test.go:166`
- Fix: drop it from D2's list. It falls under D2's "already sits in a pure function" clause.

I created no throwaway repository.

Tool calls:
1. grep of the type and test declarations in `tenter_test.go`, `tenterreach_test.go` and `brokered_test.go`: the manifest lacked the fake types in the files that hold D6's kept named tests.
2. grep of the readers of each non-corpus testdata file in the root package and `claudeengine`: the manifest lacked which tests read each recording, which D6's keep rule needs.
