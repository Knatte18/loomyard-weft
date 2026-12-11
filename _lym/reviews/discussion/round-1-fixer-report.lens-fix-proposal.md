```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the reviewer proposals that the fixer applied as proposed.

Two findings.

**1. [MEDIUM] D6's last bullet gets the 30-day reflog bound wrong (F7's proposal)**
- Changed text: "the entry the verdict reads survives until a full gc 30 days after the fetch that moved past it … So a Bolt that first runs D6 later than that keeps today's diverged path."
- Summary: the expiry age counts from the timestamp of the entry itself, the fetch that recorded T, not from the later fetch that moved past it. So on a Bolt whose T entry is already more than 30 days old, the entry goes at the first full gc after the forced fetch. That Bolt's realign then fails at once, not 30 days later.
- Evidence: I built a throwaway repo with a tracking-ref entry for A recorded 40 days ago, then moved the ref to an unrelated B just now. `git reflog expire --expire=never --expire-unreachable=30.days.ago` dropped the A entry immediately; only the "forced" entry stayed.
- Fix: the bound should read "30 days after the fetch that recorded the last-held tip". A board that origin has not moved for 30 days loses the entry at the first gc after the squash reaches it.

**2. [MEDIUM] D7 expires `refs/remotes/origin/HEAD` in both layouts, but its reasoning holds only in the two-repository layout (F2's proposal)**
- Changed text: "`refs/remotes/origin/HEAD` keeps its own reflog of the tracking ref's moves", and the expiry list that names it.
- Summary: in a one-repository hub the board lives at origin's `refs/lym/heads/main` (Scope). There, `origin/HEAD` follows origin's default branch, the code branch, not the board's tracking ref. Expiring its unreachable entries frees no board history and drops code-branch reflog entries for no gain.
- Evidence: Scope line 13 (board at origin's `refs/lym/heads/main` in a one-repository hub), and the Constraint that "Fabric reads the board branch's origin ref through the layout's namespace". The 20,036-entry pin comes from the two-repository `loomyard-weft` store.
- Fix: name `origin/HEAD`'s reflog only where it is a symref to the board's tracking ref, i.e. the two-repository layout. Or expire the symref that points at the board tracking ref, whichever ref that is.

The other proposals hold:
- **F1:** the full-reflog read finds T on the squashing machine and on idle machines.
- **F5:** after step 1's push nothing is owed, so the pull only fast-forwards or meets D6.
- **F6, F10:** together they cover author, committer and dates.
- **F8, F11:** the twin and folded-day moves never drop a local commit.
- **F12:** the first attempt of each day still writes a line.
- **F13:** the dobby has a `RecordEvents` seam (`internal/dobbyengine/loop.go:201`).
- **F3, F4, F14, F15:** consistent with `housekeeping.go`.

Throwaway repository created and removed: `.scratch/gitcheck-fix-proposal`.

Tool calls beyond my context:
- One Bash call built the throwaway repo to test which entry timestamp `--expire-unreachable` reads, and grepped `internal/dobbyengine/loop.go` and `start.go` for an event-recording seam. My context had neither git's expiry semantics nor the dobby's `Deps` fields.
- One Bash call removed that throwaway repo by its literal path.
