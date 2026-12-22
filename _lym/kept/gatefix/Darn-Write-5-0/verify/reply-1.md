Blocked: nothing fixed. The report lists no code or test failure.

**Left: `darn-guards` could not run.**
The call needs the farm host, and no farm is connected (peer `septim`).
`lym gate test --gate darn-guards` failed this way twice.
`lym gate farm start` then failed: `ssh: connect to host 100.106.191.82 port 2222: Connection timed out`.

To clear it: check that the farm machine is on, approves this machine as a peer and has run `lym peer start`,
then run the gate again.

`lym gate test --gate darn-write` was not run: the report puts it after the guard run.
No source was changed, nothing was committed, and the worktree is clean.
