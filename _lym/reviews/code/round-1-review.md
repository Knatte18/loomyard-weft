---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/tenting/tenting.go#forAgent
    summary: "The stand-ins for a start made inside a tent (emptyAccountDir, emptyLoginFile, the inside branch of declaredGitShimDir, and the sessionOwner parameter that feeds the first) served only code runs. The cut leaves them unused, and two doc comments and a PATTERN file still describe them."
    fix: >-
      Delete what only a start resolved inside a tent used.
      (1) In internal/tenting/tenting.go drop both Inside() branches of forAgent, emptyAccountDirName, emptyAccountDir and emptyLoginFile;
      fill the account placeholders from resolved.ConfigDir and resolved.LoginFile;
      replace declaredGitShimDir with a direct EnsureGitShimDir(tenterPath) call;
      drop the sessionOwner parameter of ForAgent and forAgent; and drop the lines of the package doc (lines 6, 7 and 9)
      and of ForAgent's doc (the inside-a-tent shim clause, the empty directory and file, the nested start, the sessionOwner failures) that describe them.
      Keep Inside, GitShimDirEnv, GitShimRoot and tempRoot, which have other users.
      (2) Drop sessionOwner from ForAgentUnder in internal/tenting/export_test.go,
      and in internal/shuttleengine from AgentConfinement, tentConfinement and reviveLine with their doc lines;
      delete strandSessionOwner, its use in reviveRecordingTented and its table test in tenter_test.go;
      in internal/claudecli/machine.go drop the lymtemp.Dir() call, its error branch, its doc line and the import if nothing else there uses it.
      Update the test callers: internal/tenting/tenting_test.go, internal/tenting/agentpolicy_hub_linux_test.go,
      internal/shuttleengine/tenterreach_test.go, the other reviveLine callers in that package's tests,
      and internal/creelcli/smoke_broker_sandbox_test.go.
      (3) Delete the two inside-a-tent rows of TestForAgent_FillsTheGitShimDir.
      (4) Delete the internal/tenting/tenting.go:os.CreateTemp entry of allowedBareTemp in cmd/lym/baretemp_test.go, leaving the list empty.
      (5) In pattern/PATTERN-lym-files.md delete the exception for the empty login file, make the host git exception the only one,
      and replace the empty account directory as the session directory's example.
      Keep lymtemp.SessionDir, which internal/machinecli/restorebytes.go calls.
      Leave the insideTent guards of internal/shuttleengine/tenterreach.go as they are, since the record leaves the session wrap alone.
      Unverified: that the scan in cmd/lym/baretemp_test.go accepts an empty allowlist, and that no further test file passes sessionOwner; go vet with the test tags shows the latter.
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/tenter.go#checkStart
    summary: "The stopped parameter told a refused session start from a refused code run. With the code run gone every caller passes sessionStartRefused, so the parameter is leftover plumbing through six functions."
    fix: >-
      Drop the stopped parameter from checkStart, primeRefusal, nodeConfigRefusal and refusedStart in internal/shuttleengine/tenter.go,
      from checkGuardedLinks in internal/shuttleengine/accountlinks.go
      and from tentCredentials.refusal in internal/shuttleengine/tentcredentials.go,
      and use the constant sessionStartRefused in each message in its place, so every refusal text stays as it is.
      Drop the doc lines that explain stopped, and update the callers in tenter.go (reviveRecordingTented, reviveLine, checkSessionStart, checkTenterStart).
      Unverified: whether a test calls one of these functions directly; go vet with the test tags shows it.
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:41
    summary: "The change description says no test has been run on this change, but the gates darn-write and darn-guards passed on this commit's tree."
    fix: "In the section `## Not run`, delete the sentence `No test has been run on this change.` and the go vet sentence after it, and keep the sentence on the gate run and hardener deploy worth trying by hand. When F1 is fixed, also name the removed inside-a-tent stand-ins in the `internal/tenting` bullet of `## What is gone`."
---

The change does what the record asks.
Every code run named in the goal starts its command directly, with the environment its tenting-off branch had.
No gate, Verify, drift, deploy, rename or format path resolves a confinement any more.
The kept protections stand: `GOTOOLCHAIN=local`, `-mod=readonly`, the git shim stripping, the slot variables, limits and kill paths.
`langtable/tent.go` stays rightly, since `internal/tenting/agentcache.go` and `lym machine restore-bytes` read it.

This review ran no test itself.
It read the logs of the recorded verify run on this tree, which passed, and `go vet` was clean on the changed packages.

### [MEDIUM] Stand-ins for a start inside a tent have no user left

**Location:** `internal/tenting/tenting.go#forAgent`

**Issue:** The goal asks to delete from `internal/tenting` what this cut leaves unused.
At the merge base the doc of `emptyAccountDir` read "Only code a session started resolves a confinement inside a tent",
and that of `declaredGitShimDir` read "only a code run resolves a confinement there".
The diff removed both sentences and kept the code.

No remaining caller of `ForAgent` starts a session from inside a tent:

- `shuttleengines.Access` gives a tented caller a brokered runner, and `shuttleengines.InProcessReed` refuses one, which covers the revivals in `reedcli` and `battencli`.
- `operatorLaunchInTenter` in `internal/claudecli/machine.go` refuses.
- `lym loom run`, `lym burler run` and webster's standalone mode refuse, and `lym loom step`, `start` and `resume` go through the broker.
- `internal/loomcli/brokerrun.go` runs on the host for the broker.

The nested-start subtest that covered `emptyAccountDir` and `emptyLoginFile` is deleted too, so that code is now both unused and untested.
The package doc and `ForAgent`'s doc still explain it by "Code a session starts there", which is the removed run.
Two lenses raised those doc lines on their own; the deletion settles them.

### [LOW] `stopped` has one value

**Location:** `internal/shuttleengine/tenter.go#checkStart`

**Issue:** `codeRunRefused` was the other value and is deleted.
Both `checkStart` calls and both `checkGuardedLinks` calls pass `sessionStartRefused`,
and the parameter is still handed on to `primeRefusal`, `nodeConfigRefusal`, `refusedStart` and `tentCredentials.refusal`.

### [LOW] The change description says nothing was tested

**Location:** `_lym/landing/summary.md:41`

**Issue:** `## Not run` opens with "No test has been run on this change."
`.lym/verify/verified-tree.yaml` records `lym gate test --wait --gate darn-write --stop-on-fail` and `lym gate test --wait --gate darn-guards` as verified on commit `e77d18d6a`,
after the description was written.
The landing commit would carry a false statement.

## Rejected

- `docs/research/README.md` and `llm-code-run-unconfined.md` still say paths 1, 3, 4, 5 and 6 are closed by tenting, which this change reopens: the record says `docs/research` stays as it is.
- The nested-start comments in `internal/tenting/agentpolicy/grants.yaml`: they describe how tenter treats a nested start, and a test holds the file equal to tenter's own copy.
- "it is off the PATH of every code run lym starts" in `docs/overview.md`, and the matching line of `PATTERN-tent-git-writes.md`: still true, since each run strips the shim.
- The inside-a-tent guards in `internal/shuttleengine/tenterreach.go` and `claudeengine/tentconfig.go`: they belong to the session wrap, which the record leaves alone, and its deletion rule names `internal/tenting`.
