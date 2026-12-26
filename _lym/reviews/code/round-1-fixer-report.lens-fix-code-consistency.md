```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check (lens fix-code-consistency) of the F1–F10 change set.

Sets left unchecked: none of the review's sets. I did not check whether any package doc enumerates the `Hello` fields and now misses `Languages`.

Findings:

1. MEDIUM. F1 changed `ExtraToolchains` in `lymnet/farmlisten/socket.go`, but its twin doc in `lymnet/farmlisten/run.go:39-41` was not updated.
   It still says "every relayed run asks for those of the other languages than its own, Toolchain included".
   A relayed run now leaves out each language the farm's Hello does not name.

2. MEDIUM. F1 changed the Provision in `lymnet/farmcaller/provision.go`, but `lymnet/farmcaller/doc.go:36-38` was not updated.
   It says "The Provision also names this machine's toolchains of the hub's other languages ... The distribution of each one the Hello lacks follows in turn."
   An extra toolchain of a language the farm does not run is now neither named nor sent.

3. LOW. F4 added the `row_refusals` status key and documented it in `status.go`, but not in its twin key list, `internal/gatecli/farmdoc.go:44-53`.
   That list names `up`, `reason`, `bind_cause`, `socket_cause`, `refused` and `others`, and never `row_refusals`.

4. LOW. F6 made the queue report name each row's refusal for a hub whose every row is kept off, but `lymnet/farmserve/doc.go:309-312` was not updated.
   It reads: "When every row of the hub is refused, its Provision is answered down with that refusal ... Otherwise the hub is served, and its queue report names the refusal of each refused row."
   This says row refusals appear only in the other case.

Calls made:
- `farmdoc.go:40-62`, plus a grep for the status keys and the way-forward text: the status key list and its twins were not in context.
- A grep for the old keep-off and row wording: needed to cover F7, F9 and F10 across the repository.
- A grep for stays-local and dependency-bound text: needed for F8 and F3. Its output was too large and only a preview showed.
- A grep for other readers of farm refusals: needed for the F4 and F6 siblings.
- `lymnet/farmserve/doc.go:296-316`, plus a grep of the `farmlisten` and `farmcaller` package docs: these docs were not in context.
- A narrower grep for claims that python stays local: the earlier output was truncated. It found no leftover claim.
