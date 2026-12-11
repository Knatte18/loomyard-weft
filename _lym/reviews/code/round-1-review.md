---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/prreview.go#closeRecordedPullRequest
    summary: PR-Review's tented halt in closeRecordedPullRequest fires before the status read, so a recorded pull request GitHub reports merged or closed, whose handling makes no GitHub write, still halts the run blocked, against HaltTented's doc of a call that would write on GitHub
    fix: "In internal/landingshed/prreview.go closeRecordedPullRequest, replace the tentedHalt call and the closeIfOpen call with: `api, status, action, err := pullRequestStatus(ctx, pr, origin.URL, rec.Number)`, returning `p.githubFailure(ctx, action, err)` on error; then, only when `status.State == pullrequest.StateOpen`, call `tentedHalt(ctx, p.deps, p.name, \"\")` and return its ending when non-nil, and otherwise call `api.Close(ctx, rec.Number, \"lym closed this pull request: \"+reason)`, returning `p.githubFailure(ctx, \"close the pull request\", err)` on failure. pullRequestStatus is the unexported package helper closeIfOpen already calls (internal/landingshed/finalize_pr.go, package landingshed), so it is visible here. Update the closeRecordedPullRequest doc line to say a tent halts only before closing an open pull request. Add a row to TestPRReview_Call in internal/landingshed/prreview_test.go: localOrigin, tented, record #7, Status scripted merged, expecting Done, no record, wantCalls [\"Status 7\"]. Unverified: the exact name of the merged-status scripted answer in that test file."
---

### [LOW] PR-Review halts in a tent where no GitHub write is due

**Location:** `internal/landingshed/prreview.go:173`

**Issue:** `closeRecordedPullRequest` calls `tentedHalt` before `closeIfOpen`, and `closeIfOpen` (`internal/landingshed/finalize_pr.go:244`) closes only a pull request GitHub reports open.
For a recorded pull request that is merged or closed, the untented row writes nothing on GitHub: it stops the session and drops the record locally.
Inside a tent the row halts `blocked` with `HaltTented` anyway and sends the operator to a host shell for a step that has nothing to write.
`HaltTented`'s doc (`internal/landingshed/handback.go:86`) and the new bullet in `docs/tenter-network.md` describe a call or step that *would* push or write on GitHub.
The host-shell rerun completes the step and nothing is lost, so the severity is LOW.
Finalize's `dropRecordedPullRequest` already used the same placement before this diff, and that call site is not this finding's subject.

## Rejected

- Correctness lens, F1 sub-case "ended review at its gated head": `openPullRequest` runs `pushTask` at `prreview.go:227-229` whenever `rec.ReviewEnded` holds, before it reaches the `wait` at line 240, so that path pushes, and halting before it is correct.
- Correctness lens, F1 sub-case "`prOpen`'s `already` answer refused": `pr open`, `pr update` and `pr close` exist to write on GitHub, and refusing at their top is the change description's stated design. The host-shell rerun gives the same answer.
- Affected-set lens F1 (`contracts/orchrole/role-beams.md` gives no do-not-retry instruction): the amended entry asks for refusals that name the host-shell step, and each refusal's `way forward:` clause does that. The entry asks for no stencil change, so this is outside its scope.
- No `Root-Cause:` trailer: the entry asks for new tent guards on writers that had none, not a fix of a defect in existing code.
- `TestPRUpdate`'s tented row asserts only the message, with no no-push check: the refusal is the function's first statement, `TestPROpen`'s and `TestMarkReady`'s tented rows assert no push or write through the same `tentedRefusal` path, and a missing test for a single case is no finding under the rubric.
- Merge danger `two-way` / blast radius `landing`: the diff changes no record format, config meaning or outward push behaviour beyond refusing inside a tent, and `landing` covers the PR-Review, beam pull-request and teardown close paths it touches.
