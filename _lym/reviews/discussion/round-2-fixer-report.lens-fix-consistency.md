```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixer's changes agree with the sibling decisions, criteria and cross-references they touch (fix-consistency lens).

- **MEDIUM**, D3's `lym area stop` bullet ("first the host lym processes … those no record names … through `runproc.EndProcess` … It then lists the area's scopes …"), which contradicts D6's attach guarantee.
  The new host-process sweep also matches the operator's waiting host-side `lym reed attach` of the area hub.
  Its `/proc/<pid>/exe` is the installed `lym`, and its cwd lies under the hub root: D7 makes it refuse a cwd that is not a worktree directly under the hub root, and D13's attach `fchdir`s into the worktree.
  The stop now ends that process before it stops the area's scopes, so the host shell gets its terminal back while the attach scope's tmux client still holds it.
  That breaks D6: "`lym reed attach` waits on the client's process … and answers the waiting attach, which only then exits, so no process of the scope holds the terminal when a host process gets it back."
  The old stop text signalled only record-named processes, so it did not reach the attach.
  To fix it, leave the area's waiting attach processes out of the host-process sweep, or stop the attach scopes before ending host lym processes.

Nothing else in the change set disagrees with its surroundings.
I checked:
- D11's environment wording.
- The Constraint on `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR`.
- D6's "as `lym area stop` stops the area's scopes".
- Criterion 633's record-outside-hub clause.
- D8's fdinfo wording.
- The PATTERN changes line for `EndProcess`.
- The Open risks entry against Scope Out.
- D16's non-claim list against the D2 Bound.

No further tool calls made.
