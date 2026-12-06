```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I checked what the diff's changes force outside the lines it touches.

**Per change, the set found:**

1. **New `startCreel` argument on `slackengine.EnsureRelay` and `EnsureRelayWhileAway` (`internal/slackengine/start.go:151`, `:162`).**
   - Callers: `internal/slackcli/wiring.go:165`, `internal/orchcli/start.go:653`, `internal/fabriccli/anchordeps.go:288` and `internal/beamcli/dobbydeps.go:1191`. All four are updated, and the earlier repository grep found no other caller in `internal` or `cmd`, tests included.
   - Each closure passes the location of the hub the relay belongs to: `location`, `location`, `acting` (whose hub is `acting.HubPath`, the same hub as the geometry) and `prime`. Covered.
2. **New `starter.startCreel` seam, and the reordered `ensureThroughArea` that reads forwarding first and starts the daemon (`start.go:314-345`).**
   - Other users of `productionStarter`: `StopRelay` (`start.go:188`) and `SpawnRelayFromIntermediate` (`start.go:203`). Neither reaches `ensureThroughArea`, so the nil seam is never called. Covered.
   - Test seam: `export_test.go:107` `StarterWithArea` gains the argument, and its only caller is `relay_test.go:1258`, which is updated. Covered.
3. **Removal of `startCreelForAreaRelay` (`internal/slackcli/wiring.go`).**
   - No test or doc names it (the grep over `.go` and `.md` found nothing).
   - The imports it used are still used elsewhere: `processInsideArea` at `wiring.go:65`, `fmt` at `wiring.go:78` and others, `creelcli` at `wiring.go:158` and `:165`.
   - `c.ensure` users (`toggle.go:219`, `cli.go:589`, `cli.go:664`) get the same behaviour through the new closure. Covered.
4. **Doc moves.**
   - `internal/slackcli/doc.go:51-53` drops the "why" sentence and keeps that the slack verbs start the daemon. This stays true and documents only slackcli's own verbs, which `PATTERN-code-conventions` requires.
   - `internal/slackengine/doc.go:19-21` takes the "why" and the rule that every caller passes the start.
   - `internal/creelcli/doc.go:10` and `:59` still describe `StartHubDaemon` and the in-area daemon correctly.
   - No `pattern/` file or `PATTERN.md` entry describes where the relay's daemon start happens. Covered.
5. **PATTERN, declared changes, stencils and specs.**
   - The directive declares no PATTERN change, so nothing has to land.
   - No stencil or spec names the daemon start (grep).
   - The commit `b8c23922a` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for this set.

**Findings:** none. Every member of the affected set is updated or remains correct.

Tool calls:
1. Grepped the docs, `pattern/`, `PATTERN.md` and Go/md/tmpl files for text that describes the in-area daemon start, and grepped `wiring.go` for `fmt` and `creelcli` uses. My context had no doc-wide search or post-diff import uses.
2. Read `internal/slackcli/doc.go:40-60` and grepped `areaengine` and `creelcli` docs for the relay's daemon. My context had only the diff hunk, not the surrounding doc.
3. Grepped the `creelcli` and `slackengine` doc lines that the first search matched, plus `PATTERN-closed-area` and `PATTERN.md` for creel and slack. I needed the matched lines to judge them.

I created no throwaway repositories.
