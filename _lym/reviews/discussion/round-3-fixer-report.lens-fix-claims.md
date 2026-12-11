```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims in the D4 and D6 sentences the fix added against the code at HEAD.

**[MEDIUM] D4's pause sentence is wrong for a halt stamped `settle: operator`.**
- **Changed text:** D4, first bullet: "No reminder goes while a pause record covers the run, since `holdKnockOffs` drops a held run's stall posts (`knockoff.go:443-463`)."
- **Problem:** the sentence sits under the whole bullet, so it also covers the `settle: operator` halt post. That post keeps being reminded of while a pause covers the run.
- **Evidence:**
  - `holdKnockOffs` drops only posts whose key matches a stall (`knockoff.go:457-461`).
  - Line 399 then sets `next.Posts = openPosts(recorded.Posts, next.Stalls, haltKey)` whether or not a pause covers the run.
  - `openPosts` keeps a post with no matching stall while `post.Key == haltKey` (`knockoff.go:482`).
  - The operator-halt post is keyed `haltKey` (`:404`) and no stall carries that key, because only a `settle: orch` halt makes a halt stall (`:522-527`).
  - So the post stays in `KnockOffPost`. `openKnockOffs` and `remindOfKnockOffs` keep reminding of it while the run is paused (`waitreminder.go:68-75`, `:239-258`).
- **Correct form:** the pause sentence covers only the stall posts. Its text and its citation of `holdKnockOffs` say so already; the placement is what misleads.

**[LOW] "Such a stall includes a halt the orch settles, stamped `settle: orch` or unstamped (`knockoff.go:494-528`)" overstates the unstamped case.**
- **Problem:** an unstamped halt gives an unsettled-halt stall only while nothing is working to settle it. While a driver lock or a live arbiter strand is present, no stall exists, so the dobby makes no post and sends no reminder.
- **Evidence:** `stopstall.go:106-109` returns no stalls when `settlingLive` reports live. The unsettled stall is built at `stopstall.go:115-117`, which the cited span `knockoff.go:494-528` does not cover.

Other claims checked, all hold:
- Stall posts happen only at `full`: `ActionKnockOff` reads none/none/lym (`actions.go:355-358`), gated at `knockoff.go:660`.
- "not slowness alone": `slowKind` is idle or overrun only (`runstall.go:333-335`).
- The chase must have stood `halt_chase_min`: `knockoff.go:660`.
- The `settle: operator` post: `:400-404`.
- Reminders only while the presence is slack: `waitreminder.go:196-205`.
- The wait rows: `dobbydeps.go:904`.
- `held`, `split ready` and `merge ready` lines are never recorded: the only `KnockOffPost` appends are `:404` and `:670`.

No throwaway repositories were created.

Further tool calls:
1. Read `readStopStall`, `remindOfWaits`/`remindOfKnockOffs` and grepped `ActionKnockOff`: the context lacked how an unstamped halt becomes a stall, how reminders are gated, and the knock-off cells.
2. Read the `ActionKnockOff` cells in `actions.go` and the head of `settlingLive`: the context lacked the cell values and the settling condition.
