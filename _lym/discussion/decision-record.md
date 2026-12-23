## Goal

```markdown
A farm machine's own state, or a farm that cannot take the run, fails a gate as if the tree were wrong.
Runs then spend fixers, bounces and halts on faults no branch change can mend.
This task makes every such case an infrastructure fault: retried on the farm, never handed to a fixer, never reported as a failed gate.

Gate runs stay on the farm (operator rule): never fall back to `--host local`, and never name it in a way forward.

## 1. Truncated cgo file (issue #524)

On 2026-12-20 at 07:46Z, `lym gate test --tier tier2 --host farm ./internal/shedcli` ran on septim and exited 1 with no test binary started.
The log, `_bolt/.lym/gate/runs/20261220T074658Z-tier2-303682.log`, holds one error:
`vet: $WORK/b595/_cgo_import.go:1:1: expected 'package', found 'EOF'`, for `github.com/tree-sitter/tree-sitter-typescript/bindings/go`.
The change touched only test files, and the same vet passes on Neve.
A guard tier1 run failed the same way, and the same command then passed on the same machine; a fixer was spent on it.

Suspect: the farm's RAM-root caches were over their bound about half an hour earlier, and a live trim removes cache items while runs build.
Find what left the file empty, and make the farm keep a build's inputs whole.

## 2. Bad build-cache entry (issue #530)

A guard run failed only on septim, in `tree_sitter_typescript`:
"parse errors at line 1 of `/srv/lf/gocache/e3/e3b0c442…-d` (the cache file named after the hash of empty content)".
The same tree passed on the local host.

Detect a parse or vet failure inside a build-cache file or a generated third-party cgo file as a machine fault:
clear the bad entry or the machine's cache, rerun, and do not report it as a failure of the tree.

## 3. Farm short of free space (issue #529)

Two `lym gate test --guards` calls got `the farm ran short of free space during the run` for tier0 on septim and reran on the hub,
"which added minutes of slot waits".
Check a farm machine's free space before placing a run on it, and reclaim space or wait rather than run short.

## 4. Build skew refused after the slot wait (issue #523)

`lym gate test` waited for a farm slot, then refused because the farm peer ran a different `lym` build than the hub,
after tier0 and tier1 had already run.
The refusal said gate runs stay on this machine, yet the next identical call refused again, and once passed with no change.
Its way forward named only operator-only peer steps.

- Check the peer's build before queuing for a slot, so a skew shows before any slot wait or tier runs.
- On a skew, wait for the release to reach the peer and run there, or name that wait as the way forward.
- Make the refusal text match what the next call does.

## 5. Finalize treats a gate that never ran as a missing decision (issue #521)

A run halted `blocked` at Finalize (`escalation-to-human`) because the landing gate never ran:
the farm ran another lym build and no peer could take the tier.
The landing fixer found nothing to fix, and the way forward spoke of a conflict on the branch that did not exist.

Have Finalize tell "the gate did not run" apart from "the gate failed", spawn no fixer for the former,
and wait for the farm, or halt with a way forward that names the real remedy.

Provenance: test-fold-shedcli, test-fold-runpusher/gate-fixer-darn-write.md, farm-refuses-during-deploy-gap/burler-code-r1.md,
test-fold-hubreconcile/burler-code-r1.md, test-cut-dobby-batten/weaver-14-batten-tier0-rig-wiring-a1.md, test-fold-ideengine/loom-halt.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-668eea -->
- Ruled by arbiter on 2026-12-23, on finding F8, at round 1 at Code-Bouncer of run farm-faults-are-infra-faults: In scope: in contracts/specs/gate-timed-host-spec.md, replace the sentence that reruns the whole comparison with \`--host local\` by a report to the parent, keeping the lines that say when the farm cannot run a side; keep the earlier line that allows \`--host local\` when no farm serves the package or the decision record names local times, since it picks the host before any farm run and is no fallback.
<!-- /lym:ruling arbiter-r1-668eea -->
