# Cut the serial tail of internal/loomcli tests in tier2

`split-loomcli-tests` · Task · enhancement, gate, loom · running · Code-Burler-Review

## Seen

The Septim bench (`docs/research/gate/septim-gate-bench.md`, 2026-11-29) ran tier2 in 58 s, of which `internal/loomcli` alone took 57 s, and the run averaged 1.3 cores.
More cores barely help: tier2 waits on one package's serial tail, on Neve as on Septim.

## Tried before

`docs/research/speed/fabricengine-shards-2026-11-09/report.md` found that sharding a package into processes did not cut its wall; serial top-level tests and git spawns did.
`docs/research/speed/test-speed-effect-2026-11-28/report.md` measured parallel rows over a hub helping elsewhere:
`internal/battencli` fell from 44 s to 17 s and `internal/webstercli` from 24 s to 11 s.

## Idea

Cut `internal/loomcli`'s tier2 wall: measure which tests make up its serial tail, mark top-level tests parallel where they share no process-wide state (working directory, environment, registered replayers), and cut git spawns in the serial ones.
Splitting into packages comes only after those, and only if a measurement shows it moves the wall.
`internal/fabricengine`'s tail is its own task, which waits for the fabric-core restructure.
