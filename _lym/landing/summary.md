# Start tenter again when its binary was replaced while it started

A host-run commit could be refused for a missing `namespaces` layer on a machine that enforces that layer, under an approved host git policy.
The refusal also said the policy `is missing or not approved`, which pointed at the wrong repair.

## Cause

tenter tries the namespaces in a probe child that mounts tenter's own binary by the path `/proc/self/exe` names.
An install renames a new binary over the old one.
A start whose process began just before that rename finds its own path gone, so the mount fails and tenter reports the layer as missing.

In the reported case the refusal came back at 20:18:58.033 UTC,
and a watchdog of the same hub logged at 20:18:58.291 that its binary had been replaced.
A start from a pane 18 seconds later ran the new binary from its beginning and passed.
The new test reproduces the same refusal by running the binary from an unlinked file.

## What changes

- `tenting.StartThroughReplacement` makes a start again only when tenter refused it for a layer missing since the approval
  and the file at the binary's path was replaced meanwhile, with at most three starts.
  The shared git runner in `internal/gitexec` and every check start in `internal/tenting` go through it.
- `tenting.HostGitStartRefusal` gives a layer that is still missing a refusal of its own.
  It says the policy is installed and approved, names the layer, and gives the repair of the machine as the way forward.
  It warns that approving again would accept starts without the layer.
- A policy that is missing or not approved keeps its refusal.

## Design decisions

- The shipped policy and the approval are untouched.
  Each new start has tenter try every layer and read the approval afresh, so no layer is dropped to let a commit pass.
- The probe itself belongs to the tenter module, whose latest release still mounts the binary by name.
  This change handles the case where this repository starts tenter and waits for its answer.
  A session's own start in a pane can still meet a replacement in the same short window, until tenter's probe no longer depends on the path.

## Tests

`TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` gains a subtest that runs a real tenter through both ways to open host git.
It covers a layer that stays missing, with its refusal, and a binary replaced during the start, which now passes.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
