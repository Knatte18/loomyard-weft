---
verdict: BLOCKING
findings:
  - id: F8
    severity: BLOCKING
    class: design
    location: internal/landingshed/finalize.go:802
    summary: The round's fixes grew finalize.go to 1771 lines, past its file-length ratchet entry of 1756, which PATTERN-file-length forbids, and the change description still claims the file drops to 1756
    fix: "Bar: internal/landingshed/finalize.go at or under its ratchet entry in cmd/lym/filelength_test.go; it starts at 1771 lines against an entry of 1756, and the entry may only go down. Verified candidate: move `needsGitHubOnDisk` with its doc comment (internal/landingshed/finalize.go:802-848, 47 lines plus the blank line after it) into internal/landingshed/finalize_pr.go, which is package landingshed, holds the landing's pull request handling, already imports `beamsetting` and `pullrequest`, and stands at 657 lines. Drop any import finalize.go no longer uses after the move. That alone takes finalize.go to about 1723 lines. Then set the `internal/landingshed/finalize.go` entry in `fileLengthRatchet` in cmd/lym/filelength_test.go to the file's new line count exactly (the test refuses an entry above the count as well as below it). Last, in _lym/landing/summary.md, replace \"which drops from 1819 to 1756\" in the dirty-parent design bullet with the new count, and name the moved function there."
  - id: F9
    carries: F7
    severity: LOW
    class: decision
    location: internal/landingshed/finalize_preverify.go#preVerify
    summary: The entry asks the waiting run to merge the parent's head into a scratch tree, while the diff gates the task worktree the lock-free merge leaves, and no added entry records that choice
    fix: "Two choices for the parent. Accept the task worktree, recommended: the lock-free merge in `mergeUnlocked` already leaves it holding the parent's tip, the merge fixer works there, and nothing moves on the parent. Or build a separate scratch tree for the pre-verify's merge and gate, which the fixer's change would then have to reach."
prior:
  - id: F1
    status: resolved
    answer: "`runFixer` and `judgeFixerChange` call `landedWhilePreVerifying` before `keepOutOfBatches`; it sets `preVerifyOvertaken` and clears the landing failure record, `preVerify` returns again=true, and the next pass skips the merge and gate and lands through `landHeld`. The row `a failure of a run landed during the gate runs no fixer` pins it."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
    answer: "The row `a task head moved during the wait is gated under the lock` wants a verify under the lock; with the head comparison dropped from `checkGate` that verify would not run and the row fails. The comparison in `preVerifiedStands` only decides batch leading, and a run that wrongly lands alone is still gated by `checkGate`, so no ungated tree lands."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "`restartAs` in internal/farmserve/restart_linux.go re-execs the new binary with the server's own arguments minus SwappedFlag, so `-slots` crosses builds; the doc now says it never changes."
  - id: F6
    status: resolved
  - id: F7
    status: open
    answer: No added entry in the decision record settles the scratch tree choice, so the finding is carried as F9.
---

### [BLOCKING] finalize.go is past its file-length ratchet entry

**Location:** `internal/landingshed/finalize.go:802`

**Issue:** `wc -l` gives 1771 lines for internal/landingshed/finalize.go, and `fileLengthRatchet` in cmd/lym/filelength_test.go lists it at 1756.
At commit 342280e9d the file was exactly 1756 lines.
The round-1 fixes then added 18 lines and removed 3: the `preVerified` and `preVerifyOvertaken` fields, the Call doc and body lines, and the `landedWhilePreVerifying` calls in `runFixer` and `judgeFixerChange`.
`fileLengthFailures` reports a listed file over its entry ("past its ratchet entry of 1756"), so the file-length test fails.
PATTERN-file-length lets a listed file only shrink, so the entry cannot be raised.
The change description's design bullet still claims the entry drops from 1819 to 1756.
The site named is the move candidate, not where the lines were added.

### [LOW] The pre-verify gates the task worktree, not a scratch tree (carries F7)

**Location:** `internal/landingshed/finalize_preverify.go#preVerify`

**Issue:** The board entry's Idea asks for a scratch tree.
The diff gates the task worktree the lock-free merge left.
No `Added after Discussion` entry records that choice, so the ruling is still the parent's.

## Focus verdicts

- Pre-verify against a concurrent batch landing.
  A passing pre-verify on a run a batch landed keeps its pass.
  Under the lock, `actOnOutcome` sees the landed entry on the parent and lands it through `landHeld`, so nothing is gated or recorded wrongly.
  A failing pre-verify on such a run stops in `runFixer` at `landedWhilePreVerifying`: no fixer spawns, no attempt is charged, and the failure record is cleared.
  The next pass's `mergeUnlocked` finds the landed entry at the unchanged head, `joinQueue` keeps the landed outcome since `Join` keeps it at an unchanged head, `preVerifyTip` skips the gate, and `landHeld` records the entry's commit.
  A fixer turn spawned before any landing charges its attempt.
  `chargeTurn` writes the Baseline before the session starts, so a leader's `judgeMember` then leaves the run out through `holdsFixerChange`.
- Task head moved after the pass.
  `checkGate` skips only when the merge-in was up to date and the task head is the one the pre-verify gated, which is the same tree.
  The `movesHead` row fails if that head comparison is removed.
  No row reaches `preVerifiedStands`, since the fixture wires no `MemberDeps`.
  Its head comparison only decides batch leading, and `checkGate` still gates a moved head, so no ungated tree lands without it.
- `Call` and gather.
  A pass whose pre-verify stands skips `gatherBatch`.
  If the parent moves during the lock wait, `preVerifiedStands` fails, the run leads a batch without the gather wait, and it merges and gates as before.
  doc.go states this.
- Docs.
  The overview's Finalize paragraph, the package doc and the SlotsFlag comment match the code.
  The SlotsFlag claim holds because `restartAs` passes the server's own arguments, `-slots` included, to the new build.
  A start script's `-slots` reaches the probe mode through `serveOptions` too, so an older installed binary that refuses the flag fails its probe with the usage exit, and the script fetches the current server.

## Rejected

- In an incremental round a new finding must be BLOCKING, so these points stay below that bar and are not raised:
  - A pre-verify's `continue` runs the loop's `front = true`.
    A run whose pre-verify failed and was fixed therefore takes the lock at the front of the queue, ahead of runs that queued earlier, and skips the gather wait.
    The overview's "Unless that gate passed, it then waits" reads as if a run whose pre-verify failed still waits.
  - Race window: a leader's `landPrefix` can read `holdsFixerChange` as false just before the pre-verify's `chargeTurn` writes the Baseline, and then land the run.
    The fixer then works on a landed run and spends an attempt, and its commits land later as a second landing.
    The window is a few seconds and nothing lands ungated.
  - The change description calls the door `two-way`.
    A server started with `-slots` that updates to a build without the flag would fail its restart.
    A machine file holding `farm.slots` is refused by a build whose template lacks the key.
    The blast radius `landing` also leaves out the farm start.
  - No test renders the start script with a slot count above 0.
