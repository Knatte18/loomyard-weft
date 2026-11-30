```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

1. **LOW** — `internal/dobbyengine/config.go`, `ConfigSpec` doc. The new first sentence says the keys "are open to every worktree layer", and the next says "the local layer refuses" `beam.hub_max_runs`. The local layer is one of the worktree's own layers, so the two sentences contradict each other. "Every key but `beam.hub_max_runs` is open to the local layer" says what the `Categories` map holds.

2. **LOW** — `internal/battencli/cli.go`, package doc header sentence. It says the header carries "its `beam.max_runs` and `beam.hub_max_runs`" unconditionally. After F7 the view omits the hub cap when the hub read fails. The twins say so: `view.go`'s `View` doc ("and, when read, `beam.hub_max_runs`") and `overviewdobby.go:32` ("when the view carries it").

3. **LOW** — `internal/dobbyengine/template.yaml`, `hub_max_runs` comment, left unchanged by F1. It says "set it at the prime or the hub, never in a beam". F1 made the key a machine key, and `_lym/landing/summary.md` now says "the machine override holds it". The comment omits that place, although the machine override stacks above both the hub file and the prime's worktree file, so a value there wins over what the comment tells the operator to set.

4. **LOW** — `internal/battencli/dobbyreads.go`, `HubSlots`, owner-error branch. It now warns and skips on any `owners.Effective` error. That includes `lymcwd.ErrInvalidAnchor` coming through `parents.Of`. `battenRunsWhere` in the same file documents that an invalid anchor "is not skipped like a read failure" and is returned, and `HubSlots` calls it. The new doc line ("owner ... does not read is left out") states no such exception.

Tool calls:
- grep for beam or dobby mentions of the machine and local layers: my context did not show which other docs describe beam's layer openness.
- grep of `docs/overview.md`, `hubgeom/doc.go` and the `unreadable` sites: needed to find twins outside the spans already read.
