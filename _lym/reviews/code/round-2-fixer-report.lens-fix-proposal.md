```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F5 proposals, both of which the fixer applied as proposed. I found no BLOCKING or MEDIUM issues, only four LOW ones.

**Findings (all LOW)**

1. **F5, `BeamStartOutput` and `beamStart`: output files are never removed, and the count is no longer bounded.**
   - The old design held one file per worktree. Now each `beam-start` request adds `beam-start-<worktree>-<run>.json` under `HubAreaDir`.
   - `beamStart` ignores its peer, so any pane can loop requests that end fast, such as a start of an unknown slug, and make one file per request.
   - The `isRunning` refusal caps concurrency only, not the number of starts. The review named removal as unverified, and the fixer made none.
   - Evidence: the `supervisor.go` `beamStart` body bumps `s.beamStartRuns` and never prunes. The `beamstart.go` host relays and does not unlink.

2. **F5, `beamStartInArea`: `answer.Output` is joined without a check that it is set.**
   - `relayEnvelope(out, hubPath, filepath.Join(hubPath, answer.Output))` receives the bare hub path when the field is empty. This happens when a supervisor started before the upgrade answers `OK` with a pid and no `output`.
   - The host then reports "is no regular file; way forward: remove it", which names the wrong remedy. The right one is `lym area stop` and a start.
   - Evidence: `Answer.Output` carries `omitempty`, and `beamStart` was the only writer of it.

3. **F1, `writeSwitch` / `ConfigAreaFromHost`: an area hub with no switch directory cannot be switched on from a host shell.**
   - `OpenBeneath(... O_CREATE ...)` creates no parent directory, so a missing `_lym/config` under the Bolt checkout gives ENOENT.
   - An area hub whose switch is off but whose scope still holds a process stays an area hub through `IsAreaHub`. If the switch file or its directory was never written, the host path fails.
   - The refusal then says "run it from a pane of the hub's server", but a pane runs the old host-side git path. `mkdirBeneath` already exists in `beneath_linux.go` and was not used.
   - Evidence: `configarea.go` `writeSwitch` calls `OpenBeneath` directly. `IsAreaHub` returns true for a hub that is off but has processes.

4. **F1, `writeSwitch`: the file is truncated and then written, with no lock.**
   - An interruption between `O_TRUNC` and `Write` leaves an empty file, which `LoadConfig` reads as the template, with the switch off.
   - In-area writers can also race this write, because the board write lock is not taken. The effect is a lost update, not a way past the guard.
   - Evidence: `configarea.go` opens with `O_TRUNC` and then calls `file.Write(set.Merged)`.

**Checked, no finding**
- Collision of run numbers with hyphenated worktree names: the names stay distinct, since the numeric suffix is last.
- The `TestArea` glob `beam-start-<prime>-*.json` would also match a file of a sibling worktree named `<prime>-x`. No earlier subtest starts one, so the test is sound as it stands.
- `inside` another area gives `HubRefusal`, and `ran=false` inside the hub's own area routes to the full verb. Neither opens git outside the area.

**Throwaway repositories created:** none.

**Further tool calls:** none. My context already held every changed file and the review.
