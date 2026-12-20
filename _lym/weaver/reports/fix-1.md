No code change and no commit: the verify failure is not in the repository.

Left: the verify entry (`lym gate test --wait --gate webster`, exit 1, no failing test named).
The run stopped before `tier1` ran, because the farm on `septim` ran lym build `3bb3ddc3280a` while this hub ran `eb5f9c9c4c5c`,
and this machine held no verified release.
No source edit can change that.

`lym gate status`, read after the failure, lists `septim` with build `eb5f9c9c4c5c`, the hub's build, so the mismatch looks cleared.
The next verify run judges that.
If it refuses again with the same message, the way forward is the operator's: the steps are in the refusal text in `verify-gate.yaml`.

`git status --short` printed nothing: the worktree is clean.
