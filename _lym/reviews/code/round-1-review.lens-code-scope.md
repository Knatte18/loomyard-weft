```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a Goal point of the decision record, and each Goal point to the changes that build it.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries, so the decisions are the Goal points:
- **G1** — when a finalize call ran on a farm peer, the landing also runs on the local machine the tests that call skipped for the peer's missing capabilities.
- **G2** — the landing waits on both results.
- **G3** — the tests are chosen by the skip reason each test gives, never by a hand-kept list.
- **G4** — a call that already ran on the local machine runs nothing more.
- **G5** — Measure: state the added cost per landing in processes and tests run, read from `lym gate report`, never in wall seconds.

**Per change**
- **C1** — `internal/gatecli/counters.go`: three alternatives added to `missingCapabilitySkip`, plus its comment. Traces to G1 and G3.
- **C2** — `internal/gatecli/counters_test.go`: rows TestK, TestL and TestM, the negative row TestN, and the updated counts. Forced by C1.
- **C3** — `internal/gatecli/farmdoc.go`: package doc lists the new reasons. Forced by C1, since the doc describes the skip-reason selection.
- **C4** — the study preamble outcome in `docs/research/finalize-webster-gate-time.md` and its index entry in `docs/research/README.md`. Forced by `PATTERN-research-preamble` (a change acting on a study updates its preamble and index entry), so it traces to G1.

**Per decision**
- **G1** — built by C1 on top of the existing rerun (`skippedTestsRun` and `runSkippedHere`, `internal/gatecli/farmroute.go:468-490`, from `201c69ff8`). Only partly built; see finding 1.
- **G2** — no change needed. The existing code already does it: `runSkippedHere` runs after the farm pass, before `e.report`, and folds the local result into the tier's result (`farmroute.go:488-490`, `farmroute.go:790-818`).
- **G3** — built by C1. Selection goes by the printed reason (`counters.go:492`), not a test list.
- **G4** — no change needed. The rerun is only reached on the farm-attempt path (`farmroute.go:468-470`).
- **G5** — no diff change. It is stated only in `_lym/landing/summary.md` `## Cost`, and only partly; see finding 2.

**Findings**

1. **MEDIUM, scope** — `internal/gatecli/counters.go:102-103`: G1 is built only for the skip reasons seen on one peer (Septim). Other host-capability skip reasons stay unmatched, so on a farm peer that lacks them the tests skip, the pass stands, and nothing runs them before the landing.
   - The Goal names "a farm peer" and "the peer's missing capabilities" in general, not Septim's current gaps.
   - Unmatched reasons I read, each a property of the host rather than of every machine:
     - `this host refuses an unprivileged network namespace` (`internal/creelengine/peer_netns_linux_test.go:28`, `lymnet/farmlisten/tentpeer_linux_test.go:102`)
     - `this host refuses an unprivileged PID namespace` (`internal/shuttleengine/claudeengine/resume_linux_test.go:32`)
     - `this user manager does not hand the cpu controller to its scopes` (`internal/proc/memorycap_linux_test.go:178`, `internal/gatecli/tierrun_memorycap_linux_test.go:98`)
     - `this host lists no memory.events` and `this host lists no cgroup v2 path for a process` (`internal/proc/processscope_state_linux_test.go:77`, `:126`)
     - `cargo-nextest is not installed` and `vitest is not in npm's local cache` (`internal/gatecli/junit_integration_test.go:176`, `:127`)
   - Fix: extend the matching to the host-capability reasons the repository's tests print. Either have such skips share one marker phrase the regex keys on, or add each phrase with a row in `TestCounters`. The summary's argument for leaving reasons out covers only reasons that hold on every machine, which none of these does.

2. **MEDIUM, scope** — `_lym/landing/summary.md` `## Cost`: G5 asks for the added cost per landing in processes and tests run, read from `lym gate report`.
   - The summary takes its figures from one pre-change call's logs (19 tests, "two more test binaries" with no process count).
   - It states that `lym gate report` folds the rerun into the farm record, so the rerun "cannot be read apart from it there".
   - "After this change, a farm call like it moves up to 19 more tests from skipped to passed" is a projection, not a post-change reading.
   - Fix: run a finalize-scope call on the farm peer from the branch, then state from `lym gate report` (or its run record) the moved test count and the processes the rerun started. If the report cannot separate the rerun, say so and give the record's own fields as the source.

3. **LOW, scope** — `internal/gatecli/counters.go:102-103` (shared counter): C1 also changes calls the Goal leaves alone.
   - The counter serves every run, so a local call on a host lacking a systemd user manager, uv-managed CPython or resolution of `localhost.` now gets `toolSkipped` set and loses its green carry (`internal/gatecli/run.go:881`, `internal/gatecore/green.go:117`).
   - G4 says a local call "runs nothing more"; it does not license changing what a local pass carries.
   - The summary's Design decisions name the change but give no Goal point for it.
   - Fix: confirm with the parent that the green-carry change is accepted as forced by C1, or scope the new phrases to farm-attempt results only.

No `Pattern-Departure:` trailer is on the commit. No change is unrequested scope beyond finding 3.

Tool calls: none; the inherited context held everything the procedure needed. No throwaway repositories were created.
