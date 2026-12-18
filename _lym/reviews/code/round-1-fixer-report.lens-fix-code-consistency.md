```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set's agreement with sibling docs, comments and callers (consistency lens). I ran one search.

**LOW — the docs still say an agent restarts only when its session is idle, though F3 made a held box with a draft count as idle.**
- Changed text: `internal/beamcli/dobbyagents.go` (`Idle: probe.Idle || probe.Draft`) and the `TriageLineReading.Idle` doc.
- Stale sites:
  - `internal/dobbyengine/doc.go:936` reads "ends an agent with no report whose idle session never started its line".
  - `docs/overview.md:2661` (the F5 sentence) reads "whose idle session never started its line".
  - `internal/dobbyengine/loop.go:641` reads "first read idle with its line never started".
- Evidence: the grep over `internal` and `docs` found no other mention of the restart condition. The three phrases are close to right, since a draft-held session counts as idle. They omit the draft case, which F3 added.
- `doc.go` is a file at the 1000-line cap, so any rewording there must stay net-zero lines.

The other changed sites agree with each other. The `restartUndeliveredTriageAgent` doc, the `LineUndelivered` docs, the `triageCapLoggedStrand` comment and the file header of `triageagent.go` are consistent. `LineUndelivered` has one implementation and one wiring site. The tests set `TriageLineReading` directly, so none is affected by the `Draft` change.

Unchecked set: F3's "whether a draft other than the prompt line should also count" (the review marked it unverified). I did not check it; `IdleProbe` carries only the `Draft` flag.

Tool calls:
1. `grep` over `internal` and `docs` for `LineUndelivered`, "never reached its", "never started" and "line never". My context lacked the other docs and comments that describe the restart condition.

No throwaway repositories created.
