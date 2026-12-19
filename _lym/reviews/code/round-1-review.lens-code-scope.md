```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions.** These are the goal points of the board entry's `## Goal`. The record has no `Added after Discussion` entries.
- G1 Question: which git commands make up the git processes of the six packages, and which of them one process can serve.
- G2 Method a: run each package's tier 1 tests once through `lym gate test` with git's own trace, then tally the calls by subcommand and by calling lym function.
- G3 Method b: split production calls from test-setup calls.
- G4 Method c: for each of the top calls, name a cheaper form.
- G5 Output: a report under `docs/research/` with the tally, the proposals ranked by calls saved, and a production-behaviour note on each.

**Changes, and the decision each traces to.**
- C1 `docs/research/git-call-census.md` (new report): traces to G1, G2, G3, G4 and G5.
- C2 `docs/research/README.md` index entry: forced by C1, since PATTERN-research-preamble makes every report carry an index entry.
- C3 `internal/clihelp/exec.go` (`inProcessArgs`, and nil args in `Execute` and `ExecuteIn`): traces to no goal point. It is not an edit C1 forces, and no `Pattern-Departure:` trailer explains it.

**Each decision, and the changes that build it.**
- G1: C1.
- G2: C1, using the census flags instead of `GIT_TRACE`; the report states that departure.
- G3: C1.
- G4: C1, partly. Several top calls get no cheaper form (finding 2).
- G5: C1.

**Findings**

1. MEDIUM · scope · `internal/clihelp/exec.go:205-42`
   - Summary: the research task changes production code in `clihelp.Execute` and `clihelp.ExecuteIn`, which the board entry does not license.
   - Evidence: the board entry lists `touches: ["docs/research"]` and its Goal asks only for a report. Commit `528fa1c38` carries no `Pattern-Departure:` trailer (`git log` of the range). Diff piece 002, lines 15-42, shows the change.
   - The fix is needed only because the writer used the cost kit's census flags, which are test-binary flags, instead of the `GIT_TRACE` environment variable the Method names. A trace set through the environment passes no flag to the test binary and needs no code change.
   - Fix: either revert `528fa1c38` and gather the census another way, or defer to the parent for a ruling that keeps the fix in scope.

2. MEDIUM · scope · `docs/research/git-call-census.md:125-144, 161-181`
   - Summary: G4 asks for a cheaper form for each of the top calls. Several rows of the report's own "busiest calls" table get no proposal and no stated reason:
     - `for-each-ref --format=… &lt;ref&gt;`, 596
     - `merge-base --is-ancestor`, 549
     - `update-ref -m "update by push"`, 499
     - `status --porcelain -z`, 489
     - `push &lt;path&gt; &lt;ref&gt;`, 630, which only line 121's general "fewer pushes" remark covers
   - Evidence: the decision record's Goal Method, third bullet. Report lines 136-141 list these shapes; the proposals table at lines 167-181 and the unranked list at lines 249-254 do not cover them.
   - Fix: name a cheaper form for each of these calls, or state why none exists.

Tool calls: none. My inherited context already held the board entry, the commit messages of the range, the diff pieces and the decision record.
