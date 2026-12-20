# Bad build-cache entry on a farm machine fails a gate as if the tree were broken

`farm-bad-build-cache-entry` · Note · bug, farm, gate

Imported from [issue #530](https://github.com/Knatte18/loomyard/issues/530).

**What happened.** A guard run failed only on the farm machine `septim`, in the third-party package `tree_sitter_typescript`.

- One note: "parse errors at line 1 of `/srv/lf/gocache/e3/e3b0c442…-d` (the cache file named after the hash of empty content)". The same tree passed the guard on the local host.
- Another note, from a different run: guard tier1 failed "with a vet error in a truncated cgo file of a third-party tree-sitter binding; the same command passed on the next call with no change".

**Why it is abnormal.** The failure comes from the machine's build cache, not from the tree under test, yet it fails the gate.
The first note's author expects it to "keep failing runs placed there until the cache is cleared".
The second run also saw `septim` run short of free space, which may be how the cache entry got damaged (not verified).

**What to do.** Detect a parse or vet failure inside a build-cache file or a third-party cgo file as a machine fault: clear the bad entry or the machine's cache, rerun elsewhere, and do not report it as a failure of the tree.

Provenance: test-fold-runpusher/gate-fixer-darn-write.md, farm-refuses-during-deploy-gap/burler-code-r1.md
