```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the record's goal points and its added entry.

**Decisions**
- **G1 (Goal, Idea §1):** give testkit a recorded GitHub stand-in that `pullrequest.Client` runs over, in the manner of `tmuxrec`.
- **G2 (Goal, Idea §2):** move the PR-Review session tests off `prkit.API` onto that stand-in.
- **A1 (Added after Discussion, parent, 2026-11-28):**
  - the contract test sits in tier 3 and runs by hand only;
  - the run makes no live GitHub call;
  - the run commits the kit, its tier-0 replay test and the contract test with `-ghrec.write`;
  - the PR-Review mail test stays on prkit until recordings exist;
  - the change description names the recording step: repository and pull request, and the tier-3 command.

**Per change**
- **C1:** `internal/testkit/ghrec/ghrec.go` and `record.go` add Recording, Exchange, Reading, Bindings, Replay and Recorder, with Load, Save, Embedded and Names. Traces to G1 and A1 (the kit).
- **C2:** `recordings_test.go` adds the tier-0 `TestRecordings_Replay` and `TestRecorderAndReplay_BindTheTestsOwnValues`. Traces to A1 (the tier-0 replay test).
- **C3:** `recordings_realgithub_test.go` and `scenarios_test.go` add the tier-3 `TestRecordings_RealGitHub` with `-ghrec.repo`, `-ghrec.pr`, `-ghrec.base` and `-ghrec.write`, and the `pull-request-edit` scenario. Traces to A1 (the contract test and its write mode).
- **C4:** `testmain_test.go` runs `tmuxkit.Main`. Forced by C1 and C2: PATTERN-test-isolation requires it of every test package.
- **C5:** `testdata/README.md`. Forced by C1: `//go:embed testdata` needs a file while no recording exists.
- **C6:** `docs/overview.md` adds one testkit line for ghrec. Forced by C1: the kit list there names `tmuxrec` beside it.
- **C7:** `internal/pullrequest/doc.go` changes "an httptest server" to "a stand-in for GitHub's API". Forced by C2 and C3: ghrec's tests now hand `NewWithClient` a replay client, which the old sentence no longer covered.
- **Change description (`_lym/landing/summary.md`):** traces to A1.
  - It gives the tier-3 command in full.
  - It describes the repository and pull request the operator must pick, as "an open pull request whose title and body the test may set and restore", without naming one.

**Per decision**
- **G1:** built by C1, with C2 to C7 in support.
- **G2:** narrowed by A1. No change moves `internal/loomcli/prreview_mail_integration_test.go`; the diff pieces touch no `internal/loomcli` file. A1 licenses this, and the summary's "Not in this change" says so.
- **A1, tier 3 and hand-run only:** built by C3 (`tiergate.Require(t, 3)`, and tier3 in the hub's `gate.yaml` is `manual: true`).
- **A1, no live GitHub call:** no recording is committed and the testdata holds only `README.md`, which is consistent with no tier-3 run. No change makes a call.
- **A1, commit kit, tier-0 test and contract test with write mode:** built by C1, C2 and C3.
- **A1, mail test stays on prkit:** no change touches it, as A1 asks.
- **A1, change description names the recording step:** the command is present. On the repository and pull request, A1's own rationale says no run has the operator's word for a named repository. The description can therefore only state what the repository and pull request must be, and it does. I read this as built.

**Findings:** none.
- Every change traces to a decision or is forced by a traced one.
- Every decision is built by a change, or deferred as A1 licenses.
- Neither commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none.
