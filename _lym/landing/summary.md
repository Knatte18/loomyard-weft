# Name the stopping failure in the Code-Burler-Fix halt reason

When `Code-Burler-Fix` halted on a terminal gate failure after the gate had merged the parent branch,
the halt reason held only the note about that merge and the log path.
It asked the reader to settle a failure it never named, and the log is deleted with the worktree.

`terminalGateStop` kept only the first paragraph of the gate's reason.
It now keeps every paragraph ahead of the `Full log:` line, on one line, so the failure and its way forward follow the merge note.
The same text goes into the reason the fixer report is archived under.

A budget stop behind a merge note is also recognized as a budget stop again:
when the fixer report passes its check, the round is kept and a resume hands the finished fix to judgment,
where before it archived the report and ran the fixer again.

The failure lines and log tail that follow the `Full log:` line stay out of the halt reason.

Closes #550
Closes #551

## Merge danger

**Door:** two-way
**Blast radius:** shedadapters
