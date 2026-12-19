---
format: 5
approved: false
language: go
---

# Plan: tent grants from a fixed system read, private writes and the caches the tools name

The decision record settles the study `docs/research/tent-grants-by-tool-query.md`.
Every tented start reads one shipped policy, taken from tenter's lym-agent fixture.
That policy reads the system directories once, with an `except` list on `/etc`.
It writes only the worktree, the private places, lym's own grants and one agent cache per hub.
It reads the host's package caches at their default paths and runs the toolchains installed in the home.
Each language row names its cache variables in a tent block, a launch's `PATH` is link-resolved, and Codex writes the same per-hub cache.

## Card Index

1 — langtable-tent-block — each language row gains a tent block of the variables a tented start sets
2 — agent-cache-policy — bump to tenter v0.16.0, take its fixture whole, fill and create the per-hub agent cache, refuse an old policy copy or a linked cache
3 — operator-refusals — halt the run on the operator refusals and word the refusal of a start missing a layer
4 — tent-settings — apply the row's tent settings inside every tented start, a nested one's included
5 — resolved-path — give a launch's and a code run's tent a link-resolved PATH
6 — npmrc-probe — refuse a start while a granted Node install holds a readable npm config
7 — codex-agent-cache-root — add the hub's agent cache to a confined Codex launch's writable roots
8 — docs-and-study — close the study and state how a refused download reaches the operator

## Shared Decisions

- **The tenter release is v0.16.0, its tag on `c256f7e`.**
  The decision record's entry "The plan bumps to tenter v0.16.0 and copies its lym-agent fixture whole, session_bytes included" names it.
  Its lym-agent fixture carries D1's changes and D11's `size`, keeps `network.local_tcp: allow`,
  and raises the untrusted route's `session_bytes` from 16384 to 1048576, which replaces D9's unchanged budgets for `session_bytes` alone.
  v0.14.0, the first release with D1's changes, sets `local_tcp: deny`, which `TestAgentPolicy_MatchesTenterLymAgentTestData` refuses.
  The lines the plan reads in tenter are the same at v0.16.0 as at v0.15.0:
  the `required: true` refusal at `cli/command.go:573`, the `approval.Check` line, the fixture's `claude-rm-guard` grant and `  local_tcp: allow`.
- **`startTempDir` does not exist.**
  D2 names it for lym's handling of the caller's `TMPDIR`.
  The code that does it is `lymtemp`'s `resolveRootPath`, which takes a lym root as its own only when the system temp directory is a run or session directory under it.
  D2's lym writes therefore need no change, and card 4 carries D2 as its test assertions alone.
- **The agent cache's path** is `<home>/.cache/lym-agent/<standalonestate.Hash8 of the hub directory>`.
  `lymdirs` names the root, and `tenting.AgentCacheDir` names the per-hub directory for the start's resolution, the early creation and Codex alike.
  The home comes through a seam, `tenterSeams.home`, so no shuttleengine test writes the user's real home.
- **`internal/tenting` reads the row itself.**
  `forAgent` loads the hub's gate config from the Bolt checkout and reads `Language().Tent.Settings` from what the load returns, as `PATTERN-language-table` asks.
  So the session's start, a host-started code run and a nested code run all get the settings through one call (D5), whichever process resolves them.
  `gateslot`'s dependencies hold no package that imports `internal/tenting`, so the import makes no cycle.
- **The operator refusals share one sentinel**, `tenting.ErrNeedsOperator`, which D13 asks for.
  It marks the old-policy refusal and the linked-cache refusal.
  `shuttleengine` marks an error matching it `RefusalOperatorApproval` at the three resolution sites the record names.
- **A host-path tent setting** is a value that opens with `~/`.
  The C# row's `NUGET_FALLBACK_PACKAGES` is the one such shipped setting, and it is set only where its path exists.
- **`TentNames` scopes the drop.**
  `LineWithEnv` drops only a caller entry whose name a tent setting set.
  A gate tier entry or session setting of any other name keeps today's place, so no existing tented line changes but the ones a tent setting overrides.

## Test economy

Every new case is a row or an assertion in a test that already covers its behaviour.
The tier0 rows these cards add or widen take about 1.3 seconds of one `tier0` run, inside the plan budget of 60.
The npmrc probe rows are tier1, since they run the real probe.
D3, D7, D8, D11, D12 and D9's wording are review criteria, met by reading the policy copies and the docs.
