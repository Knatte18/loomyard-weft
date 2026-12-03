---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: LOW
    class: scope
    location: internal/runpusher/parent.go:394
    summary: The run pusher's reset still loses a landing made between ResetParentToOrigin's own tip read and git reset --keep, since neither payOwedSteps nor the seam holds the lock landings take; the change description says so itself
    fix: "In internal/runpusher/parentseams.go, make the ResetToOrigin seam (and the head read in the AheadByOnly seam, so both sit inside one hold) run under the parent lock a landing holds on that parent branch, internal/parentlock's Store as internal/loomcli/landingdeps.go builds it from parentlock.Dir(fabriclayout.BoltDir(hubPath)), so no landing can move the branch between the head check in fabricengine.ResetParentToOrigin and its ResetKeep. Then drop the sentence in _lym/landing/summary.md that a landing made in that window would still be lost. Unverified: that the pusher may take parentlock's lock without deadlocking a landing that waits on the pusher, and the exact acquire call on parentlock.Store; read internal/parentlock and the landing's acquire site in internal/loomcli/landingdeps.go before wiring it. If the lock cannot be taken there, the alternative is to leave the code and state in the change description why the window cannot be closed."
  - id: F2
    carries: F8
    severity: MEDIUM
    class: scope
    location: "_lym/landing/summary.md#One repository handle per run listing"
    summary: The entry asks for CPU-seconds and git process count before and after one run listing; the table still gives no git process count for either side
    fix: "Take the git process count for each of the six lym beam status -vv calls the added decision allows (installed binary for the before calls, a build of the task branch's HEAD for the after calls, built and removed as the decision states), for example with strace -f -e trace=execve -c or by counting the logger's spawn records, and add a Git processes column to the table in the change description's One repository handle per run listing section. Unverified: that the fixer's session may run the installed binary and a build of the branch; if it may not, the count cannot be taken by the fixer and the section must say that no git process count was taken and why."
  - id: F3
    carries: F11
    severity: LOW
    class: design
    location: internal/fabricengine/remove.go:487
    summary: A checked-out colleague branch whose last segment equals the slug, such as knut/<slug>, still reads as the pair's own through SlugOfBranch, so the removal hands its origin delete over and leaves the slug's real own branches behind
    fix: "In inspectPair in internal/fabricengine/remove.go, replace the test slugOfBranch(t.cfg, warpBranch) == slug with one that treats warpBranch as the pair's own only when slices.Contains(pairBranchNames(t.cfg, slug), warpBranch), or, for a pair made under another machine's prefix, when no branch of pairBranchNames(t.cfg, slug) exists locally (firstLocalPairName returns empty); otherwise take the own-branch path that follows. Add one TestRemove_ArchivesTheRecordsTipAndTearsThePairDown subtest beside AfterACheckoutOfAColleaguesBranch with the colleague branch named \"knut/\" + slug, asserting the slug's own branches are gone and the colleague's branch stands on origin. Unverified: that a pair made under an earlier prefix of this machine, with no current-prefix branch left, still reads as its own under the new test; read fabricengine's pair-prefix tests before changing it."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: open
  - id: F12
    status: resolved
  - id: F13
    status: resolved
---

### [LOW] The run pusher's reset keeps a window in which a landing is lost

**Location:** internal/runpusher/parent.go:394

**Issue:** `payOwedSteps` now reads the parent's head before `AheadByOnly`, and `fabricengine.ResetParentToOrigin` refuses a branch found at another tip.
That closes the window between the judgement and the reset call.
Inside `ResetParentToOrigin` the tip is read with `CurrentSHA` and then moved with `ResetKeep(upstream)`; nothing stops a landing from committing between the two.
Landings run under `internal/parentlock`'s lock, and no code in `internal/runpusher` takes it.
The entry asks the resetting step to keep commits it did not make; the change description itself states that such a landing would still be lost.
Carried from round 1's F6 at a lower severity, since the window is now the span of two git calls.

### [MEDIUM] No git process count in the before-and-after figures

**Location:** _lym/landing/summary.md#One repository handle per run listing

**Issue:** The entry asks for CPU-seconds and git process count, as `docs/research/hub-services-cpu-profile.md` took them.
The table gives CPU, wall time, RSS and load, and no git process count.
The parent ruled this in scope, so it is carried as fixer work.

### [LOW] A colleague branch named after the slug still reads as the pair's own

**Location:** internal/fabricengine/remove.go:487

**Issue:** `inspectPair` takes the own-branch path only when `slugOfBranch(t.cfg, warpBranch) != slug`.
`fabriccore.SlugOfBranch` trims any branch through its last `/`, so after `lym fabric checkout knut/<slug>` the colleague's branch reads as the pair's own.
The removal then sets `DeleteTaskOnOrigin` for the colleague's branch, kept only while unlanded, and leaves `<prefix><slug>` and its records branch behind, which is the reported bug under that naming.
The parent ruled this in scope; the code is unchanged since round 1.

## Rejected

- Own archive tag absent from the result: `RemovalResult` skips every own-branch tag outcome, and `removePair` reads `LocalTag` and `OriginTag` from the main teardown alone, so the own records tip's archive or set-aside tag is named in no envelope key or `pairteardown` report.
  It is a MEDIUM reporting gap at most, and an incremental round raises new findings only at BLOCKING.
- Held records commit on the own records branch: `ownTaggedTip` and the follow-up job ignore `RecordsHold`, which the main tag honours through `HeldTip`.
  That matters only when the held commit sits on the slug's own records branch after a checkout; not BLOCKING, so not raised.
- `readParentAhead` coverage: a slug filter that also counted the pair's own landing would leave the parent alone in `HandsOverTheUnpushedTipsUnderOwnerTagsAndResetsTheParent`, which asserts the reset, so that test catches it.
  An empty or inverted range would fail `LeavesTheParentHoldingAnotherRunsLandingThePairMergedIn`.
  `AFailedOwnTagEndsBeforeAnyRemoval` pins a failed own records tag, and `ARefusedOwnCodeBranchIsKeptWithItsReason` pins the own code delete's gate fields through `wantAction`.
- Removal positions: a failed own tag ends the list before any worktree removal; a failed own records delete ends its list, and `removalOwnBranches` answers the untried own code delete next; a refused own code delete is reported in `OwnBranchKeptReason` and the hand-over follows.
  A follow-up job runs only once the main job's steps ended without a failure, and a re-run then finds the slug's own branches on origin by name.
- Envelope and documentation: `removeFields`, the remove help text, `internal/fabriccli/doc.go` and `docs/overview.md` name the same three keys `RemoveResult` carries, and the change description's account matches them.
