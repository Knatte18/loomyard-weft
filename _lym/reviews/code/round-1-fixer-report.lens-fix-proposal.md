```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the one finding fixed as proposed, F1, which changed the blast radius to `landing`.

Unchecked sets: none.

**[MEDIUM] `_lym/landing/summary.md`, `## Merge danger`, `**Blast radius:** landing`**
The proposed word still names less than the change can break.

F1's premise is that the blast radius must cover every record that `ProcessAlive` judges. The rubric asks for the one word that covers what the diff can break (`loom-rubric-code-review.md:145-146`). `landing` covers only the parent lock and the landing queue. A wrong liveness answer also breaks these, none of which is landing:
- **Fabric moves:** `fabricengine/moverecord.go:75`, where `recordNamesLiveHolder` decides the stop for a weft worktree.
- **Pair teardown:** `pairteardown/skip.go:198`, where `pauserecord.ListWaiting` decides the wait records that teardown skips.
- **Tender net ops:** `tendercli/deps.go:123`, through `pauserecord.ListNetOps`.
- **Hibernate:** `hibernatecli/deps.go:115`, where `Alive` decides whether hibernation waits on a session.

The review's own Issue lists these callers but proposes only `landing`. One concrete case: a zombie-liveness misread lets hibernate go ahead while a session is still running, or blocks a fabric move, and neither touches landing.

Suggested change: a single word wide enough to cover lock, queue, move, wait and pause records, such as `hub` or `liveness`. The validator accepts any single word (`summaryparser/description.go:61`).

Tool calls:
1. Grepped `internal` for the blast radius rule. My context lacked the validator's one-word rule.
2. Grepped the docs and stencils for the blast radius definition. My context lacked how a blast radius word is chosen.
3. Read the blast radius rule in `loom-rubric-code-review.md`. My context lacked the rubric text.
4. Read the `ProcessAlive` call sites in fabricengine, hibernatecli, pairteardown and tendercli. My context had only their file names, not what each decides.

I created no throwaway repositories.
