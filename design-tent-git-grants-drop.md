# Drop the tent's code-store write grants and refuse a tent that can still write it

`tent-git-grants-drop` · Task · feature, shuttle, pattern

Decision record: [Sketch](decision-tent-git-grants-drop.md)

Depends on: [`tent-git-host-runs`](design-tent-git-host-runs.md), [`tent-git-shim-broker`](design-tent-git-shim-broker.md)

Filed from the Sketch `tent-git-writes-via-broker`.

Takes: From `tent-git-host-runs` and `tent-git-shim-broker`: every in-tent code-store write already routed to the host or refused, the shim directory and its `lymdirs` name, and the host-git policy's `tenter-git` config directory. A tenter version whose `cli/testdata/lym-agent/grants.yaml` holds D8's grant change: the parent asks the tenter hub's orch for it before this part starts, since a darn run has no Weave row for Open risk D8 to wait on.
Delivers: D8: `internal/tenting/agentpolicy/grants.yaml` without `git-objects`, `git-refs` and `git-logs`, with `git_shim_dir` granted `[read, exec]` and its header and git grants' comment rewritten, and the `go.mod` bump to the matching tenter version. D9: `tentGuards` probing the code store's `objects`, `refs` and `logs`, the shim directory and the host-git policy's config directory, and a tented prime launch or revival refused before tenter starts. D11: the `closed-area` board note naming Bolt's common dir grants. `PATTERN-tent-git-writes` (new) and the git request section of `PATTERN-strand-broker`, the split's docs as a whole.
Exports: The `git_shim_dir` placeholder (filled by the tented start in `shuttleengine`, which `tent-git-shim-broker` builds). The prime refusal (caller: the tented launch and revival in `shuttleengine`, in this part).

Operator decision (2026-12-13): a machine whose kernel lacks Landlock runs lym as normal.
D9's probes and the prime refusal never refuse a start because tenter reports `not enforced`;
such a start goes on untented.

The part changes these packages:

- internal/tenting (about 180 changed lines)
- internal/tenting/agentpolicy (about 30 changed lines)
- . (about 4 changed lines)
- internal/shuttleengine (about 200 changed lines)
- pattern (about 320 changed lines)
