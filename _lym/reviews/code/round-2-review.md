---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "freezeStartRefusedForEAGAIN maps tenter's exit 126 (runDirectly or the freeze role's exec) and its exit 125 only for the step `start the command in the cgroup`, each with the EAGAIN text, to an error wrapping syscall.EAGAIN, which proc.NoteSpawnAgain retries. This matches runFreeze, runDirectly and runFreezeCommand at the pinned tenter. Keeping a cgroup-create EAGAIN at 125 a *FreezeRefusedError is sound: that limit does not clear on retry."
  - id: F2
    status: resolved
    answer: "Under the verb the remote path sets GIT_TRACE to a second trace file and arms the stall timer through armOnceGitStarts only once that file is non-empty. git writes its first trace line as it runs the builtin, before any transport I/O, so the verb's holds no longer count against stallBound. The unfrozen path is unchanged."
  - id: F3
    status: open
    answer: "No entry added to the decision record settles it. The record's ruling arbiter-r1-1aebb4 accepts the gap, and the Bound line and the summary's bullet it keeps are present, so the carried finding asks only for the parent's record."
  - id: F4
    status: resolved
    answer: "The summary's Merge danger now reads `**Blast radius:** machine` and keeps `**Door:** two-way`."
  - id: F5
    status: resolved
    answer: "The orphaned or unsettled start and the held registration lock are now in the FreezeRefusedError doc, doc.go's Tented starts, the pattern background and the summary's Refusal bullet."
  - id: F6
    status: resolved
    answer: "The Merge danger prose now says the matching agent stays frozen until git has ended and the start is re-recorded and thawed, up to the remote deadline for a fetch or push."
  - id: F7
    status: resolved
    answer: "runAttempt's doc comment now states that under the verb a git ended by a signal returns 128 plus the signal's number, as exitStatusOf in tenter's freeze_linux.go reports it."
  - id: F8
    status: resolved
    answer: "doc.go and the pattern background now justify the three unfrozen spawns by their running no hook or repository program, with a key planted after the listing still met by the frozen git's check."
  - id: F9
    status: resolved
    answer: "The Repository programs Rule line now reads 'outside a tent, on Linux and outside a go test binary'."
findings:
  - id: F10
    carries: F3
    severity: MEDIUM
    class: decision
    location: internal/planglyph/delta.go
    summary: quarry's delta read spawns its own git in a task worktree, outside gitexec, so it runs unfrozen; the arbiter's ruling arbiter-r1-1aebb4 accepts the gap, but no entry added to the decision record settles it
    fix: "Two choices for the run's parent. Either accept the gap as the ruling arbiter-r1-1aebb4 already does, recorded as an added entry of the decision record that names this finding, and keep the Bound line in internal/gitexec/doc.go and the summary's bullet as they stand. Or build what is missing: route planglyph.Delta's git through gitexec, and so through the freeze verb. Unverified: whether quarry v0.6.0 offers an entry point that takes diff text, since quarry's gitsrc runs exec.Command(\"git\", ...) itself, per the comment at internal/planglyph/delta.go:21."
---

No new finding reaches this incremental round's bar: a BLOCKING defect on a changed hunk.
F3 is carried as F10, since no entry added to the decision record settles it.

### [MEDIUM] quarry's delta git runs unfrozen, settled only by a ruling

**Location:** internal/planglyph/delta.go
**Issue:** `planglyph.Delta` reaches git through quarry's own `exec.Command`, outside `gitexec`, so the freeze verb never holds it.
The ruling arbiter-r1-1aebb4 accepts the gap, and the code keeps the Bound line and the summary's bullet that the ruling names.
The round's rules resolve a held finding only through an entry added to the decision record, and none was added.

## Focus entries

- **EAGAIN retry under the verb.**
  At the pinned tenter, a git start the verb cannot make for EAGAIN ends three ways.
  `child.Start` of the freeze role fails, giving exit 125 with the line `start the command in the cgroup <dir>: fork/exec /proc/self/exe: resource temporarily unavailable; way forward: …`.
  `runDirectly`'s start fails, or the role's `syscall.Exec` fails, giving exit 126 through `programFailureStatus`.
  `freezeStartRefusedForEAGAIN` matches all three and no other 125.
  The returned error wraps `syscall.EAGAIN`, so `proc.IsSpawnAgain` sees it and `runSpawning` retries it, as doc.go's `# Start retry` says.
  The lym binary's own EAGAIN start stays the exec error, which is retried as before.
  Verdict: code and doc agree.
- **Stall bound under the verb.**
  The bound runs from the first one-second poll that finds the `GIT_TRACE` file non-empty.
  That is git's start plus at most one poll interval.
  The verb's holds and its cgroup setup no longer count, so a healthy fetch, push or ls-remote is judged stalled only as an unfrozen one is: no packet within the bound after git runs.
  doc.go's wording, "the 30 s run from git's own start", leaves out the poll's slack of up to a second; that is no defect.
  A git that ends before the first poll never arms the timer, which is correct.
  `stopArmed` is written in the goroutine and read after `<-finished`, so there is no race.
  Verdict: not a defect.
- **quarry's delta git.**
  The ruling accepts the gap, and doc.go's Bound line and the summary's bullet agree with it.
  No added entry records it, so F3 is carried as F10 for the parent.
- **The four descriptions.**
  The refusal causes, the three unfrozen spawns and their reason, the direct-run cases (`LYM_TENTED`, off Linux, a go test binary), the 128-plus-signal status, the 10 s hold timeout and the `machine` blast radius agree across freeze.go, doc.go, the pattern background and the summary, and with tenter's `runFreeze`, `holdTimeout` and `exitStatusOf`.
  The FreezeRefusedError list leaves out some verb-level refusals: an unresolvable directory, an unreadable registration file or lock, and an unreadable repository location.
  The list does not claim to be complete, and each such refusal still returns a `*FreezeRefusedError` carrying the verb's line.

## Observation outside this round's rules

This is not filed: it sits in `gitCommandLine` and `startRegistered`, which this round did not change, and the incremental rules allow a new finding only on a changed hunk.
It is recorded here so the run's parent can weigh it.

`gitCommandLine` skips the verb only when `tenting.Inside()` is true, and only a `Session` confinement sets `LYM_TENTED`.
The worktree-code confinement (`shuttleengine.codeRunConfinement`, used by card verify and drift steps) leaves `Session` unset.
Suppose an installed lym binary runs git inside such a tent while a `git_check` start is registered.
It would go through the verb and be refused at `lockRegistrations`, at `cgroup.Create`, or by the watcher's refusal of a peer in a start's cgroup.
The same applies when the tent hides the registration directory with EACCES, since `startRegistered` counts an unreadable directory as registered.
Unverified: whether any such tented command runs lym's git, and what the tent shows at `/run/user/<uid>/tenter`.
