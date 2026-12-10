# Push every Bolt commit and describe root-driven beams from their driver

On a hub with an idle board and no run in flight, `_bolt` main stayed ahead of `origin/main` until a manual `lym board sync`, five times in one day.
The only commits left local were `hub events: append`, `lym: reconcile hub-wide config for build ...` and `lym: seed stencils (...)`.
The push summary named the board's entry `no pusher has tried it yet` and named no step.
Separately, a root-driven beam never got its change description rewritten after a member landed.

Closes #430
Closes #431

## Why the Bolt commits stayed local

The hub-event append and the hub-wide config reconcile already start the board's background pusher after they commit.
The pusher they started could not run.
Before `0db4cff39`, `awaitDue` could find an attempt's due time a moment past its own clock read, wait on it, and repeat without end.
A board pusher started on such a build spins in that wait while holding `.lym/pusher/board.lock`.
A deploy replaces the binary on disk, but that process keeps running the old build.
Every later start of the board's pusher, from a commit or from the prime dobby's tick, finds the lock held and exits,
so the board's push ledger entry stays owed with no attempt.

The stencil seed was the one Bolt commit with no pusher start at all.

## The change

- **A pusher exits once its lym binary is replaced.**
  `runpusher.Run` reads the binary through `selfexec.Watcher.Replaced` at each pass and at the end of each wait in `awaitDue` and `awaitMark`.
  Once two reads in a row find the binary changed, it returns with nothing more pushed and no reason written to the push ledger.
  The next commit, or the next tick of the prime dobby, then starts a pusher of the new build.
  `Deps.Replaced` is the seam; `NewDeps` fills it, and a nil seam never reads as replaced.
  The `lym loom pusher` help text, `runpusher`'s package doc and `PATTERN-pair-remote.md` state the exit.
- **The stencil seed starts the board's pusher.**
  `seedStencilsAt` takes the pusher start as a parameter and calls it with the Bolt checkout once its write committed.
  The root pre-run passes `boardengine.SpawnSync`, the start the board writes, the event append and the reconcile use.
  A pass with nothing due starts none, and a pusher that fails to start is logged and fails no command.
- **The board's owed line names its way forward.**
  When no pusher has tried the board's push, `owedLine` adds ``(way forward: `lym board sync` from the prime worktree)``.
  `beamcli` fills the step text into `PushSummaryDeps.BoardSync` from `fabriccore.PushStep` for a Bolt record,
  the same text the board's failed-push records give, so `dobbyengine` imports no fabric package.
- **The dobby that drives a root-driven beam rewrites the beam's description.**
  `Deps.DrivenDescribe` returns a driven beam's rewrite seams, its pull request read and its drafts directory.
  The landing count records each landing into a beam `Deps.DrivenBeams` lists under that beam in `State.DrivenDescribes`.
  While that list does not read, the count takes no fresh landing, so a later tick counts it once the list reads.
  The describe step runs every beam through one path, the dobby's own beam and each driven beam with a record,
  so spawn, settle, record, timeout and the lines to the orch behave the same for both.
  A beam no longer driven has its record dropped.
  `beamcli` wires the seams for every dobby: the describer runs in the beam's worktree on the beam's config,
  and writes its drafts in the beam's `.lym/beam/describe/`.

## Design decisions

- The replaced-binary exit writes no declined reason.
  A reason would make the push summary count the target as one lym does not retry,
  while the next start, at most one dobby tick away, retries it.
- The binary is read only between attempts, never during a push, so an attempt in flight finishes on the old build.
- No pusher is ended from outside.
  A pusher that never reads its binary, such as one of an older build, still has to be ended once by hand.
  Pushers of this build and later exit once their binary is replaced.
- The 09:50 board sync on the quarry hub did not push a stale tip.
  The quarry hub's `_bolt` reflogs (`git reflog show --date=iso origin/main` and `main` there) show `origin/main` set by push at 09:54:43 to `b7de66b`, the local tip of 09:54:27.
  The commit origin then lacked, `359acaf`, is a `hub events: append` made at 09:56:31, after the sync.
  It stayed local for the stuck-pusher reason above, and `b7de66b` is in origin's later history.
- Beam-Await's notices already name the start of the worktree that drives a root-driven beam.
  `landingDobbyStartCommand` names it in every notice that names a start, since `8c8c73e47`.
  Only the doc comment of `refuse`, which still named `lym beam start`, changed.
- `dobbydeps.go` stays at its file-length cap.
  The driven describer is built in `dobbyagents.go`, and `RunParent` is now set for every dobby,
  since the prime's dobby drives root-driven beams too.
  The own-beam rewrite still requires a beam's dobby.

## Tests

- `TestRun/AReplacedBinaryEndsThePusherAtTheEndOfItsWait`: an owed push, then a replaced binary at the end of the retry wait.
  One push, one 120-second wait, the entry kept owed with its last failure and no declined reason.
- `TestStencilSeeding_HubScenario`: the first seed starts the board's pusher once, with the Bolt checkout,
  and a pass with nothing due starts none.
- `TestPushSummary/OneSummaryPerOwedPeriodThenOneAllClear`: the board's no-pusher line names the board sync,
  and a records branch with no attempt names none.
- `TestDescribeStep`: a member landing into a root-driven beam the prime dobby drives starts no agent while the driven beams are unreadable.
  Once they read, it starts that beam's describer with its drafts directory, and the draft is recorded through that beam's seams.
  A landing kept while the beam's landing record is unreadable is dropped once the beam is no longer driven.
  The row for a landing into a beam the dobby neither owns nor drives is renamed `IntoAnotherBeam`.

## To check by hand

- After deploying, end the board pushers that still run an older build.
  They never read their binary and keep holding the board's pusher lock.
  `ps -eo pid,lstart,args | grep "loom pusher .*--board"` lists them; a process whose `/proc/<pid>/exe` reads `(deleted)` runs a replaced build.
  Once one ends, the next dobby tick starts the board's pusher and the owed Bolt commits go out.
- On a hub with a root-driven beam and a recorded pull request, land a member.
  Confirm the driving dobby's log shows `description rewrite started after <member>` and the beam's pull request body is rewritten.
- Confirm `internal/dobbyengine/pushsummary.go` imports neither `fabriccore` nor `fabriclayout`,
  and that the import allowlist in `internal/dobbyengine/seam_enforcement_test.go` matches `main`.

## Merge danger

**Door:** one-way
**Blast radius:** pushers

The door is one-way because the change acts outward:
the stencil seed now pushes Bolt commits to origin, and the driving dobby rewrites a root-driven beam's pull request body on GitHub.
A revert undoes neither.
The new `State.DrivenDescribes` field is `omitempty`, so an older build ignores it.

The blast radius is the pushers: the replaced-binary exit in `pushUntilLevel`, `awaitMark` and `awaitDue` applies to every pusher,
the board's, the prime's, the landing target's and every pair's, and an exit that fires wrongly leaves commits unpushed.
The seed pass that starts the board's pusher runs before every lym command.
The dobby is touched too: the landing count and describe step changed in every dobby, the prime's included.
