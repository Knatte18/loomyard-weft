```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's moves and cuts force outside the lines it touches, and whether each such member is left right.

**Per change, the affected set:**

- **`orchrole.OnDemand` gains five files** (`orchrole.go:61-79`). Covered.
  - `prompt.go:141`, `:213` and `:230` range over the map.
  - `prompt_test.go:177-196` checks each file's heading, that no marker is left and that the role names the file. `prompt_test.go:307-314` checks each file is listed once.
  - `contracts/stencils/registry_test.go:29` and `markers_test.go:38` cover them too.
  - All five new files open with a leading comment and a `# ` heading, carry no `{{`, and are each listed once at `orch-role.md:39-50`.
- **Moved headings** ("A raddle split's approval", "A run's pull request", the stop-fork passages, "Moving a running task"). Covered.
  - No stencil, doc, pattern file or Go code outside the new files names them.
  - `autonomy-answerer.md:47` says only that a raddle split's approval is the orch's, which still holds.
  - `role-raddle-split.md:23` now says "answer it by this file", which matches its new home.
  - The only autonomy forward is `autonomy-kind-question.md`, and it names no role section.
- **Cross-references into the main file from on-demand files.** All resolve.
  - `role-run-calls.md:109` names Investigating a stop, still at `orch-role.md:159`.
  - `role-run-calls.md:130` names Messaging, still at `:314`.
  - `role-run-calls.md:178` names "the role's board section"; `orch-role.md:271-274` still holds the decision-note rule.
  - `role-run-calls.md:164` names the run loop.
- **Cut rules, checked against where the orch loads them.** All covered.
  - `draft`: `ly:board` `SKILL.md:56`.
  - Queue order and moving a task only on the operator's word: `SKILL.md:204` and `:213`.
  - Motif, Sketch and raddle: `SKILL.md:74-77` and `:137-138`.
  - `project` field: `SKILL.md:23`.
  - `parked` only on the operator's word: `SKILL.md:34`.
  - Decision on an entry no run holds goes into its body: `board-policy` `SKILL.md:28`.
  - `land_notice` on for every task: `SKILL.md:291-292`.
  - Dobby starts runs: `orch-role.md:87`.
  - Orch-only rules go in the orch rules: `role-findings.md:34-35`.
  - Ruling after the scope closes: `role-run-calls.md:35-38`.
- **Orch note template** (`contracts/stencils/orch/orch-template-note.md`), which reads the moved open-fork rule. Not covered; finding 1.
- **`pattern/PATTERN-stencil-ownership.md`** describes on-demand files only generically, so it stays correct. Covered.
- **Research index and preamble** (`docs/research/README.md:507-508`; report preamble at `report.md:3-11`). Covered.
  - The preamble has the five fields, with `status: acted-on`.
  - The index outcome line does not open with a status word, as `PATTERN-research-preamble` requires for an acted-on study.
  - Python scripts beside reports have precedent (`setup.py`, `spend.py`, `forkcache.py`).
- **Declared PATTERN changes:** the directive declares none, so nothing is checked.
- **Commit messages:** `516576d1c` and `232472b34` carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.

**Findings:**

1. **MEDIUM**, class `design`, location `contracts/orchrole/orch-role.md:39`.
   - **Summary:** The rule "a slug named in the orch note whose report has not arrived after the cycle is read again as a new stop" now lives only in `role-stop-forks.md:19-20`. That file is listed only "before you send a stop to a fork, and when a fork's report arrives". A session resumed after a context cycle sends no fork and gets no report, because the fork went with the old session. Nothing therefore leads the resumed session to that rule.
   - The note template does not carry it either. `orch-template-note.md` only says "including any fork … left half done".
   - Before this change the rule sat in the always-loaded main file, so the move makes it unreachable at the event it serves.
   - **Fix:** extend the `role-stop-forks.md` line with "and when you resume from an orch note that names an open fork, or write one at a context cycle". The alternative is to keep that one sentence in the main file's Investigating a stop.
   - **Evidence:** `orch-role.md:39`; `role-stop-forks.md:19-20`; `contracts/stencils/orch/orch-template-note.md:9-11`.

No throwaway repository was created.

Tool calls:
1. Grep for moved and cut section names across `internal`, `contracts`, `plugins`, `docs` and `pattern`: the context had only searched production Go and a narrower set of headings.
2. Grep of autonomy stencils, tests that assert role prose, and docs listing on-demand files: none of these were read in the manifest.
3. Grep for raddle and split in the autonomy stencils, and a directory listing: to find a forward that names the moved raddle section.
4. Read of `autonomy-kind-question.md` and `autonomy-question-narrow.md`, plus a grep for orch-note references: to check the "answer it by this section" chain and the stencils that use the orch note.
5. Read of `orch-template-note.md` and `PATTERN-stencil-ownership.md`: to check whether the note template carries the open-fork rule, and how the pattern describes on-demand files.
