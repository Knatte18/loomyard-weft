```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings. No BLOCKING or MEDIUM findings.

1. **LOW** — `06-fabriccore-own-branch-rules.md`, `TestHostRunRules` row list. The added fast-forward and message rows are listed, but none for `HostLinkedGitFileRefusal`. The catch-all "for each of the host runs' other refusals" reads as the section headed "The host runs' other refusals", and the new rule sits in its own section above it. Add a row that refuses and a row that passes.

2. **LOW** — `00-overview.md` "One policy, one handle pair", and `08-…` **Opening** ("the records side's git runs as fabric runs it today … except that a host merge fetches nothing there"). Both still list the older exceptions only. A host run's records git now also creates no reflog (card 13) and refuses linked git files before the records lock (card 8). The overview's card 2 index line also omits the reflog switch.

3. **LOW** — `03-gitrepo-own-branch-plumbing.md`, the leased push under held locks. It updates `HoldRemoteRefs`'s doc comment only, but the new transfer under the lock also falsifies other text:
   - `internal/gitrepo/doc.go`: "Push methods transfer outside the lock"
   - the `push.go` header: every push goes out in the round and sends outside the remote-refs lock
   - the `remoterefslock.go` header: "A push's transfer writes none and runs outside it"

   The card's `doc.go` paragraph should name the exception, and the two file headers should be updated with it.

No tool calls made; no throwaway repository created.
