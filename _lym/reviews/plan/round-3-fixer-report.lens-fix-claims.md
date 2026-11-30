```yaml
lens: fix-claims
outcome: reported
```

I checked the fix's new claims in cards 7, 9 and 12 against the code at HEAD. One sentence overclaims and one claim has a gap.

1. **MEDIUM.** Card 9, drain paragraph: "The listener sends its client the drain as a refusal and ends its read of that client, so `runRelay.start`'s tree function returns".
   - **Summary:** The tree function does not return when the farm has stopped reading. The next sentence admits this for the cancel's send but not for the tree function.
   - **Evidence:** The tree function writes through `farmwire.NewRunWriter` into `Conn.Send`. `Conn.write` holds the `sending` mutex across `c.conn.Write` and sets no write deadline (`internal/farmwire/conn.go:152-168`). A farm that keeps sending heartbeats never trips the silence bound, because that bound applies to reads only (`internal/farmwire/heartbeat.go:47-65`). So a tree function blocked in `Send` stays blocked after the listener ends its read of the client. The drain bound still holds, since the drain counts the run as not started and the process exits. Only the "so … returns" claim is unconditional where it should not be.

2. **LOW.** Card 9: "`runFarmListen` sets [`DrainFiles`] to the hub's gate config files, `gateslot.ConfigFiles` over `configDirs`".
   - **Summary:** `ConfigFiles` lists the machine-layer file only if it exists when called. A machine file created after the listener starts is never watched, and its change is seen only on the 1–8 s timer.
   - **Evidence:** `internal/gateslot/config.go:225-227` returns the machine file only when `os.Stat(machineFile)` succeeds. The fix also says `drainWhen` watches "each such file's directory", so an absent file's directory is never watched.

The other claims hold:
- `farmwire.Send` sets no write deadline (`conn.go:143-169`).
- `fswatch.Watch` filters by base name over a watched directory and reports create, write and rename (`internal/fswatch/fswatch.go:36-120`), so a file written in place and one replaced by a rename both produce an event.
- `farmTokenPath` exists in `gatecli` (`internal/gatecli/farm.go:197`).
- `gateslot.ConfigFiles` is exported and takes `configengine.Dirs` (`config.go:221`).
- The farmlisten `hub` holds `opts Options` (`internal/farmlisten/accept.go:23-30`), so `drainWhen` can read `DrainFiles`.
- Card 11 counts the caller's deadline from the tree function's return, and card 12 releases the lease after a no-verdict result. Both match the new "caller's deadline from that end" bound.

Tool calls:
- One grep of `gateslot.ConfigFiles`, `gatecli.farmTokenPath`, the farmlisten `hub` struct and spawns in config loading. My context had the `ConfigFiles` call site but not its body, `farmTokenPath`'s definition, the `hub` fields, or whether loading spawns anything.
