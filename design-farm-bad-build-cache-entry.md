# Farm machine faults fail or repeat gate runs: bad build-cache entry and low free space

`farm-bad-build-cache-entry` · Task · bug, farm, gate · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`cost-finding-baseline-provenance`](design-cost-finding-baseline-provenance.md), [`farm-vet-truncated-cgo-file`](design-farm-vet-truncated-cgo-file.md), [`farm-skew-refusal-way-forward`](design-farm-skew-refusal-way-forward.md), [`landing-lock-held-through-outage`](design-landing-lock-held-through-outage.md), [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md), [`machine-start-farm-on-non-farm`](design-machine-start-farm-on-non-farm.md), [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md), [`validate-plan-slot-wait-fallback`](design-validate-plan-slot-wait-fallback.md)

Two defects where the farm machine's own state fails or repeats a gate run.

## Bad build-cache entry (issue #530)

A guard run failed only on the farm machine `septim`, in the third-party package `tree_sitter_typescript`.

- One note: "parse errors at line 1 of `/srv/lf/gocache/e3/e3b0c442…-d` (the cache file named after the hash of empty content)".
  The same tree passed the guard on the local host.
- Another run: guard tier1 failed "with a vet error in a truncated cgo file of a third-party tree-sitter binding;
  the same command passed on the next call with no change".

The second run also saw `septim` run short of free space, which may be how the cache entry got damaged (not verified).

Detect a parse or vet failure inside a build-cache file or a third-party cgo file as a machine fault:
clear the bad entry or the machine's cache, rerun elsewhere, and do not report it as a failure of the tree.

The task `farm-vet-truncated-cgo-file` covers the truncated cgo file and lands first:
read what it built, and do only what remains.

## Farm runs short of free space (issue #529)

During a code-review fix round, two `lym gate test --guards` calls got
`the farm ran short of free space during the run` for tier0 on `septim`, and reran it on the hub,
"which added minutes of slot waits".
Check a farm machine's free space before placing a run on it, and reclaim or skip a machine that is short.

The task `farm-ram-root-from-memory` resizes the farm RAM root and lands first.

Provenance: test-fold-runpusher/gate-fixer-darn-write.md, farm-refuses-during-deploy-gap/burler-code-r1.md
