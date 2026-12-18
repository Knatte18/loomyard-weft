---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D9
    summary: "D9 updates the study's preamble and index entry only in part 4, while parts 1 to 3 each land a change that acts on the study, which PATTERN-research-preamble requires to update both in the same change"
    fix: "Rewrite D9 so part 1 updates `docs/research/test-git-call-sources.md`'s preamble `outcome` and its index entry in `docs/research/README.md`, keeping `status: open`, to say the template recommendation is being acted on by this task's parts and which packages part 1 moved. Parts 2 and 3 extend that outcome with the packages they moved. Part 4 sets `status: acted-on` and names this task. Rewrite the second D9 `Review:` criterion to name each part's update, and the D6 list so parts 2 and 3 carry the outcome update."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D3
    summary: "D4's two-copy floor leaves D3's second-clone registration with no user: every `CloneSecond` start hub in the seven packages is copied by one test or row, so D3 adds hubforge code no registration uses"
    fix: "Either name in D3 the tests of the seven packages that would share one second-clone registration under D4, or drop D3, the D3 acceptance criterion, the second-clone half of D9's doc update and the second-clone half of the Scope bullet for `internal/hubforge`, and state in D4 that second-clone hubs stay built per test because none is shared. The single-use sites the record must account for are `internal/fabricengine/broadsquash_test.go:59` (two callers, one per hub kind, lines 36 and 39), `internal/fabriccli/anchor_integration_test.go:272`, `internal/fabriccli/hubpull_integration_test.go:97`, `internal/pairteardown/runread_integration_test.go:42` (its second clone follows a per-test status write) and `internal/boardengine/boltreplay_integration_test.go:537`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D3
    summary: "After the copy's fold amends and force-pushes the first board, the second board's HEAD is no ancestor of the new tip and its relocated `.lym-warp` is dirty, so no fast-forward or `Bolt.Pull` brings it to the pushed tip clean; D3 names no step that does"
    fix: "Applies only if F2 keeps D3. In D3's copy paragraph, replace 'it then brings the second hub's board to that pushed tip' with a named step: fetch in the second board, then hard-reset its board branch to the pushed tip as fixture git, dropping its old HEAD on purpose because the amend replaced it. Replace 'keeping every commit both clones made' with 'keeping the content of every commit both clones made'. Evidence: `internal/hubforge/template.go:478-479` amends and force-pushes, and `internal/fabricengine/bolt.go` `Bolt.Pull` returns a skip on a diverged board."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 guards against Go's test cache, which tier 2's `-count=1` already disables, and names no `--no-carry`, so a before run over an unchanged merge-base tree can be carried from an earlier green run and write no new `latest` cost"
    fix: "In D7 name the command `lym gate test --tier 2 --no-carry <the part's packages>`, as the study's method did, and reword the `measured` sentence to say it shows the run was not carried by the gate from an earlier green pass. In the D7 criterion and the D2 `internal/battencli` criterion, state that both runs use that command."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D7
    summary: "The before run is on the part's original merge base and the after run on its final tree; a catch-up onto a parent where `git-lookups-in-process` landed puts that saving into the part's fall, so the Open risks claim that the before run keeps the fall the part's own does not hold"
    fix: "In D7 state that the before run is taken on the base the after tree sits on, and is taken again after any catch-up of the part's branch onto its parent, so both runs differ only by the part's own change. Reword the Open risks line to rest on that rule."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 lets a package that misses its target pass by naming its tests left built per test, with no bound on the miss, so a package with no fall at all meets the D7 criterion"
    fix: "Bound the escape in D7 and its criterion: a package that misses its target names the tests D4 leaves built per test with the git calls each still builds, and its measured fall plus those named git calls reaches the target. A package that falls short of that sum fails the criterion."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#Constraints
    summary: "The Constraint fact that `git push --force origin HEAD` ignores the configured push refspec states git's behaviour but cites only lym source files, with no observed result or pin"
    fix: "Add the observed result to that Constraint fact. In a repository whose `remote.origin.push` is `refs/heads/*:refs/lym/heads/*`, `git push origin HEAD` and `git push --force origin HEAD` on branch `main` both updated origin's `refs/heads/main` and left `refs/lym/heads/main` absent, under git 2.53.0. Pin it in the D1, D2 criterion by asserting that a one-repository copy leaves origin's `refs/heads/main` at the code commit."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 says the one-repository mark, as part of the shape's name, keys the template slot, but a registration's slot is keyed by `Registration.Key`; the D1, D2 criterion's 'each copy gets its own template' tests the existing key rule, not D2"
    fix: "In D2 replace the first sentence's slot claim with: the mark is part of the shape's name, which names the fixture in failures; a registration's `Key` keys its template slot, so a one-repository registration takes a key of its own. Drop 'each copy gets its own template' from the D1, D2 criterion. In the support log's Q3, drop 'part of the template key'."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D8
    summary: "D8's rationale that a build function removes more builder call sites than it adds is false for `internal/fabricengine`, whose pair adds and copies already sit in single helpers in `broadrig_test.go`"
    fix: "Replace D8's rationale with: in `internal/fabricengine` the pair adds and copies already sit in one helper each, so registrations add call sites; the part routes every copy through one package helper and has each build function call the package's existing add helper, widened to take a `testing.TB`, so the count does not rise. The package's current count against `builderCallCap` is unverified: the fork counts said about 66, and the line grep could not separate calls from type references."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 says the motif run files the four parts, while the Auto-mode assumption says the parent files them and the board files parts only through a raddle run from the stored record; a split past three parts also needs a reason per extra part, which D6's rationale does not give"
    fix: "In D6 replace 'The motif run files four parts' with 'The record splits the work into four parts'. Add to its rationale why part 4 cannot merge into another part, such as `internal/boardengine` and `internal/fabriccli` sharing no hub shape with parts 2 and 3."
---

### [BLOCKING] D9 defers the study's preamble past three landings that act on it

**Location:** `_lym/discussion/decision-record.md` D9, and D6's part list.

**Issue:** `PATTERN-research-preamble` says a change that acts on a study updates the report's preamble and its index entry in the same change.
D6 lands four parts in turn, and parts 1 to 3 each move packages onto templates, which acts on the study's first recommendation.
D9 updates the preamble and index only in part 4.
After each of the first three landings, the index entry would still read "Outcome: open; nothing has yet acted on the study." (`docs/research/README.md:573`), which is false.
This breaks a listed constraint by the record's own text.

### [MEDIUM] D3's second-clone registration has no user under D4's floor

**Location:** `_lym/discussion/decision-record.md` D3, D4.

**Issue:** D4 declares a registration only when two tests or rows copy it.
Every second-clone start hub in the seven packages has exactly one copier:
- `squashBoardFlow` in `internal/fabricengine`, whose two callers use different hub kinds.
- One row in `internal/fabriccli` anchor.
- `TestCommand_PullHub` in `internal/fabriccli`.
- `TestReadRunPulled` in `internal/pairteardown`.
- One row in `internal/boardengine`.

The support log's Turn 1 calls these builds "mostly one-offs".
Its rejected alternative "Templates for every one-off one-repository or second-clone hub" applies to them.
D3 still adds a build step, a two-board catch-up, a fold over two boards, two teardowns and a tier1 criterion to `internal/hubforge`, and no registration in scope would use them.

### [MEDIUM] D3's copy cannot bring the second board to the amended tip as written

**Location:** `_lym/discussion/decision-record.md` D3, copy paragraph.

**Issue:** `commitRelocatedBinding` amends the first board's HEAD and force-pushes it (`internal/hubforge/template.go:478-479`).
The new tip is not a descendant of the second board's HEAD.
Relocation also rewrote the second board's `.lym-warp` working file, so that checkout is dirty against its HEAD.
A fast-forward fails on that board, and `Bolt.Pull` skips a diverged board.
D3 names no step that reaches the tip, so "both boards are clean against their upstream" and the D3 criterion do not follow.
Three lenses raised this.

### [MEDIUM] D7 measures against the wrong cache and names no `--no-carry`

**Location:** `_lym/discussion/decision-record.md` D7.

**Issue:** Tier 2 runs `go test` with `-count=1` (`internal/gateslot/doc.go:59-60`), so Go's test cache cannot replay a cost line.
The gate's carry can: over an unchanged tree, it carries an earlier green run in place of a new one.
A merge-base tree is exactly such a tree.
The study's own method passed `--no-carry` (`docs/research/test-git-call-sources.md`, Method).
D7 asks for "uncached" runs but names no flag that makes them so.
The `measured` time then detects a skipped run but cannot prevent one.
Every lens and the handler raised this.

### [MEDIUM] A catch-up mixes another landing's saving into the part's fall

**Location:** `_lym/discussion/decision-record.md` D7 and Open risks.

**Issue:** The before run is on the part's original merge base and the after run on its final tree.
If the part's branch catches up onto a parent that now holds `git-lookups-in-process`, that task's saving lands inside the measured fall.
The Open risks line relies on the before run to keep the fall the part's own, and in this case it does not.

### [MEDIUM] D7's allowance to miss a target is unbounded

**Location:** `_lym/discussion/decision-record.md` D7 and its criterion.

**Issue:** The focus asks what bounds the allowance to miss a target by naming tests.
Nothing does: a package meets the criterion by naming its per-test tests and their git calls, whatever its measured fall.
That holds even when the package does not fall at all.
The escape hatch carries no stated bound, so the per-package targets do not bind.

### [LOW] The push-refspec Constraint fact has no observed result or pin

**Location:** `_lym/discussion/decision-record.md` Constraints, the fourth bullet.

**Issue:** The fact rests on git's behaviour but cites only `pattern/PATTERN-single-repo-hub.md` and `internal/hubforge/template.go`.
The handler ran the experiment at `.scratch/pushrefspec/run.sh` under git 2.53.0.
With `remote.origin.push refs/heads/*:refs/lym/heads/*`, both `git push origin HEAD` and `git push --force origin HEAD` updated origin's `refs/heads/main`.
So the claim holds, but the record states no result or pin, and a later round would have to run the experiment again.

### [LOW] D2's slot-key claim is wrong for registrations

**Location:** `_lym/discussion/decision-record.md` D2, and the D1, D2 criterion.

**Issue:** `slotFor` keys template slots by `Registration.Key` (`internal/hubforge/template.go:139`).
The shape's name keys only the closed set's `shapeRegistrations` (`template.go:85-91`), which D2 leaves unchanged.
The package-chosen keys separate the one-repository and two-origin registrations, and `slotFor` refuses a shared key (`template.go:146-148`).
The mark plays no part in that separation.
So the criterion's "each copy gets its own template" checks existing behaviour.

### [LOW] D8's rationale does not hold for `internal/fabricengine`

**Location:** `_lym/discussion/decision-record.md` D8.

**Issue:** `addBroadPair` and `addBroadPairWith` in `internal/fabricengine/broadrig_test.go` already route the per-test pair adds through one `hubforge.AddPairWith` site.
`newBroadHub` routes the copies through one `hubforge.CopyHub` site.
Registrations' build functions and copy calls therefore add sites in this package and remove none.
The decision's fold into helpers still keeps the cap.
The helpers take `*testing.T`, while a build function gets a `testing.TB` (`template.go:81`).

### [LOW] D6 names the wrong filer and gives no reason for a fourth part

**Location:** `_lym/discussion/decision-record.md` D6.

**Issue:** The board files parts through a raddle run from a motif's stored record (`_bolt/_lym/specs/board/board-entry-types-spec.md`).
The record's own Auto-mode assumption says the parent files them.
A split into more than three parts needs, for each part past the third, a reason it cannot merge into another (`_bolt/_lym/specs/raddle/raddle-proposal-spec.md`, `parts_reason`).
D6's rationale gives no such reason.

## Rejected

- The walkthrough lens raised D6's filer as class `decision`. It is kept as F10 under class `consistency`, since the writer can fix the wording without the parent.
- The bound-breaker lens rated the D8 cap at MEDIUM and called it infeasible. The current count of 66 is unverified, and D8 already prescribes folding calls into helpers, so it is kept as LOW F9 on the rationale alone.
- The bound-breaker lens noted that a second-clone copy costs more than seven git processes. It is not raised on its own, because F2 questions whether D3 stays at all.

## Focus notes

Every focus entry was driven.
On D1 and D4, `boardkit.InstallReplay` is a once-only process-wide registration that `internal/pairteardown` and `internal/boardengine` tests install before they copy hubs.
A template built after it could reach replay code only on a rejected board push, and a fresh template's push meets none.
Today's `CopyHub` has the same exposure, so no finding is raised.
The two new tier1 criteria each cover a behaviour no existing test in `internal/hubforge/template_test.go` covers, so they fit the test-economy rule.
