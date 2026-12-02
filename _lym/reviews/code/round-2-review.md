---
verdict: BLOCKING
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    location: internal/beamcli/land.go#openForReview
    summary: "lym beam ready under review still opens a pull request (prOpen, API.Create) and pushes and edits one (prUpdate), while PATTERN-github-auth in PATTERN.md (line 29, outside the changed files) still allows only PR-Review, Finalize, `lym beam pr` and pair teardown to open a pull request; no commit of the range carries a Pattern-Departure trailer and PATTERN.md is unchanged, so the code the record asks for breaks the listed constraint"
    fix: "The parent ruled the open in scope, so keep openForReview as it is and amend the constraint. In PATTERN.md, edit the `PATTERN-github-auth` bullet (line 29) so its verb list reads: only PR-Review, Finalize, `lym beam pr`, `lym beam ready` under `beam.pull_request: review`, and pair teardown open, reopen, merge or close a pull request; `lym beam pr` and `lym beam ready` never merge. Leave the rest of the bullet unchanged. Unverified: whether a test behind the entry's (test) marker lists the packages or verbs allowed to call pullrequest.API.Create; a grep of internal/**/*_test.go for github-auth found none, so if such a guard exists under another name, add beamcli's ready path to it in the same change."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
---

### [BLOCKING] lym beam ready opens a pull request that PATTERN-github-auth does not allow it to open

**Location:** internal/beamcli/land.go#openForReview (the constraint to amend is PATTERN.md:29)

**Issue:** Under `beam.pull_request: review`, `openForReview` calls `prOpen`, which runs `API.Create`, when no pull request is recorded.
When the recorded one is behind the beam's head, it calls `prUpdate`, which pushes and runs `API.Edit`.
`PATTERN-github-auth` still names only PR-Review, Finalize, `lym beam pr` and pair teardown as the verbs that open a pull request.
No commit in `0cd956d9..HEAD` carries a `Pattern-Departure:` trailer, and PATTERN.md has no change in the range.
The parent ruled the open in scope as fixer work, and the round-1 fixer left it with no disposition.
The code does what the record asks, but the constraint still forbids it, so the finding stays open until the constraint names `lym beam ready`.

## Focus departures

None. Every focus item was reached, with these verdicts:

- `land` and `landCmd`: `landAdmitsStrand` refuses a strand that is neither empty nor an orch before any read, and the refusal names the operator's approval or merge on GitHub and `lym beam land <slug>`. `TestLand` has a refused non-orch row and an admitted orch row. PATTERN-landing.md's review-ending rule and the `PATTERN.md` summary both name the verb. The dobby passes an empty strand. Not a defect.
- `openForReview` and PATTERN-github-auth: still open; see the finding above.
- `landBeam` and `recordLand`: an awaiting reading on a closed episode (`Land` set, neither `Refused` nor `ReviewWait`) returns before any post or Land. The passing, awaiting, passing subtest would see two lands and a notice if that guard broke. Not a defect.
- `RenameRunSettingsValues`: drops a merge-in from an entry's run_settings with a line, and `carryMovedRunSettings` in hubreconcile/walk.go calls it on every walk. The merge task keeps its slug, so the lookup still answers merge-in for it. The carry_test rows pin the drop, including the case where merge-in is the only key. Not a defect.
- Texts: template.yaml, `ResolvePullRequest`, landingshed's doc.go and docs/overview.md match the removal and the review wait. `beamModeUnreadableReason` derives its list from `beamsetting.PullRequestValues`. Not a defect.
- `parentOfChain` no longer marks `MergeTask`. `isBeamMergeTask` requires the head's project to be a non-entry place with a name, which only a beam's board place is. `TestTaskSettingChain`'s `MergeTaskOfABeamIsMarkedOnItsHead` row fails if the chain builder stops marking. Not a defect.
- New review-path branches: each one has a row that fails when the branch breaks. These are the blocked draft, a failing open, a failing update, the nil API (`apiErr` leaves `side.API` nil), the unreadable beam.yaml, the run_settings merge-in, and the refusal after a review-wait notice. Not a defect.
- `markReady` and `openForReview` wording: the way-forward line says the dobby merges the beam into its parent. Both open and update refusals end with ``then run `lym beam ready <slug>` again``. `recordedPullRequestUpdatable` skips the update for a pull request that is not open. The closed-behind-head row asserts no push and no Edit; prkit repeats the last scripted Status, so the later judge still sees closed. Not a defect.
