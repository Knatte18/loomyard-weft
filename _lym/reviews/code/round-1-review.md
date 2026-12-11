---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/friction/friction-template-reflection.md:64
    summary: The friction reflection agent runs tented through shuttle and files only through lym selfreport create, which now refuses there, so every tented reflection ends with no report and is classified failed, again on every retry.
    fix: "In contracts/stencils/friction/friction-template-reflection.md Step 3 (line 64-66) add that inside a tent a lym selfreport create that refuses is not retried: the agent files the same issue as a board note with lym board upsert and \"kind\":\"note\", for the operator to file from a host shell, as the refusal's way forward names. In Step 4 (line 92-93) narrow the rule so that only a create failure other than the tent refusal ends the turn without a report, and have the report record each issue filed as a board note by its slug. Unverified: whether the orch texts that name lym selfreport create (contracts/orchrole/orch-role.md:179, contracts/orchrole/role-findings.md:8, contracts/stencils/autonomy/autonomy-kind-run-notice.md:21) are read by a tented session; if so, add the same board-note fallback there."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: docs/tenter-network.md:175
    summary: The page states that a tented program writes no GitHub repository and lists four disabled verbs, but PR-Review (prreview.go pushTask, findOrOpenPullRequest, Edit, SetDraft, closeIfOpen), lym beam pr, ready and close (beamcli/pr.go) and pair teardown (pairteardown/pullrequest.go Close) are left unguarded and still try their writes inside a tent.
    fix: "Choose one. (a) Accept the gap: in docs/tenter-network.md reword line 156 and the 'What tenting disables' list (lines 175-184) so they say that only the four listed verbs refuse, and that PR-Review's task push and pull-request writes, lym beam pr, lym beam ready, lym beam pr close and pair teardown's pull-request close are not refused inside a tent: the github route refuses their push, and their REST calls do not go through the github-api route; drop the matching blanket sentence from the HaltTented, Deps.Tented and boardcli doc comments where they say a tent makes no GitHub write. (b) Build the guard: give PR-Review a tented halt before its first pushTask (prreview.go:219) and before closeIfOpen (prreview.go:171), and refuse the beam pr verbs inside a tent, which the board entry's Delivers line does not list, so it needs the parent's ruling or a new board note."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/overview.md:768
    summary: The diff adds four overview lines on the network page and the tented refusals, while the board entry takes D1 whole but the overview rows, which belong to another part.
    fix: Delete the four lines the diff adds at docs/overview.md:768-771, from 'The policy's starting env and network sections are the block in' through 'halts the run for a host-shell `lym loom step --until-stop`.', leaving the overview rows to the part that takes them.
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:4
    summary: The change description claims the change makes every lym verb that writes to GitHub refuse inside a tent, but PR-Review, the lym beam pr verbs and pair teardown are not refused.
    fix: "In _lym/landing/summary.md line 4 replace 'and makes every lym verb that writes to GitHub refuse inside a tent, naming the host-shell step that does the write instead.' with 'and makes the intake close and import, Finalize's landing through GitHub and lym selfreport create refuse inside a tent, each naming the host-shell step that does the write instead.' Also drop the 'docs/overview.md points at it and names the tented refusals.' sentence if F3 removes those lines."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/intake.go:537
    summary: In intakeClose the tented refusal comes before the intake strand's listing check, so a tented strand naming an issue outside its listing gets a ready close payload for the operator instead of the listing refusal.
    fix: In intakeClose move the `if caller.tented { return outputError(out, tentedCloseRefusal(...)) }` block to just after the `if caller.isIntakeStrand() { if err := caller.checkListed(number); ... }` block and before the first GitHub call, so the listing refusal wins; checkListed reads only the local intake record, so the close still refuses before any GitHub call. Add a row to TestIntakeClose only if an intake-strand fixture is already available there; unverified whether one is.
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:583
    summary: A tented landing through GitHub halts only inside mergeOnGitHub, after mergeAndGate ran the whole landing gate, and possibly a fixer, inside the tent while holding the parent lock, work the halt then throws away.
    fix: "In landUnderLock, right after `landing, end := fz.pullRequestLanding(ctx)` returns with landing.merge set (finalize.go:583), return fz.tentedHalt(ctx) when it is non-nil, before parentPushBlocks; keep the checks in dropRecordedPullRequest and landingForDecision's reopen, and keep or drop the one in mergeOnGitHub. Unverified: that the tented rows of TestFinalize_PullRequest keep their wantCalls, since the halt now comes before the gate."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:264
    summary: The board skill's Intake section still says import comments on the issue and closes it, with no word that inside a tent import leaves that to a host shell and close refuses.
    fix: "In plugins/ly/skills/board/SKILL.md after line 264 ('and `import` comments on the issue with a pointer and closes it.') add: 'Inside a tent, which makes no GitHub write, `close` refuses before any GitHub call and `import` writes the board and leaves the comment and close to a host shell; its error carries the `close` payload.'"
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:105
    summary: The blast radius names landing, but the diff can also break the board intake close and import and lym selfreport create, which a wrong tent mark refuses.
    fix: "In _lym/landing/summary.md line 105 replace '**Blast radius:** landing' with '**Blast radius:** github', the one word that covers every GitHub-writing verb the diff can stop."
---

### [MEDIUM] Tented friction reflection can never file and always fails

**Location:** `contracts/stencils/friction/friction-template-reflection.md:64`

**Issue:** D9 makes `lym selfreport create` refuse when `LYM_TENTED` is set (`internal/selfreportcli/cli.go:120-122`).
The reflection agent is built as a `shuttleengine.Spec` (`internal/frictionengine/spec.go:1`), so it runs tented while `shuttle.tenting` is on.
Its stencil files only through `lym selfreport create` (line 64-66), and line 92 reads "If a `lym selfreport create` call fails, end your turn without writing the report."
Every tented reflection therefore fails, and the notes go to the next reflection, which fails again.
The refusal's own way forward, a board note, is not in the stencil.

### [MEDIUM] Unguarded GitHub writers contradict the page's "writes none"

**Location:** `docs/tenter-network.md:175`

**Issue:** The page says a tented program "reads the hub's own GitHub repositories under the operator's token, and writes none" (line 156), and lists four disabled verbs.
The overview, `HaltTented`'s comment and the boardcli doc repeat that a tent makes no GitHub write.
PR-Review runs in the same tented `lym loom step` as Finalize.
It pushes the task branch (`internal/landingshed/prreview.go:219`, `:264`), opens or finds a pull request (`:286`), edits it, marks it ready (`:270`) and closes one (`:171`), all with no tent check.
`internal/beamcli/pr.go` (Create `:99`, Reopen `:140`, SetDraft `:254`, Close `:411`) and `internal/pairteardown/pullrequest.go:108` are unguarded too.
Inside a tent, the `github` route refuses their push, so PR-Review halts as a failed push, with a push way forward that does not apply.
Their REST calls go straight to `api.github.com`, since nothing reads `LYM_GITHUB_API_URL` yet.
The record's D1 claims only two tented paths need a write, and the entry's Delivers line lists only those, so guarding PR-Review is a scope call for the parent.

### [MEDIUM] Overview lines the entry leaves to another part

**Location:** `docs/overview.md:768`

**Issue:** The entry reads "Takes: D1 whole but the overview rows", yet the diff adds four overview lines on the network page and the tented refusals.
No traced change forces them, and no trailer explains them.

### [MEDIUM] Change description over-claims the refused verbs

**Location:** `_lym/landing/summary.md:4`

**Issue:** The description says the change "makes every lym verb that writes to GitHub refuse inside a tent".
The diff refuses four paths only, and PR-Review, the beam pr verbs and pair teardown are not among them (see the finding above).

### [LOW] Tent refusal outranks the intake listing check

**Location:** `internal/boardcli/intake.go:537`

**Issue:** For a tented intake strand, `intakeClose` refuses for the tent before `checkListed` runs.
An issue outside the strand's listing then gets a ready `close` payload, which the intake stencil sends on to the operator.
That gets around the listing guard, which `intakeImport` checks first.

### [LOW] Tented landing gates and fixes before it halts

**Location:** `internal/landingshed/finalize.go:583`

**Issue:** `tentedHalt` runs first inside `mergeOnGitHub` (`finalize_pr.go:552`).
That is reached only after `mergeAndGate`, `commitParentRecords` and `recheckLock` (`finalize.go:677-708`).
So a tented landing through GitHub runs the full landing gate, and possibly a fixer session, inside the tent while holding the parent lock, and then halts.
The host-shell rerun has to do that work again.
`landing.merge` is already known once `pullRequestLanding` returns.

### [LOW] Board skill omits the tent behaviour of intake verbs

**Location:** `plugins/ly/skills/board/SKILL.md:264`

**Issue:** The skill's Intake section says `import` "comments on the issue with a pointer and closes it", with no tent caveat.
Inside a tent that no longer holds (`internal/boardcli/intake.go:501-505`, `:537-539`).

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:105`

**Issue:** The blast radius is `landing`, but a wrong tent check also stops `lym board intake close`, the close step of `import`, and `lym selfreport create`.

## Rejected

- The tent mark in tests: `tmuxkit.Main` unsets `LYM_TENTED` (`internal/testkit/tmuxkit/tmuxkit.go:620`), and selfreportcli, boardcli and loomcli run under it. landingshed's tier0 rows set `Deps.Tented` directly. An inherited mark changes no result.
- The github-api allow list: every read `internal/pullrequest`, `internal/hubissues` and `githubclient.Login` make matches a pattern. tenter matches the escaped path without the query, `**` spans segments, and go-github v75 leaves a branch in `rules/branches/` unescaped. The one GraphQL request is `SetDraft`'s mutation, a write the list rightly refuses.
- The page's present-tense claims that lym fills `account_dir` and alerts the orch on spent budgets are not true of HEAD. D1 asks the doc to state them as the names other tasks build, and the change description says so. Flagging them would be a finding against the answer key.
- `Loosened-Check:` on `wiring_seams_test.go`: the entry exempts a new field, and no existing assertion is loosened.
- The deny_body selectors for image blocks nested in a document's source are not driven by the test. The acceptance criterion asks only for the URL image block and the tool-result document, and both are driven.
- D10: the note `tented-codex-route` is filed in the `closed-area` project.
- Finalize's paths: recorded-beam open, merge-at-once open and reopen, the open record, drop-record and reopen all reach `tentedHalt` before `PushTask` or any pull-request write. An already-merged pull request and a local landing make no GitHub write. A halt releases the parent lock through `landUnderLock`'s defer and leaves the queue entry untouched. A host-shell `lym loom step --until-stop` reruns Finalize.
