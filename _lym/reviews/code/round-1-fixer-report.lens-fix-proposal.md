```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as written.

**BLOCKING: F6, `lymnet/farmserve/peers.go` `admitHub` and `internal/gatecli/farmleaser.go` `Farm()`.** The review's scenario is still broken. With `go` and `python` both kept off, a Python run is still told `go`'s cause.
- `beginProvision` answers such a hub with `admitHub`'s `refusal`, which is the own row's, as the Provision's down cause (`connection.go:433-439`, `provisionStartRefusal`).
- The listener records that as `Farms[0].Down`. In `Farm()`, the `BuildDown != "" || Down != ""` case stands ahead of the `RowRefusals` case, so the new precedence is never reached.
- A lease sent straight to the farm gets the same answer, since `queueLease` takes `c.down` before `admitLease`.
- The `RowRefusals` path is reached only when the keep-offs are added after a Provision that succeeded. A farm that connects with them already in place never reaches it.

**MEDIUM: F1 part 2, `lymnet/farmcaller/provision.go` and `lymnet/farmlisten/socket.go`.** For a language the farm does not list, its tier is now sent to the farm and fails there instead of staying on the hub.
- The listener's `Provisioned` still holds that toolchain, so `ToolchainCause` returns "" (`farmattempt.go:267`) and `farm.go`'s status is unchanged.
- The Provision now succeeds, so the lease is granted and the tree is sent. `runRequest`'s `findToolchain` then refuses the run.
- The attempt ends as no-verdict, "the farm could not run it" (`farmattempt.go:716`), which is rerun and can end as a farm fault.
- Before the fix the Provision was down, so the leases were refused and nothing was sent.
- This needs a farm whose build sends `languages` but lacks a newer row.

**LOW: F1 part 1, `internal/gatecli/farm.go` `keepableToolchain`.** For a development build of Go the advice given is wrong.
- The warning and the tier's stays-local cause both use `goEnvToolchain.wayForward`, "put go on the PATH the hub's gate calls run with". Go is already on the PATH; only its version is refused.
- `ToolchainCause` adds "the farm listener then drains", which never happens while the version stays unkeepable.

**LOW: F3, the extra-groups loop in `runFarmAttempt`.** All groups share `dependencyCtx`. Once one language's fetch uses up the bound, every later group is gathered under an expired context and can be dropped too, though its own dependencies are cached and quick. The warning then says this machine "cannot send them".

No case found against the proposals for F2, F4, F5 or F7 to F10.

Tool calls:
1. One grep of `farmattempt.go` for the handling of `result.Refusal` and the `ToolchainCause` call site. My context held only lines 520-709.
