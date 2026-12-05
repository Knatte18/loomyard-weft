```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case, passing each step the data the step before it actually produces.

**Findings**

- **BLOCKING, D5 against D4: the guard refuses the agent's own steps, so every bundle escalates.**
  - Case: a bundle of listed notes A and B, with A kept.
  - D4 follows the steps in `role-triage.md`. First comes `lym board merge`, with `remove_slugs:[B]` and an `upsert` of A. That upsert rewrites A's body and labels while A is still a note. D5 lets the agent remove a listed note "into another note of its listing", but it lets it set body and labels only on the task it promotes. So the merge write's edit of a still-note A is refused.
  - The next step is `lym board promote --recipe darn`. `cli.go` (promote, around lines 220-245) shows that promote takes `--recipe`, `--account` and `depends_on`, but no profile. So the promote write leaves the profile empty or as the note had it. D5 requires "profile `light` or `solid`", so the promote write is refused too. Setting the profile on the note first is also refused, because it edits a note.
  - End state: no task is made, and every line escalates to the orch. That misses D1's purpose.
  - Fix: D5 should name the write sequence it accepts. One way: the merge may edit the kept listed note's body and labels; the promote may leave the profile empty; a later upsert may set the profile to `light` or `solid` on a task it promoted. The other way: require one merge write that carries `kind:task`, recipe, profile and optionally `set_status`, and drop D4's separate promote step.
- **MEDIUM, D5's release: two writes can release a live-project member past the guard.**
  - Case: the agent promotes a listed note whose project is P, and P is live and not done.
  - D5 allows the task to "keep its own" project and refuses a project release. A release is allowed only for a task in no project or a done project. But nothing ties the project the agent sets in one write to the release check in a later write.
  - That gap is fine as written. The real hole is the order of writes: if the agent first sets the project to none, which D5 does not list as allowed or refused, then releases, it gets past the bound.
  - Fix: state explicitly that clearing a project is refused unless the kept note had none.
- **LOW, D1: the owed flag would clear on a line that never went.**
  - `postTriage` clears `LineOwed` once no line holding a fresh note has failed. A line at `full` held back because an agent is in flight is not a failure, so the owed flag clears while fresh notes wait.
  - Those notes are still sent on the next tick after the conclusion, because they stay fresh. So the effect is minor, but D1 should say that a held line keeps the owed flag.
- **LOW, D6: a hand-on line can re-list notes the agent marked `triage_skip`.**
  - The hand-on line is "re-rendered over the listed notes still notes". A note the agent marked `triage_skip` before it escalated is still a note, so it is re-listed to the orch.
  - Fix: re-render over the listed notes that `covered()` still selects.

**Walkthrough list**

- D1, a line at `full` with two fresh notes: met, apart from the owed-flag LOW.
- D2, `beam.triage_agent` left unset: it resolves to `sonnet` through `resolveModel` as `beam.piecer` does. Met.
- D3, the level does not read: the rows answer at `off`, which is `none`. Met.
- D4, a bundle of A and B: the steps are sound in themselves but blocked by D5. Not met.
- D5, merge, promote and release: not met, as the BLOCKING finding says.
- D6, an escalate after one task was released: met, apart from the re-render LOW.
- D7 and D8 are text changes: met.

**Tool calls**

- Read `internal/boardcli/cli.go`, the promote and merge help texts: my context held only the summary of the verbs' fields, not whether promote can set a profile or whether merge's upsert edits the kept note.
