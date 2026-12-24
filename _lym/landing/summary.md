# Refuse a draft on an entry whose run has started

Setting a task to `draft` with `lym board set-status` could answer `ok` while the task's run was being started.
The start read the entry's status once, then spent seconds pulling the board, and wrote its run status over the draft.
The run went on, although the caller had been told that the task was held back.

Now one of two things happens:

- **The draft comes first.**
  A fresh start claims its board entry with `starting · Worktree-Create` as it seeds its status, before it makes a worktree.
  The claim judges and writes the entry under one hold of the board's write lock.
  When it finds a draft task it writes nothing, and the start gives way with a refusal that names the release.
- **The claim comes first.**
  The entry then has a run status, and the board refuses to set it to `draft`.
  The refusal names `lym tender pause <slug> --hold "<reason>"` to hold the run and `lym batten cancel <slug>` to end it.
  It covers `set-status`, an upsert, a merge's `set_status` and an empty status, which reads as a draft.

## Design decisions

- The refusal judges writes made for a user.
  `Board.SetStatus` and `Board.SetRunStatus`, which the code calls itself, still write a draft over a run status, since a cancel and a teardown end a run that way.
- The refusal covers every entry with a run status, a beam project included.
  The claim gives way only to a draft task: a beam's cancel leaves its project a draft, and `lym beam create` starts it again from there.
- A failed claim now refuses the start.
  Before, a failed first status write only warned, and a run could go on with no status on the board.
- A start that gives way leaves its seed, as other refusals at that point do.
  The dobby reports it to the orch once, as it reports any refused start.
- The claim judges the local board.
  A draft that another machine sets while a run starts here is still settled by the replay between the two boards, which this change leaves alone.
- The functions that seed a fresh start move from `internal/battencli/arm.go` to `seedstatus.go`, since `arm.go` is over the length cap and may only shrink.

## Not run by hand

The race was not replayed against a live dobby.
The tests drive each side of it on its own: the start's hooks over a stubbed claim, and the board's claim and refusal over a real board file.

## Merge danger

**Door:** two-way
**Blast radius:** starts
