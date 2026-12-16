```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change: the affected set I found, covered or not**

- **Triage guard, `internal/boardengine/triageguard.go`** (create write takes a note waiting on a task; new `Releases` release write; `triageWrites` wording):
  - `internal/boardengine/doc.go` is covered.
  - The guard's own refusals are covered and each names a way forward (PATTERN-refusal-way-forward).
  - `internal/boardengine/triageguard_test.go` is covered.
  - `internal/retrocli/cli.go:10` is NOT covered: it still says the strand is bounded to its record's "two writes".
- **Release-draft and triage-agent-darn rows, `internal/stopclass/actions.go`**: `docs/overview.md` autonomy table is covered (the gate's renderer test holds it). The orch role does not restate any cell.
- **Agent prompt and stencil** (`triageagent.go` release write, `beam-template-triage-agent.md`): covered. The stencil, the prompt constant and the guard agree.
- **Orch-side texts for waiting notes and release `depends_on`**:
  - `contracts/orchrole/role-triage.md` is covered.
  - `contracts/stencils/autonomy/autonomy-kind-triage.md` is NOT covered.
  - `README.md:80-83` is NOT covered.
  - `internal/heddleengine/glossary.md:17` is NOT covered.
- **Settle line** (names the tasks released, asks nothing, no longer forced past batching):
  - `dobbyengine/doc.go` is covered.
  - `docs/overview.md` is covered.
  - `triageagent_test.go` is covered.
  - `autonomy-kind-triage.md` ("Where the line asks you to release…") still fits, because a hand-on still asks.
- **Rename `orchReleases` → `triageReleases`**: no stale callers. `triage.go:426` still uses the local `orchReleasesAt`, and that name is accurate.
- **Commit trailers**: both commits carry `Root-Cause:`. No `Pattern-Departure:` trailers, and the directive declares no PATTERN changes.

**Findings**

1. **MEDIUM, consistency.** `contracts/stencils/autonomy/autonomy-kind-triage.md:16`.
   - This is the autonomy module's triage instruction to the orch. Its release rule still sets `depends_on` only to "every wait its notes' items name". It never adds the entries the notes' own `depends_on` name.
   - It also never says a note waiting on an open task joins a group while a note waiting on a note stays a note.
   - `role-triage.md` gained both rules in this diff (diff 001, lines 77 and 98-99), so the two orch-facing texts now disagree.
   - Without the fix, a task the orch makes from a waiting note through this path is released without that wait.
   - Evidence: `autonomy-kind-triage.md` lines 3-4 and 16.

2. **MEDIUM, consistency.** `README.md:80-83`.
   - Line 80 still says "at `full` a triage agent drafts tasks from them, and the orch decides which to release".
   - Line 83 still says "The triage agent leaves a note that depends on another entry out of these groups".
   - Both contradict the diff: at full the agent releases its own tasks, and only a note waiting on a note stays out.
   - Evidence: `README.md:80` and `README.md:83`.

3. **LOW, consistency.** `internal/retrocli/cli.go:10`.
   - The package doc says "The triage agent's strand is bounded to its record's two writes".
   - The diff renamed this throughout boardengine to "the writes its record opens", and the record can now open a third write.
   - Evidence: `internal/retrocli/cli.go:10`.

4. **LOW, consistency.** `internal/heddleengine/glossary.md:17`.
   - The "triage agent" entry says it "bundles the notes into draft darn or motif tasks … and hands the rest to the orch".
   - Where `release-draft` gives the release, the agent now releases its tasks itself.
   - Evidence: `internal/heddleengine/glossary.md:17`.

I created no throwaway repository.

**Tool calls**

1. Grep for stale wording ("orchReleases", "two writes", "releasing none", "carries depends_on", "never batched") across `.go`, `.md` and `.yaml`: my context held no repository-wide search for leftovers of the changed names and wording.
2. List of files naming the triage agent, plus `retrocli/cli.go` head, `board-policy.md` and `orch-role.md` triage lines: to find the docs and stencils that describe the changed behaviour, which the manifest did not include.
3. Grep of the triage passages in the README, glossary, autonomy stencil, beamcli, state, hubevents, reportcli and boardcli files for draft, release and wait wording: to narrow those files to the passages the change affects.
4. Read of `README.md:76-86` and `contracts/stencils/autonomy/autonomy-kind-triage.md`: to read the two passages that grep flagged in full.
