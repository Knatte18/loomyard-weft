# Decide whether the closed area reads its hub-wide grants from Bolt

`tenter-config-di-followup-9cd3e7` · Task · enhancement, config

Depends on: [`tent-account-dir`](design-tent-account-dir.md), [`tent-github-writes`](design-tent-github-writes.md)

The area still builds tenter's ruleset from the machine-local area-<hub key>.grants.yaml, so the area's hub-wide grants do not follow the hub to another machine. This run ruled that its record's move of hub-wide config into _tenter/ is the operator's hand edit for agent starts and leaves the area alone. Whether the area should read its hub-wide grants from _tenter/ in Bolt, keeping machine-specific values local, is open work for its own task.

The arbiter of run tenter-config-dir-in-bolt left this work outside the run when it ruled finding F8 of round 1 at Code-Bouncer: The move of hub-wide config into _tenter/ is the operator's hand edit of _tenter/, which lym never writes; the closed area keeps building its rules from its own machine-local area-<hub key>.grants.yaml, and this run adds no areaengine change.
