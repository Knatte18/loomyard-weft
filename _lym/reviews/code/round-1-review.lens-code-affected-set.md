```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **Default transcript roots, and `PROJECTS` as a colon list** (`retro.sh:22-43`)
   - The script header and the integration test's environment are covered.
   - The `retro-template-task.md` path text is covered, except for finding 3.
   - The `docs/overview.md:1120` entry names no path and stays true.
   - `retroengine.ToolsDirRel` and `retro_test.go:238` pin only the command line, which is unchanged.
   - Scripts under `docs/research/**` have their own `PROJECTS` variable and do not call `retro.sh`. They are records of past studies and are not rewritten.
   - No PATTERN entry or `pattern/` file names the script.
2. **Exit 1 when no transcript is found**
   - The only caller is the retro agent, through the stencil. Its line 25 ("When a script fails, say so in the report with its error…") handles this.
   - No Go code runs the script. The test covers the exit.
3. **`cost` is null in `sessions.jsonl` and `usage.jsonl`**
   - The readers are `figures.jq` (Runs and Producers tables) and the test's `session` struct, both updated.
   - A search found no other reader of these files. Committed tables of past retros are records.
4. **`missing.jsonl` text "transcript (Claude Code layout)"**
   - `figures.jq:81` prints it unchanged, and the test and header are updated.
5. **Whole fork id in `figures.md`**
   - All four tables that print a session, and the outliers column, use `shown_id`.
   - The stencil's naming rule is updated.
   - The naming sentences in the two past reports describe those reports and stay.
6. **One `git show` for all usage records**
   - `usage.jsonl` keeps its shape and its order. Covered.
7. **Study outcome in the report and index**
   - The two agree and both open with `open`. Not covered: finding 1.
   - `tools/forkaudit` is already absent from the tree, so the outcome leaves no stale part there.
8. **Commit messages**
   - There is no `Pattern-Departure:` trailer and none is needed. Not covered: finding 2.
9. **Declared PATTERN changes**
   - None are declared and none are in the diff.

**Findings**

1. **BLOCKING, class consistency:** `docs/research/retro/retro-20261223-153109/report.md:9` and `docs/research/README.md:489`.
   - **Summary:** The outcome says proposal 1 is acted on but gives no landing commit or slug.
   - **Evidence:** `docs/research/README.md` ("The report preamble") defines `outcome` as "what was done because of the study, each item with its landing commit or slug". `PATTERN-research-preamble` says "The index defines each field". The neighbouring entry at `README.md:487` cites its commits.
   - **Severity:** BLOCKING only because the directive makes every constraint violation so. The practical harm is low.
   - **Fix:** Name `658db8da8` or the slug `retro-reads-every-account` in the report's outcome. The index entry may be shorter, but should match.

2. **MEDIUM, class consistency:** commits `658db8da8` and `5edcdbc6b`.
   - **Summary:** No commit in the range carries a `Root-Cause:` trailer, though the board entry asks to fix a defect: the script misses transcripts and still exits 0.
   - **Evidence:** The `git log` output of the range shows no trailers, and `decision-record.md:4` states the fault. The rubric's "Root cause of a bug fix" makes this a finding. The entry's label is `enhancement`, which the handler may weigh.
   - **Fix:** Add the trailer on a new commit, since amending is refused. It should name the single hard-coded transcript root and the missing check for an empty result.

3. **LOW, class design:** `contracts/stencils/retro/retro-template-task.md:33-36`.
   - **Summary:** The stencil says a run's sessions can be split over accounts, but not that one session can lie under two of them, with the newest copy the one `figures.md` counts. An agent that opens the older copy reads a truncated transcript and may not find the turn `figures.md` names.
   - **Evidence:** `retro.sh:16` and `:68-75` pick the newest copy. `CarryTranscript` in `internal/shuttleengine/claudeengine/resume.go` copies a resumed session and leaves the source in place.
   - **Fix:** Add one clause: when several accounts hold the session, read the most recently written copy.

**Tool calls**

1. One combined search. It looked for other readers of `PROJECTS`, `~/.claude/projects`, the "first eight" naming rule and `retro.sh` across docs, PATTERN files, contracts and Go code. It also checked whether `tools/forkaudit` exists, and whether earlier commits use the `Root-Cause:` trailer. The inherited context had only searched for the script's own file names.

I created no throwaway repository.
