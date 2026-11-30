---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/sheddriver/drive.go#handOverOnNewerBoardCopy
    summary: handOverOnNewerBoardCopy reads the on-disk build, compares it with the running build and checks handedOver before holdPause, so after a long pause the hand-over records a stale on-disk label; the hold on this path has no test row
    fix: "In handOverOnNewerBoardCopy, move the `if err := d.holdPause(ctx); err != nil { return true, err }` block up to directly after the `!errors.As(judgeErr, &newer) || seam == nil` check, before `seam.OnDiskBuild()`, matching handOver, which holds before it reads. Then add a TestGoDriver_Settle row: the awaiting review escalation with `statuses: []shedengine.Status{reviewAwaitingStatus}`, `escalation: true`, `arbiterErr: newerCopy` and a pauseCovered answer that covers the Pause read made after the judge call, wanting calls `step`, `arbiter:`, `hold`, `release`, `spawn:` + wiredExecutable. Unverified: the order in which the fixture consumes pauseCovered answers across the hold in arbitrate and the hold in the new path; read the Pause and PauseHold closures in TestGoDriver_Settle to pick the slice, such as []bool{false, true}."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/drive_test.go#TestGoDriver_Settle
    summary: no row covers handOverTo restoring the untracked class when AppendSettleRecord fails, the path that keeps a review or budget escalation class and counts the hand-back as a halt
    fix: "Add a TestGoDriver_Settle row for the arbiter's newer-copy refusal at the awaiting review escalation where the settle record append fails while reads succeed, for example by seeding one settle record and making the settle file read-only through permkit.Chmod(t, settlePath, 0o444) before the drive. Want a hand-back (wantHandBack, ExitHandBack, no release or spawn call), wantHaltClass stopclass.ClassReviewEscalation and wantHaltsAtRow 1. Unverified: whether the fixture exposes a hook to chmod the settle file after seeding it, whether any settle append before the judge call in this row would fail first, and that permkit.Chmod is admitted in a tier0 file; read the row setup in TestGoDriver_Settle and internal/testkit/permkit/permkit.go."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/drive_test.go#TestGoDriver_Settle
    summary: no row covers the hand-back when the settle records cannot be read on the newer-copy path, a bound the change description lists
    fix: "Add a TestGoDriver_Settle row in which the arbiter seam's Judge makes the settle records unreadable (for example permkit.Chmod(t, settlePath, 0o000)) and then returns newerCopy, so facts read the records before the call and handOverOnNewerBoardCopy fails to read them after it. Want a hand-back with no release or spawn call. Unverified: whether the fixture's Judge closure can reach the settle path and the test's t; the facts read before the judge call rules out making the file unreadable at seed time."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/sheddriver/drive.go#handOverOnNewerBoardCopy
    summary: the handOverOnNewerBoardCopy doc comment and the sheddriver package doc list the newer-copy hand-back cases but omit unreadable settle records, which the code also hands back on
    fix: "In the handOverOnNewerBoardCopy doc comment, add the sentence `It is also false when the settle records cannot be read.` after the on-disk build sentence. In internal/sheddriver/doc.go's newer-board-copy paragraph, add `It also hands back when the settle records cannot be read.` after the sentence about the on-disk build."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/sheddriver/drive.go#handOverTo
    summary: the handOverTo doc says it first retracks the stop under untracked, but the code retracks under untracked only when the hand-over record cannot be appended
    fix: "In the handOverTo doc comment, replace the two lines `A hand-over that cannot be recorded hands back.` and `It first retracks the stop under untracked, the class the stop holds when not handed over.` with `A hand-over that cannot be recorded retracks the stop under untracked, the class the stop holds when not handed over, and hands back.`"
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedarbiter/call_test.go#TestCall_SpawnPath
    summary: the amendment-target row lost its assertion that the target is read at the spawn rather than when the call is built, with no Loosened-Check trailer; render-first removes only the ordering against the attempt record, and the read-at-spawn contract on Deps.AmendmentTarget still holds
    fix: "Give fakeWorktree in internal/shedarbiter/call_test.go a `snapshots int` field that its seam's Snapshot closure increments. In the row `the amendment target is named in the prompt`, set `f.worktree = &fakeWorktree{}` and make `f.amendmentTarget` return AbsentPath while `f.worktree.snapshots == 0` and `Plan-Burler-Review` after, keeping wantPromptHas. settleFresh reads the snapshot before the render and NewCall reads none, so the row fails if the target is read when the call is built. Unverified: that the row still fails once the read moves into NewCall; break it by hand once to confirm."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:52
    summary: the blast radius names sheddriver alone, but the diff also changes the arbiter call in shedarbiter, whose render-first order can break the arbiter spawn
    fix: "Change the line to `**Blast radius:** shed`, one word covering both changed packages, internal/sheddriver and internal/shedarbiter."
---

### [LOW] The newer-copy hand-over reads the on-disk build before it holds the pause

**Location:** `internal/sheddriver/drive.go:557-593`

**Issue:** `handOverOnNewerBoardCopy` reads `OnDiskBuild`, compares it with the running build and checks `handedOver`, and only then calls `holdPause`.
A pause can last a long time.
If the on-disk lym changes during it, the hand-over record names the old label, while `SpawnSuccessor` starts whatever `seam.Executable` now holds.
`handOver` holds first and reads after (`drive.go:530-536`).
The successor's running-build check still bounds D3, so the cost is at most one wasted hand-over and a mislabelled record.
No row drives the hold on this path.

### [LOW] No row covers the class restore on a failed hand-over record

**Location:** `internal/sheddriver/drive_test.go`, `TestGoDriver_Settle`

**Issue:** `handOverOnNewerBoardCopy` sets `untracked` to the class the stop record holds open (`drive.go:586-590`).
`handOverTo` restores it when `AppendSettleRecord` fails (`drive.go:607-609`).
That keeps a review escalation counted as a halt, and no row exercises it.
The code reads correct, so this is lowered from the lens's MEDIUM to LOW.

### [LOW] No row covers unreadable settle records on the newer-copy path

**Location:** `internal/sheddriver/drive_test.go`, `TestGoDriver_Settle`

**Issue:** `drive.go:573-577` hands back when `ReadSettleRecords` fails.
The change description lists this as a bound (`_lym/landing/summary.md:21`), and no row reaches it.

### [LOW] Docs omit the unreadable settle records hand-back

**Location:** `internal/sheddriver/drive.go:544-556`; `internal/sheddriver/doc.go:75-81`

**Issue:** Both texts list the cases where a newer-copy refusal hands back.
Neither names unreadable settle records, which the code hands back on.

### [LOW] The handOverTo doc misstates when it retracks the stop

**Location:** `internal/sheddriver/drive.go:595-602`

**Issue:** The doc reads "It first retracks the stop under untracked".
The code calls `trackStop(stop, untracked)` only inside the failed-append branch (`drive.go:607-608`).

### [LOW] The amendment-target row no longer pins the read at the spawn

**Location:** `internal/shedarbiter/call_test.go`, `TestCall_SpawnPath`

**Issue:** At the review base, the row's target answered only once the attempt record existed (`git show 710f6612d:internal/shedarbiter/call_test.go:405-418`).
That pinned two things: the read happens inside the spawn, not in `NewCall`, and it happens after the record.
D2 removes the second on purpose.
The first still holds (`call.go:65`, "read per spawn"), but the new row returns a constant, so it no longer checks either.
No commit in the range carries a `Loosened-Check:` trailer.

### [LOW] The blast radius leaves out shedarbiter

**Location:** `_lym/landing/summary.md:52`

**Issue:** The blast radius names `sheddriver`, but the diff also reorders `shedarbiter.Call.settleFresh`.
The door call `two-way` stands: the diff changes no record format, config meaning or outward push.

## Rejected

- No recheck after the hold in `handOverOnNewerBoardCopy` (code-correctness F2): rejected. Every other judge-error branch in `tackle` and `arbitrate` also hands back with no recheck after the call. The successor steps from the status it reads, so a moved run is decided afresh there.

## Focus notes

Each focus entry was reached:

- **Error type:** reachable by `errors.As` through every render path, the fragment stencils included. Every hop wraps with `%w`, and there is no process or string boundary.
- **Successors:**
  - An arbiter refusal at an escalation leaves no attempt, so the successor steps and re-arbitrates.
  - After a tackler escalate, the tackler attempt stays open, since a hand-over is no hand-back for `attemptClosed`. The successor resumes it and reaches the arbiter with the case brief.
  - A tackler refusal at a blocked stop leaves no attempt, so the successor spawns afresh.
- **Hold order:** see F1.
- **Stop tracking:** correct for both tracked and untracked stops; coverage is in F2.
- **D3 bounds:** a successor on the same build hands back through the running-build check. Coverage gaps are in F1 and F3.
- **Render inputs:** nothing reads the attempt record or directory.
- **Amendment row:** see F6.
- **Claims:**
  - The Root-Cause trailers match the code.
  - The doc gaps are F4 and F5.
  - The door holds; the blast radius is F7.

Tier0 `lym gate test ./internal/sheddriver ./internal/shedarbiter` passed (513 passed, 0 failed).
