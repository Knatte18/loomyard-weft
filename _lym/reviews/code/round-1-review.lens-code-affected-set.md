```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each changed signature, record shape, behaviour and doc, find what reads or describes it, and check whether the diff left any of it wrong.

**Affected set, per change**

1. **`tick` no longer returns the tidy step's error, and the new `tidyFailures` episode logs it** (`loop.go:930-934`, field at `loop.go:496`).
   - The `tick` doc comment at `loop.go:840` is updated. Covered.
   - The tidy section of `doc.go:586-587` gains the retry bullet. Covered.
   - `doc.go:694` (no tidy step while the catch-up is owed) and `doc.go:633` (a landing waits on a tidy agent in flight) stay true. Covered.
   - `settleTidy`'s doc (`tidy.go:363`) says a failed notice is retried on the next tick, which holds now that the error no longer ends the tick. Covered.
   - `requirePosted` (`beamcli/dobbydeps.go:128-137`) is unchanged and still feeds the error in. Covered.
   - In `loop_worktreegone_test.go:135-197`, the board-tidy log assertions concern the gone-worktree path, which the diff does not touch. Unaffected.
   - The tidy stencils (`contracts/stencils/beam/beam-template-board-tidy.md` and its fragments) describe the agent, not the tick. Unaffected.
2. **`LandState` gains `ParentElsewhere` (`parent_elsewhere`), and `landBeam`'s gates change** (`state.go:107-114`, `land.go:112,126,131-134`).
   - All readers sit in `dobbyengine`: `landStepOf`, `setLandStep`, `recordLand`, `postLandNotice` and `land_test.go:165`. The grep found no reader outside the package. Covered.
   - The JSON key is additive with `omitempty`. A binary without the field ignores it and reads the step as closed, which is the old behaviour. `PATTERN-tolerant-records` holds.
   - Comments are updated: the `recordLand` doc, the `landBeam` doc, and the `LandState` doc in `state.go`. The landing section of `doc.go:230-232` gains a bullet. Covered.
   - The `doc.go:221` bullet on a passing reading with no closed episode stays true, since the next bullet narrows it for an owned parent. Covered.
   - `adoptcli/adopt.go:379,425` has its own owner wording for the adopt outcome, not the dobby notice. Unaffected.
3. **`OwedWatchLine` gains `Before` (`before`), and `postWatchLines` restores it on a drop** (`runwatch.go:86-87,217,382-386`).
   - Readers of `Watches` or `Owed` outside `runwatch.go` are `donerun.go:52,85`, which read only `len(Owed)` and the entry; `donerun_test.go:124-125` builds lines without `Before`, which is valid. `gatehold_test.go:172` reads `GateHolds`. All covered.
   - The `postWatchLines` doc and the run-watch section of `doc.go:550-551` are updated. Covered.
   - `doc.go:279` is the run-notices "dropped after three" rule, a different mechanism the diff does not touch. Unaffected.
4. **Research study outcome** (`docs/research/README.md:65`, `docs/research/bug-hunt-sessions.md:9-10`).
   - The preamble's `outcome` and the index entry are both updated and the status stays `open`, so the index entry still opens with the status. The rest of the report is untouched. `PATTERN-research-preamble` holds.
   - The three slugs are the study's own filed-fault table (`bug-hunt-sessions.md:46,49,56`). A sibling index entry (`README.md:61`) names fixed slugs the same way. These are names the repository holds as its own subject, so the "Names of the tooling" rule does not apply.
5. **Commits, PATTERN and stencils**
   - No commit in the range carries a `Pattern-Departure:` trailer.
   - The three fix commits each carry a `Root-Cause:` trailer.
   - This round's directive declares no PATTERN changes, and the diff touches no `PATTERN.md` or `pattern/` file.
   - The diff changes no stencil.

**Findings**

None. Every member of the affected set is either updated by the diff or still true as it stands.

**Tool calls**
1. A grep of the study body and index outcomes, plus `doc.go:205-240` and `doc.go:535-552`: the manifest held neither the study body nor the `doc.go` context around the diff's hunks.
2. A repo-wide grep for docs and stencils on the changed behaviours, plus a read of `pattern/PATTERN-research-preamble.md`: the manifest held neither the docs outside `dobbyengine` nor the background file.
3. A grep of the candidate files from call 2 for the changed wording: to tell real describers of the behaviour from incidental matches.
4. A grep for readers of `Watches`, `OwedWatchLine` and `LandState` outside the changed files, plus PATTERN entries naming the dobby: the manifest had no readers of the changed record shapes.

I created no throwaway repositories.
