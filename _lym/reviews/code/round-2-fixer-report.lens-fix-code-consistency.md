```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 fix against its surroundings (docs, callers, tests, sibling sites).

Findings left unchecked: none. F1's set was rerun by one search over code and docs for "the server stops when the role goes" and "disables the unit". F2 is the parent's decision finding.

1. **LOW**: `docs/overview.md:1718-1719` was left as it was.
   - It still reads "The farm machine's own peer service starts the farm server while the machine has a farm role, / and stops it once the role goes."
   - Its twins in `docs/gate-farm.md` (lines 189-190 and 696-697) and `lymnet/farmserve/doc.go` (`# Server steps`) now add that the stop waits for active runs and for an empty disk root.

2. **LOW**: the `# Status record` section of `lymnet/farmserve/doc.go` (from line 391) does not name the new field.
   - It lists what the record holds: peers, runs, release serial, refusals and whether the server takes an update. It says nothing about `HoldsDisk`, although the changed `# Server steps` section relies on it.
   - "at every change of either" also no longer covers when it is rewritten, since `keepPeerRuns` now also wakes on `s.looked`.

3. **LOW**: the new paragraph in `docs/gate-farm.md` under `## Disk or RAM` promises more than the code holds.
   - It says a machine that drops its role "keeps its farm server running until its runs have ended and the server has removed the peers' files".
   - That holds only for a server that is running and stays up. `decideServerStep` with `!farms` never starts one, and the own-user unit is now disabled. After a reboot, or when the server was already down at the join, the files stay.
   - The arbiter's ruling is scoped to "while its peer service runs", so this is a matter of the sentence's wording, not a required code change.

Extra tool calls:
- One grep over `*.go`, `*.md` and scripts for role-drop and server-stop wording: my context held no repo-wide list of those sites.
- One read of `docs/overview.md`, `docs/gate-farm.md` around line 407 and `cli.go` help matches, plus a grep for "status record": my context did not show those lines.
- One read of the `# Status record` section, `docs/gate-farm.md` around line 578 and the `join` help in `cli.go`: my context did not show them.

No throwaway repository was created.
