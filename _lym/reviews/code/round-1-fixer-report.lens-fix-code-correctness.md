```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round's change set (`actions.go`, `tentingset.go`, the two tests, the rewritten recordings).

no findings

I walked these cases:
- **`checkTentingApplies`:** state n/a, a `ReadHeader` error and the on or off states all behave correctly. Every hub that passes `lookupHub` has `ReadHeader` set (`internal/viewcli/hubs.go:41-46,58-67`).
- **n/a click in `setTentingFromClick`:** it answers a message with a nil error, and the bar refresh still runs.
- **New `TestServer` row:** it fails with the refusal removed.
- **Integration test's n/a path:** it was not run on this host. By reading it, the re-exec counts (1 held, then 2) hold.

Calls made:
- Grep of `Hub{`, `ReadHeader` and `checkAction(`, plus `hubs.go:55-80`: my context did not show every `Hub` constructor.
- `git show 26f38ecd1` on the recordings: my context did not show the rewritten testdata.

No throwaway repositories were created.
