```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the decision that asks for it.

**Decisions** (the board entry's `## Goal` points and the `Added after Discussion` entry)
- **G1:** drop the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants from the agent policy.
- **G2:** drop the same three grants from tenter's test data.
- **G3:** add the three directories to the tent check's write probes.
- **A1** (Added after Discussion, parent): edit nothing in tenter's repository; once the orch mails the version, bump tenter in `go.mod` and `go.sum` to it, and the parity test passes as it stands.
- The Goal's "Once every records write goes through creel's broker" is a precondition, not a change to build.

**Per change**
- **C1:** `internal/tenting/agentpolicy/grants.yaml` removes the three grants and rewrites the header and `bolt-git-common-dir` comments. Traces to G1.
- **C2:** `go.mod` and `go.sum` pin tenter to `v0.7.1-0.20261215110401-37bce16a5b99`, whose `cli/testdata/lym-agent/grants.yaml` lacks the three grants. Its non-comment content is identical to lym's copy, per the diff in my context. Traces to G2 as amended by A1. No tenter file is edited.
- **C3:** `internal/shuttleengine/tenterreach.go` adds the store-write dirs of every non-prime checkout, Bolt's included, to the guard's git writes. It renames `codeStoreWriteDirs` to `storeWriteDirs` and updates the `tentGuard` and `tentGuards` doc. Traces to G3.
- **C4:** the added line in `internal/shuttleengine/doc.go`. Forced by C3, since the package doc lists the probed paths.
- **C5:** the `wantGuarded` entries in `internal/shuttleengine/tenter_test.go` for the store's objects, refs and logs. Forced by C3, which changes the probed paths that test asserts.
- **C6:** the `TestTentReach` row `ACodeRunThatCanWriteTheRecordsStoresRefsIsRefused`, the `linkedBolt` fixture and the doc line in `internal/shuttleengine/tenterreach_test.go`. Forced by C3, as the test of the new probe.
- **C7:** `internal/tenting/agentpolicy_test.go`, where `TestAgentPolicy_GrantsNoWriteOnTheCodeStore` becomes `TestAgentPolicy_GrantsNoWriteOnEitherStore` and checks both common dirs, plus its file header. Forced by C1.
- **C8:** `internal/tenting/agentpolicy_hub_linux_test.go`, where the test is renamed to `…NoRefOfEitherStore` and runs `update-ref` in the records sibling too. Forced by C1.
- **C9:** the `PATTERN-tent-git-writes` entry in `PATTERN.md` and `pattern/PATTERN-tent-git-writes.md`: the intro, The grants, The start check, The own records commits, and The board writes and the records pulls. Forced by C1 and C3, because the old text said the records store keeps its write grants, which is now stale. The rubric's declared-changes list is empty, so this is a doc the change forces, not a declared entry.
- **C10:** merge commit `930385087` from main. `git show --remerge-diff` printed only the header, so no conflict resolution of the branch's own is in it. Not a subject.

**Per decision**
- **G1:** C1, with C7, C8 and C9 forced by it.
- **G2:** C2, under A1.
- **G3:** C3, with C4, C5, C6 and C9 forced by it.
- **A1:** C2. No tenter edit.

No change traces to no decision, and no decision is left unbuilt.

**Findings**
1. **MEDIUM, class `decision`, at `go.mod:8`.** The tenter pin is an untagged pseudo-version of tenter's main, not a tagged release. A1 says the orch asked ten:orch (creel #8312) to "tag a release" and the run bumps "once the orch mails the version". The change description says moving to a tagged release "is left to a later change". The diff gives no evidence that the mailed version was this pseudo-version, and the proxy lists no tag past `v0.7.0`.
   - Evidence: `_lym/discussion/decision-record.md:19`, `_lym/landing/summary.md:12` and `:31`, and the `go list -m -versions` output in context (`v0.1.0 … v0.7.0`).
   - Fix: leave the pin in place and defer to the run's parent. The parent either confirms that the mailed version is this pseudo-version or names the tagged release to bump to.

Tool calls: none. No throwaway repository was created.
