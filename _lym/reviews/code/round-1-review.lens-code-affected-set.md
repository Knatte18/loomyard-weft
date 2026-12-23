```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, meaning what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **Default transcript roots, `PROJECTS` as a colon-separated list**
   - Covered: the `retro.sh` header, the stencil's transcript path (`retro-template-task.md:33-35`) and the integration test's environment.
   - No other file in the repository sets or documents this `PROJECTS`.
   - `docs/overview.md:1120` says only "over the runs' records and transcripts", so it still holds.
   - `tools/tokencount` and `internal/shuttleengine/claudeengine` do not use the script.
2. **Exit 1 when no named run has a transcript**
   - The only caller is the retro task's writer, through the stencil.
   - The stencil's line "When a script fails, say so in the report with its error, and work from the figures the others gave" already covers the new exit.
   - Covered: header, error message and test.
3. **`missing.jsonl` text, now `transcript (Claude Code layout)`**
   - Its readers are the "Missing records" section of `figures.jq`, which prints it verbatim, and the test. Both are covered.
4. **Null `cost` in `sessions.jsonl` and `usage.jsonl`**
   - Its readers are `figures.jq` (Runs table, producers' median and outliers) and the test struct and rows. All are covered.
   - No Go code reads these files. Saved outputs beside earlier reports are point-in-time records, so they stay as they are.
5. **`figures.md`: `unpriced`, `+ unpriced`, `-`, and whole fork ids**
   - The stencil's proposal rule now names a session "as `figures.md` names it". Covered.
   - Section 4 of the stencil only cuts figures, so it is unaffected.
   - Earlier reports describe their own naming and stay unchanged under `PATTERN-research-preamble`.
6. **One `git show` for all usage records**
   - The output shape is unchanged, and the test's `usage.jsonl` rows cover it.
7. **Stencil text**
   - `TestPlan_BodyFillsTheShippedStencil` (`internal/retroengine/retro_test.go`) asserts only the runs, the command line and the report path. It is unaffected.
   - No other rule of the stencil is dropped or weakened.
   - There is no golden copy of the stencil. `stencils.go` embeds it by path.
8. **Research preamble and index entry**
   - Both are updated in the same change, and the status and opening word agree. The outcome's content is not fully covered: see finding 1.
9. **Rule documents**
   - No PATTERN entry or `pattern/` file describes the script.
   - No PATTERN changes are declared, so none are missing.
   - Neither commit carries a `Pattern-Departure:` trailer, and none is needed.
   - `tools/forkaudit` no longer exists in the tree, so nothing there is left stale.

**Findings**

1. **LOW, consistency**: `docs/research/README.md:489` and `docs/research/retro/retro-20261223-153109/report.md:9`
   - Summary: the new outcome says proposal 1 is acted on but names neither a landing commit nor a slug, which the index's own definition of `outcome` requires.
   - Evidence: `docs/research/README.md:28` reads "what was done because of the study, each item with its landing commit or slug".
   - Fix: name the slug `retro-reads-every-account` beside proposal 1 in the report's preamble. Naming it in the index entry too keeps the two alike, though line 35 lets the index be shorter.

Outside my lens: neither commit message carries a `Root-Cause:` trailer. The handler may want to weigh that against the rubric's bug-fix bullet.

**Tool calls (2)**
- A search for `PROJECTS`, the old `missing.jsonl` text, `.claude/projects` and `unpriced`, plus the index's outcome lines and `tools/forkaudit`. My context lacked other users of those strings and the index's definition of `outcome`.
- `internal/retroengine/retro_test.go` lines 150-290, plus a search for users of the stencil's name. My context held only one line of the test that renders the stencil.

I created no throwaway repository.
