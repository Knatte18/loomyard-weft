# Print a launch's cached status line without starting lym

Claude Code runs a session's status line command on every status line event and at its refresh interval.
Every session lym launches set that command to `lym claude statusline`, so each refresh of each session started a lym process.
One call ran about 40 to 48 ms of wall time, measured over 20 calls of the current binary.
Most of that is process start, the root pre-run and the verb's own setup, not the usage write.

## What changes

- **Cached status line.**
  The status line command a launch sets now first reads that launch's cached line, `statusline/<launch>` in the machine-wide Claude account directory.
  The file holds the Unix second the line falls due, then the line.
  While the line stands, the command reads the payload on standard input to its end and prints the cached line using shell builtins.
  The only process it starts is `date`.
  Once the line falls due, or when the file is missing or unreadable, it `exec`s `lym claude statusline` as before, with the payload still unread on standard input.
- **Cache writer.**
  `RecordStatusLine` writes the cache after it stamps the launch in the session ledger, atomically, standing `statusLineCacheSpan` from now.
  That span is half the sample spacing, so a quiet session's refresh-interval run always finds the line due and still samples the account each minute.
  A call naming no launch, or on `default`, writes no cache, and its sessions run lym on every refresh as before.
- **Pruning.**
  When the ledger prunes a launch's entry, it also removes that launch's cached line.
- **Cheaper verb.**
  `lym claude statusline` now carries the stencil seed skip, since it reads no stencils.
  It also resolves the working directory once instead of twice, since each resolve scans `/proc` through the area guard.
- **Farm test poll.**
  `waitFarmStatus` in the gate farm integration tests ran `lym gate status` every 10 ms for up to 30 s.
  This loop accounted for the short-lived `lym gate status` processes seen alongside the status line ones, since no production loop runs that verb.
  It now polls every 250 ms.

## Design decisions

- The throttle lives in the shell command rather than in a leaner lym path.
  Starting the lym binary costs about 16 ms per call even for `--help`, before any work, so no change inside lym gets a refresh close to free.
- The command uses only POSIX shell and `date`, since Claude Code runs status line commands through its hook shell runner.
  It drains the payload before printing, so the command never exits while Claude Code still writes to its standard input.
- The cache path is derived from the launch id and the machine-wide directory both at launch and in the verb, so the command takes no new flag.
  If the two ever resolved different directories, the command would find no cache and run lym on every refresh, which is the old behaviour.
- The status line shows no run state, only the account and its usage windows, so no part of it was switched to read run state from other records.

## Tests

- `TestStatusLineCommand_PrintsTheCachedLineUntilItFallsDue` (new) runs the built command under `sh` against a lym stand-in.
  A standing cache prints the cached line alone.
  A due, missing or unreadable cache runs lym with the payload.
- `TestClaude_RecordStatusLineStampsTheLedger` now also pins the written cache, its due time and its line, and that pruning a launch removes its cache while a live launch's stays.
- The launch test of the status line settings pins the full cached command.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
