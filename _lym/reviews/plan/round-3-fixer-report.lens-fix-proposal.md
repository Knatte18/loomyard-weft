```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F17c, F19) through the fix-proposal lens.

**[MEDIUM] Overview clause drops a reaching input that card 18 names**
- Changed text: `_lym/plan/00-overview.md`, `### Decision: tests`, which now reads "a guard behind `hubDirectory.Startable` that another hub's outbound worker reaches only for an area hub no registry entry lists yet".
- Summary: the reviewer's proposed clause says the worker reaches the refusal "only" for an unlisted area hub. The card 18 text from the same proposal names a second input that reaches it: "and when the records cannot be opened". The overview and the card now disagree.
- Evidence: `hubDirectory.recorded` returns `false, nil` when `registryErr != nil` (`internal/creelcli/hubdirectory.go:99-100`). `Geometry` then derives a socket (`:122-123`), and `Startable` returns true (`:143-144`). So with unreadable records the worker builds a spawn for an area hub, and `spawnDaemon`'s refusal is the only thing that stops it.

**[LOW] The overview no longer names D7's refusal as closing the client paths**
- Changed text: the same overview clause. The proposal removed "and D7's refusal" from the list of what stands before the creel daemon's spawn refusal.
- Summary: card 18 still says the client paths (`hubClient`, `newGoClient`) are closed by `RootCheck` (card 17). The overview now lists only `Startable`, so the summary of what guards `spawnDaemon` is incomplete next to the card.
- Evidence: card 18's line "the client paths (`hubClient`, `newGoClient`) by `RootCheck` (card 17)".

F19's proposal holds:
- `OpenBeneath(root, rel string, flags int, mode uint32)` accepts `O_RDONLY|O_DIRECTORY` (card 5).
- `fswatch.Watch` filters events by `filepath.Base(raw.Name)`, so a `/proc/self/fd/&lt;n&gt;` directory path still matches the forwarding file's base name.
- The in-area `WriteForwarding` creates the directory (`forwarding.go:56`) before any orch's button is on.
- If an agent swaps the directory out later, the held descriptor watches the old inode. A path-based watch already behaved that way, so the fix makes nothing worse.

Throwaway repositories created: none.

Tool calls:
1. `grep` in `internal/areaengine` for the `OpenBeneath` and `IsAreaHub` signatures, to check the proposed flags. It found nothing because neither exists yet; my context did not show they were plan-only.
2. `grep` in `_lym/plan` for `OpenBeneath` and `IsAreaHub`, for their planned signatures (card 5, card 2), which my context lacked.
