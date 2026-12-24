```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F5 change set against its surroundings and search sets.

Sets left unchecked: none.

- F1: `RelayedRuns`, `sentRunsPoll`, `Hub.Runs` and `waitOutSentRuns` have no remaining references.
- F4 and F5: a rerun of the searches for both deleted names and "farm server's starts" finds nothing.
- F3: the search found no other quote of the old "what keeps its server down" text.

Findings:

1. **LOW**: the F2 lift in `lymnet/farmserve/serverkeeper.go` leaves descriptions that name only the older ways the failed record goes.
   - `pattern/PATTERN-lym-release.md:28-29` says the release is never put in again "until the operator's `lym peer start` lifts the record".
   - `docs/overview.md:1310` says it is recorded as failed "until a newer release or `lym peer start`".
   - `docs/gate-farm.md:420-424` lists the same two ways forward.
   - None says that a server serving that release, or a newer one, now lifts the record too.
   - `lymnet/farmserve/doc.go:44` ("or the record is lifted") still holds.

2. **LOW**: the added sentence in `docs/gate-farm.md`, "A gate call of such a hub is refused meanwhile", does not hold for a listener that takes no hold.
   - `HoldRuns` in `lymnet/farmlisten/hold.go` then only warns and waits on the record's `ActiveRuns`, and that listener goes on admitting leases.
   - `lymnet/farmlisten/doc.go` states this exception, but the user doc does not.

Tool calls:
- Grep for the F1 names: my context held only the earlier, pre-change search.
- Grep for the F4 and F5 names: needed to rerun those findings' searches after the edits.
- Grep for restart, gate-socket and way-forward wording: my context lacked the docs and comments that repeat it.
- Grep for failed-release wording: my context lacked the sibling docs of the F2 behaviour.
- Grep in `lymnet/farmserve/doc.go` and `lymnet/farmwire/doc.go`: neither passage was in my context.

No throwaway repository was created.
