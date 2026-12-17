# Prune internal/gatecli to within 60 s

`test-prune-heavy-followup-e53fa5` · Task · enhancement, testkit, gate · draft

Depends on: [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`gate-package-ratchet`](design-gate-package-ratchet.md)

The run test-prune-heavy-packages left internal/gatecli unchanged at 70.6 s in a single-package run on Neve, over the 60 s budget its goal set for the next heaviest packages, because the package's farm tests were to move with the lymnet farm layer (T14 lymnet-farm-layer). Once that move lands, measure internal/gatecli again and, if it is still over 60 s, merge, drop or move to a later tier the tests that repeat coverage, as PATTERN-test-speed asks.

The arbiter of run test-prune-heavy-packages left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept internal/gatecli over the 60 s bar for this run; the parent's 2026-12-17 entry (finish the pruning in hand, measure, land; the cuts go as smaller tasks) reaches that bar as well as the 30 s bar of internal/fabricengine.
