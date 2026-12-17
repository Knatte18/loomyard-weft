# Start tenter again when lym is replaced while it starts

A commit under an approved host git policy could be refused for a missing namespaces layer,
under a headline saying the policy "is missing or not approved".

The cause: tenter's namespaces probe mounts tenter's own binary by its file name.
When an install renames a new `lym` over it while a start is under way, no file of that name is left to mount,
and tenter reports an enforced layer as missing.

Two things change:

- A check start, and a start of the `gitexec` runner's shell, that is refused for a missing layer is made again
  if the file at the `lym` path was replaced meanwhile.
- An approved policy whose approval had a layer the machine lacks now gets its own refusal.
  It names the layer and the repair, and no longer calls the policy missing or not approved.
  This covers host git operations, and launches and revivals in a hub, tented or at `shim`.

## Design decisions

- The retry (`tenting.StartThroughReplacement`) is narrow:
  it needs both the missing-layer line in tenter's output and a different file at the path, and makes at most three starts.
  A layer that stays missing is still refused.
- The new start runs under the same policy and approval.
  The shipped policy is unchanged, no enforced layer is dropped, and nothing is installed or approved.
- The missing-layer case is recognised by matching the text of tenter's refusal line (`internal/tenting/missinglayer.go`),
  so a reworded line in a later tenter would bring back the generic refusal and stop the retry.

## To check by hand

- The probe's dependence on the binary's path is worked around, not fixed (`internal/tenting/missinglayer.go`).
  The probe is in the `tenter` module, outside this repository.
  A session's own start in a pane, at launch or revival, does not go through the retry,
  so it can still be refused if `lym` is replaced during it.
- The new subtest in `internal/fabricengine/broadhostgit_linux_test.go` imitates the replacement with a wrapper script
  that runs an unlinked copy of the binary, and it skips where tenter does not enforce namespaces.
  It does not exercise a real install during a brokered commit on a hub.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
