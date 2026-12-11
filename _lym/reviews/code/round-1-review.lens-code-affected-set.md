```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. `Run.saveState` removed and replaced by `Run.updateState`.
   - Production callers in `dialog.go`, `editloop.go`, `hold.go`, `relaunch.go`, `run.go` and `wait.go` were all converted. Covered.
   - No `saveState` reference is left in `internal/shuttleengine`, `cmd`, `docs` or `pattern`. The `saveState` hits in `internal/loomshed/gates_test.go` and `internal/webstercli/reset_test.go` are unrelated local helpers. Covered.
   - Doc comments that said a failed write restores the previous value (`persistDialogNotifiedOffset`, `persistEditLoopNotifiedOffset`) were updated. `setOperatorHoldReminded` and `setAPIContinued` still say a failed write leaves the previous value, which is still true. Covered.
   - The `finalize` doc comment's mention of `saveRunState` was updated. Covered.
2. `reconstruct` now writes only the pid, through `updateRunState`. The callers are Attach's paths into `reconstruct`, and the call signature is unchanged. Covered.
3. `typePendingPrompt` now writes only the prompt offset. Callers `DeliverPendingPrompt` and `retypeLostPrompt` are unaffected. Covered.
4. `run.go` shrinks from 1911 to 1906 lines. This is listed in the ratchet in `cmd/lym/filelength_test.go`, whose `run.go` entry still reads 1911. Not covered.
5. `wait.go` stays at 2206 lines, the same as its ratchet entry. Covered.
6. The diff fixes the filed fault `shuttle-run-record-stale-save`, which `docs/research/bug-hunt-sessions.md` lists. That study's yaml preamble outcome and its `docs/research/README.md` index entry are not updated. Not covered.
7. Commit messages: there is one commit, `dfa5646ed`. It carries `Root-Cause:` and no `Pattern-Departure:` or `Loosened-Check:` trailer, and no test check was loosened. Nothing applies.
8. Stencils and declared PATTERN changes: the diff touches no stencil and declares no PATTERN change. Nothing applies.

**Findings**

1. BLOCKING, class `consistency`. Location: `cmd/lym/filelength_test.go:54`.
   - Summary: the diff shrinks `internal/shuttleengine/run.go` from 1911 to 1906 lines and leaves its ratchet entry at 1911. `PATTERN-file-length` says "A change that shrinks a listed file lowers its entry to the new count", and the guard fails for an entry whose file shrank below it.
   - Evidence: `cmd/lym/filelength_test.go:54` holds `"internal/shuttleengine/run.go": 1911,`. `wc -l` gives 1906 at HEAD and 1911 at base `426182d72`. The rule is at `pattern/PATTERN-file-length.md:8-9` and `:17`.
   - Fix: lower the entry to 1906.
2. BLOCKING, class `consistency`. Location: `docs/research/bug-hunt-sessions.md:3-10` and `docs/research/README.md:64-65`.
   - Summary: the diff fixes the study's filed fault `shuttle-run-record-stale-save`, listed at `docs/research/bug-hunt-sessions.md:47`. It does not update the study's preamble `outcome` or its index entry. `PATTERN-research-preamble` says "A change that acts on a study … updates the report's preamble and its index entry in the same change".
   - Evidence: the preamble outcome at `docs/research/bug-hunt-sessions.md:8-9` names three fixed faults, and this one is not among them. The index entry at `docs/research/README.md:65` matches that outcome. The rule is at `pattern/PATTERN-research-preamble.md:20-21`.
   - Fix: add `shuttle-run-record-stale-save` to the fixed list in both the preamble outcome and the index outcome, with the counts adjusted from three fixed and nine open to four and eight. Leave `status: open`.

I created no throwaway repositories.

**Tool calls**

1. A grep for leftover `saveState` references across `internal`, `cmd`, `docs` and `pattern`, plus `cmd/lym/filelength_test.go` lines 40–70. My context had only the grep line numbers of the ratchet entries, and no repo-wide search for the removed symbol.
2. `docs/research/bug-hunt-sessions.md` lines 1–30, its index entry in `docs/research/README.md`, and `pattern/PATTERN-research-preamble.md`. The first call showed the study lists this task's fault, and the manifest held none of these files.
