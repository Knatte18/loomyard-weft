---
round: 1
focus:
  - "Guard coverage: trace every path by which a sandbox-permitted run can change any layer of a hub's creel config (`--set`, `--unset`, editor, menu, preset, reconcile with `--layer default`, and writers outside `internal/configcli`). Does each reach `hubWriteRefusal` with the creel module name, or write nothing the caller chooses?"
  - "Reconcile's empty module in `internal/configcli/reconcile.go` and `internal/configcli/hubwide.go`: check what `reconcileDefaultLayer` can do to creel.yaml (keys added, dropped or reset, files created) against the claim in the `hubWriteRefusal` comment and the commit message that it writes every module to its template and sets no value of its caller's choosing."
  - "Preset in `internal/configcli/preset.go`: with the guard moved into the per-module loop, is it still run on every path that writes, including a language row whose preset lists no module or a module that fails lookup, and before anything is written?"
  - "Tests: do the new and rewritten rows in `configcli_test.go` and `preset_test.go` fail if the module name is not passed through, on the default-layer and machine-layer paths, set and editor? Does a row still show that the hub orch or operator may write creel from the prime?"
  - "Statements of what `creel.sandbox_hubs` grants: compare each one outside the diff (`internal/creelconfig/template.yaml`, `internal/creelconfig/doc.go`, `internal/boardcli/doc.go`, `internal/sandboxhub`) and the changed ones with the new creel exception."
---

Seed for the single commit c3948c3ac.
The entries name where to look and take no position on the outcome.
