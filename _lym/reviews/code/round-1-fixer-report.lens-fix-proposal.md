```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (F1 to F4).

**1. MEDIUM: F1, `status: acted-on` in the preamble of `docs/research/goal-driven-research.md`, and the matching index entry in `docs/research/README.md`**
The proposal marks the whole study as acted on, although only gap 9, the smallest side item, was built.
- The study asks what a set of agents needs to work for hours towards a goal. Its goal checks, evaluator, rounds, limits and auto-for-beam gaps are all untouched.
- The index keeps partly acted-on studies `open` and names the done part. Examples: `retro-20261223-153109` ("open; proposal 1 is acted on…"), `finalize-webster-gate-time`, `bench-tier-times-neve-septim` and `run-time-savings-study`.
- A reader who sees `acted-on`, with no status word opening the index outcome, would take the study as dealt with.
- `PATTERN-research-preamble` asks only that the preamble and index entry be updated, not that the status flip.
- The sound change is to keep `status: open` and open both outcomes with "open; gap 9 is acted on: …".
- Some `acted-on` entries do end with "… is still open", but there the main recommendation was carried out.

**2. MEDIUM: F1, the outcome text in both files**
The outcome names neither a landing commit nor a slug. The reviewer's text had `(run-note-default-project)`, and the fix dropped it.
- `docs/research/README.md:28` defines `outcome` as "what was done because of the study, each item with its landing commit or slug".
- A task slug in this field is an established repository convention, so naming it here is what the field asks for.
- The fix can cite the slug. If the parent holds that the tooling-name rule forbids it, the fixer-report should record the conflict.

**3. LOW: F2, the added line in `contracts/stencils/loom/loom-fragment-run-limits.md`**
The exception list misses one case where the note stays in the root.
- `hubRunSlug` (`internal/boardengine/taskguard.go:119-121`) returns no slug when the agent name's shortname is not the board hub's.
- So a run filing a note on a sandbox hub it owns gets no default project, although the same fragment describes such cross-hub writes (`creel.sandbox_hubs`).
- The fragment's "goes into the project of the run's task" is then false for that write, and neither listed exception covers it.
- A short qualifier such as "on the board of the run's own hub" would close it.

**F3 and F4:** no findings on the proposals. F3's sentence holds for both `upsert-batch` and `merge`, since both join `ProjectNotice`, and the help cap guard passed.

Tool calls (3 of 6; no throwaway repository created):
- grep of the `docs/research/README.md` header lines, plus a `placeRunNotes` grep that printed nothing: my context held only the index entries, not the field definitions.
- Read `docs/research/README.md:19-32`: the definition of `outcome` was not in my context.
- grep of `internal/boardengine` for `placeRunNotes` and `hubRunSlug`: the shortname check was not in my context.
