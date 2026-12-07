# Print a launch's cached status line without starting lym

Claude Code runs a session's status line command on every status line event and at its refresh interval.
Every session lym launches set that command to `lym claude statusline`, so each refresh of each session started a lym process.
A launch's status line now prints a cached line while that line stands, and runs lym only once it falls due.

## What changes

- **Cached status line.**
  The command a launch sets first reads `statusline/<launch>` in the machine-wide Claude account directory.
  The file holds the Unix second the line falls due, then the line.
  While the line stands, the command reads the payload on standard input to its end and prints the line.
  The only process it starts besides the shell is `date`.
  Once the line falls due, or when the file is missing or unreadable, it `exec`s `lym claude statusline` with the payload still unread.
- **Cache writer.**
  `RecordStatusLine` writes the cache atomically after it stamps the launch in the session ledger.
  A failed write is logged and the line is still returned.
  A call naming no launch, or on `default`, writes no cache.
- **Pruning.**
  When the ledger prunes a launch's entry, it removes that launch's cached line.
  Each stamp also removes any file in the cache directory older than the pruning age.
- **The verb.**
  `lym claude statusline` skips the stencil seed pass, since it reads no stencils, and resolves the working directory once instead of twice.
- **Farm test poll.**
  `waitFarmStatus` in the gate farm integration tests ran `lym gate status` every 10 ms for up to 30 s.
  It now polls every 250 ms.
  This wait is the only loop in the repository that polls `lym gate status`.

## Design decisions

- The throttle lives in the shell command, since a leaner path inside lym would still start a process on every refresh.
- The cache stands for `statusLineCacheSpan`, half the sample spacing.
  A quiet session's refresh-interval run therefore finds the line due and still samples the account each minute.
- A status line event inside that span records nothing, so a launch's usage reading can be up to about half a minute older than before.
- The command uses POSIX shell and `date`.
  It drains the payload before printing, so it does not exit while Claude Code still writes to its standard input.
- The launch and the verb each derive the cache path from the machine-wide directory and the launch id, so the command takes no new flag.
  If the two resolved different directories, the command would find no cache and run lym on every refresh.
- The status line shows only the account and its usage windows, no run state.

## To check by hand

- `pattern/PATTERN-lym-files.md`, section `Machine-wide state`: check that it lists the status line cache,
  and that its statements about JSON records and their locks do not cover the cache's plain-text files.
- No timing is stated for the change.
  If the cost matters to the merge, time a refresh with a standing cache and a `lym claude statusline` call.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
