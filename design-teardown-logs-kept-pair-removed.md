# The dobby logs a kept landed pair as removed and retries it

`teardown-logs-kept-pair-removed` · Task · bug, dobby

Depends on: [`plan-ahead-start`](design-plan-ahead-start.md)

The dobby logs `teardown <slug>: pair removed` for a landed pair it kept: 333 lines in under eight hours for `darn-asks-parent-deferred-428132`, still on disk, and 238 for `plan-ahead-plan-inputs`.
By reading the code, `tearDownLeftover` (`internal/beamcli/dobbydeps.go`) returns nil when `landedPairStays` keeps the pair, which the dobby reads as removed: it retries every probe interval with no backoff and regenerates the hub workspace file each time.
No test has confirmed this.

Fix idea: report the pair as kept with its reason and back off as a failed teardown does.

Evidence: `docs/research/hub-services-cpu-profile.md`.
