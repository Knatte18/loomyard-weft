```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, run one concrete input step by step and report wrong results, swallowed errors or state left inconsistent.

**Per function or branch: the case run, and the result**

- **`landingshed.tentedHalt`** (finalize_pr.go:173–183, a method turned into a function)
  - Case: `Deps.Tented` nil → returns nil. Correct.
  - Case: `Tented` returns true, producer `"Finalize"`, prefix `LandingStopPrefix` → the reason is byte-for-byte the old one. Correct.
  - Case: producer `"PR-Review"`, prefix `""` → the reason has no prefix and the kind is `HaltTented`. This matches the row's other halts, since `p.githubFailure` also passes `""` (prreview.go:952). Correct.
- **The three call sites in `Finalize`** (finalize.go:585, finalize_pr.go:458, 534): the change is a mechanical substitution and behaviour is unchanged. Correct.
- **`PRReview.openPullRequest`**, tented check on its first line (prreview.go:202–205)
  - Case: tented, no record, GitHub origin, review mode → halts before `holdWhileCovered`, `TaskHead`, `pushTask` and `API`. Pushes 0, calls none, no record. Correct.
  - Case: tented, recorded review not ended, live session → the halt is Stuck, so `endSession` stops the recorded session (prsession.go:245–251). Before the diff the push also failed and halted, which stopped the session too. The resume brings the session back. Not a regression, no finding.
  - Case: tented, record with `ReviewEnded` and head == `GatedHead`, pull request already merged → halts. Without the tent this path goes straight to `wait` with `keepsSession=false` (prreview.go:239–240) and pushes nothing. The halt refuses a path that may write nothing (finding F1).
- **`PRReview.closeRecordedPullRequest`** (prreview.go:173–175)
  - Case: no record → `done()` before the check. Correct.
  - Case: tented, record #7, pull request open → halts and keeps the record, with no Close call. Correct.
  - Case: tented, record #7, GitHub reports it merged or closed → still halts. Untented, `closeIfOpen` would write nothing on GitHub and the row would only stop the session and drop the record locally. This path writes nothing yet is refused (F1).
- **`decide`'s merge-at-once branch** under a tent → `done()` with no halt, leaving the halt to Finalize. Correct.
- **`landDeps.tented()`** (pr.go:272–274)
  - Case: `Tented` nil → false. Correct.
  - Case: `Tented` returns true → true. Correct.
- **`tentedRefusal("lym beam pr open", "b")`**: the message names the verb, "inside a tent", and a way forward of `` `lym beam pr open b` `` from a host shell. Correct.
- **`prOpen`, `prUpdate`, `prClose`**, tented checks on the first line
  - Case: tented → refuses before `judgeAwaitingBeam`, any read, push or write. Correct.
  - Case: tented `prOpen` on a recorded open pull request already at the beam head → refuses. Untented, this answers `already`, with one commit and no push (pr_test.go:100). It is a refusal of a call whose only write would be a local commit. The host-shell rerun completes it. LOW at most; folded into F1.
  - Case: tented `prClose` on a merged recorded pull request → refuses, and the record is not dropped. The host-shell rerun drops it. The state stays consistent.
- **`openForReview`, update branch** (land.go:275–295)
  - Case: tented, record with `PushedHead` "head1" and beam head "head2", `recordedPullRequestUpdatable` true → returns `record` and `tentedRefusal("lym beam ready","b")`. `markReady` returns the error before `MarkReady`, so no ready record is written. Correct.
  - Case: `BeamHead` fails → `rerunRefusal` names `lym beam ready b`, before the tent check. Correct.
  - Case: not updatable (closed or merged) → returns nil, with no tent refusal. Correct.
  - Case: head equals `PushedHead` → returns nil, and the ready record is written inside the tent. Correct, and matches the test row "…WritesTheRecord".
- **`openForReview`, open branch**
  - Case: tented, no commits → returns nil, no refusal. Correct.
  - Case: tented, origin missing → returns nil. Correct.
  - Case: tented, has commits, full origin → refuses before `prOpen`. Correct.
  - Case: `PullRequestSide` fails → `rerunRefusal`. Correct.
- **`recordDescription` → `prUpdate`**, tented (describe.go:62–78): the description is recorded first. The tent refusal is wrapped in `afterRecordError` as "lym beam describe: the description of b is recorded, but its pull request is not updated: lym beam pr update: …; way forward: the operator runs `lym beam pr update b` from a host shell". The state is consistent and the way forward completes the update. Correct.
- **`hubLandDeps.Tented = tenting.Inside`**
  - The dobby callers (`beamLandReading`, `beamDescribeDeps`, `land`) run in the hub daemon, which `RefuseHubDaemonInTent` keeps out of tents, so `Inside` is false there and nothing changes.
  - Correct.
- **`closeOpenPullRequest` with `tented`** (pullrequest.go:90–118)
  - Case: gone → warns and returns before the tent check. The gone call passes `tented=false`, which is irrelevant since the function returns first. Correct.
  - Case: `found=false` → nothing. Correct.
  - Case: tented, client open fails, or the status read fails (`ErrNoTentRoute` when `LYM_GITHUB_API_URL` is unset) → the existing warning names the URL. Correct.
  - Case: tented, closed or merged → returns silently. Correct.
  - Case: tented, open → warns with slug, URL and the `gh pr close` way forward, with no Close call. The teardown continues. Correct.
- **`closePairPullRequest` wiring**: `tenting.Inside()` is evaluated at the call. Correct.

**Findings**

- **F1**
  - Severity: LOW
  - Class: design
  - Location: internal/landingshed/prreview.go:173 and :203
  - Summary: PR-Review's tented halt fires on paths that would make no GitHub write.
    - A recorded pull request GitHub reports merged or closed, in `closeRecordedPullRequest`.
    - An ended review at its gated head, which goes straight to `wait` with no push.

    These are halted `blocked` for a host-shell step that has nothing to write on GitHub. This contradicts `HaltTented`'s "call … that would push … or write on GitHub" (handback.go:86) and the doc's "step that would push … or write" (docs/tenter-network.md:147).
    The same early placement in `prOpen` refuses its write-free `already` answer.
  - Evidence:
    - prreview.go:165–176: the halt comes before `closeIfOpen`, which writes only to an open pull request (finalize_pr.go:244).
    - prreview.go:239–240: the ended review at its gated head goes to `wait` with no push.
    - pr.go:52–54 together with pr_test.go:100.
  - Mitigation: the host-shell rerun completes each case, so no state is lost, which is why this is LOW. Finalize's `dropRecordedPullRequest` has the same placement (finalize_pr.go:534).

No other correctness defects found.

No throwaway repository was created.

Tool calls:
1. `PRReview.endSession` (not found in the prreview files) and `markReady`: needed whether a tented halt stops the live session, and whether ready writes anything before `judgeReadyLanding`.
2. prsession.go `endSession` and the `wait` entry in prreview.go: needed the session-stop rule on Stuck, and what the ended-review wait does before it pushes anything.
