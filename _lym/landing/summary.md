# Guard the shared account links around tented sessions

A registered Claude account links the shared entries of `~/.claude` (settings, plugins, `CLAUDE.md`) into its directory.
The agent policy lets a tented session write that directory, and a link cannot be made read-only.
The start guard therefore refused every tented start under a registered account.
lym now guards the links itself: a start whose shared links are intact is no longer refused for them.
tenter is unchanged.

- Before a tented start, each shared link must name its entry of `~/.claude`, else the start is refused.
  The entry is probed in place of the link, and any other writable or redirectable trusted path still refuses.
- After a tented session, each link it removed, replaced or retargeted is linked again.
  Each repair is logged and noticed, naming the session, the link and what stood there.

## Design decisions

- The Claude engine names a link for every shared entry `~/.claude` holds, whatever stands at it in the account.
  An account that keeps its own file or directory there, or lacks the link, is refused a tented start;
  the refusal names the register command.
- The repair runs when a run finalizes or relaunches its session, on the stop verb, on `lym reed remove`,
  and before a revival.
  A revival with tenting on also refuses while a link is still wrong.
- Opened sessions now record their links and tenting in their own record, so removing their strand repairs them too.
- The notice is mailed to the orch through the runner's notifier.
  A runner without one uses a process-wide notifier that the root pre-run installs (`internal/orchcli/linknotifier.go`).
  That one signs as `TENTER` where creel accepts it.
- A host session started on the same account while a tented one has a link replaced is not guarded.
  This window is accepted.

## To check

- **The repair deletes.** `repairGuardedLink` (`internal/shuttleengine/accountlinks.go`) removes whatever stands at a
  wrong link, recursively for a directory, including anything a host process put there during the tented session.
- **An account's own file at a shared link.**
  Check that refusing the tented start, named by `accountGuardedLinks` in `claudeengine/accountregistry.go`,
  is right for an account that keeps its own `settings.json` or `CLAUDE.md`.
- **Early returns from `finalize`** (`internal/shuttleengine/wait.go`): the repair is deferred, so a gate evaluation or
  fork audit error still runs it.
- **Opened and revived sessions** (`open.go`, `tenter.go`): an opened session is repaired only when its strand is
  removed by the stop verb or `lym reed remove`, or revived, not when its process merely exits.
- **Repair while a kept session is alive** (`wait.go`): with `KeepPane`, a non-Done outcome that keeps the pane, or a
  failed strand removal, the session can replace a link again after the repair.
  The next repair comes only from the stop verb, `lym reed remove`, a relaunch or a revival.
- **Notices from runners without a notifier** (`accountlinks.go`, `linknotifier.go`): no test drives the mail route.
- No real tented session on a registered account was run against this change.

## Merge danger

**Door:** one-way
**Blast radius:** shuttle

The door is one-way because a repair deletes what stood at a link and sends mail, and a revert restores neither.
