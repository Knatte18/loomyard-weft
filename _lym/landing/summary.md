# Name a lagging tent policy to the orch and quiet the .claude warning

A tented start reads the hub's approved `_tenter/grants.yaml`, not the agent policy lym ships.
A shipped fix therefore had no effect on a hub until someone noticed the old value, edited the file and had it approved.
Separately, every tented start in a worktree without `.claude` printed a line about that missing read-only path.

**Lag notice.**
While tenting is on, the prime's dobby now sends the orch a line when the hub's approved policy
differs from the shipped one.
The line names the grants file, the differing dotted keys such as `network.local_tcp`,
the shipped file and the command that approves the edit.
The orch gets it, not the operator, because the orch writes the policy and the operator only approves it.
The watch edits no policy file.

- It runs inside the existing tenter policy watch, the first read included, and posts again only when the line changes.
- Comments and key order do not count as differences.
- A key the hub sets on purpose is listed too; the line says such a key stays as it is.
- A grants file that fails to parse keeps the last recorded lag, still posts the policy change line
  and fails the step.
  An unreadable one fails the policy read first, so nothing is posted.

**Missing `.claude`.**
`lym tenter` drops tenter's "skipped, and nothing keeps it read-only" line.
This is a filter on lym's side, so tenter is unchanged.
It matches tenter's wording, so a reworded message would show again.
It covers every `missing: skip` read-only entry of any policy, not only `.claude`:
that includes `git-commondir` in the shipped host git policy and any entry a hub adds itself.

To check by hand:

- A grants file that fails to parse must not withhold the policy change line
  (`watchTenterPolicy` in `internal/dobbyengine/tenterpolicy.go`).
- Neither the notice on a live hub nor the quieted line in a real tented start was tried by hand.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
