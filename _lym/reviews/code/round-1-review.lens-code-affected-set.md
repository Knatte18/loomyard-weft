```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens for the review range 00a3da6d..HEAD.

**Affected set, per change**

1. **`judgeTriageCreate` passes a `title` change when `len(removed) > 0`** (`internal/boardengine/triageguard.go:227`).
   - Write path: there is one, `checkTriageStrand` called from `board.go:238`, which every write takes. The merge path is `Board.MergeTasks` (`board.go:494`). Covered.
   - Tests: `TestTriageStrandGuard` adds `MergeTitlingTheBundle` (passing row) and `TitleOfAGroupOfOne` (refused row, fragment "the title of", produced by the default refusal at `triageguard.go:232`). Covered.
   - Docs: `boardengine/doc.go:435` covers the triage strand section. The title statement at `doc.go:483` is about the Sketch and is unrelated. Covered.
   - Stencil `contracts/stencils/beam/beam-template-triage-agent.md`: step 4 (lines 42-43) still describes a bundle as merges followed by a separate promote. The new title rule passes only in the write that removes notes, so a title set in a separate promote would be refused. This is pre-existing text that the diff left alone, and it is now at odds with the rule. Not covered (finding 1).
2. **`triageWrites` wording** (`triageguard.go:73-74`).
   - Tests that read it: `TestTriageStrandGuard` rows with the fragment "lym board merge" (`triageguard_test.go:151,157,161`). The fragment is still present. Covered.
   - PATTERN-refusal-way-forward binds only `webster*`, `shed*` and `loom*`, and boardengine is outside them. The clause still opens "way forward:". Covered.
3. **`triageAgentWrites` prompt text** (`internal/dobbyengine/triageagent.go:75-77`).
   - Readers: `startTriageAgent` (`triageagent.go:221`) renders it into the `{{.writes}}` marker of the stencil. No dobbyengine test asserts this prose. `shuttleparity/producers_test.go:437` only renders the triage prompt. Covered.
   - The prompt still points to `lym board merge --help` (`boardcli/cli.go:1160-1182`). That help says the upsert takes the same fields as `lym board upsert` and states no title rule, so nothing in it is stale. Covered.
   - The `stopclass` action texts (`internal/stopclass/actions.go:310,315,348,353`) say nothing about titles. Covered.
4. **`dobbyengine/doc.go` triage agent bullet** (lines 935-936).
   - Agrees with the prompt and the guard. Covered.
   - `docs/skills.md:46,151` describe the orch-side `ly-triage` skill, which the strand guard does not bound. Not affected.
5. **Commit 44a651d6e: the line join in `dobbyengine/doc.go:919`.**
   - The file is now 1000 lines, so it meets the cap in PATTERN-file-length and is not in the ratchet. Covered.
   - Under the rubric, a comment's line breaks are never a finding. The joined clause after ", and otherwise" has no subject of its own, so no semantic break is required. Covered.
   - The commit message is covered under finding 2.
6. **Declared PATTERN changes:** the directive declares none, so nothing is raised.

**Findings**

1. LOW, consistency.
   - Location: `contracts/stencils/beam/beam-template-triage-agent.md:42`.
   - Summary: step 4 tells the agent to read the kept entry "after the merges and before the promote". That implies a separate promote write, but the title change (and any removal) passes only in the merge's own create write. An agent that sets the bundle's title in a later promote is refused with "the title of".
   - Evidence: `triageguard.go:185-186` (a removal needs a task made in the same write) and `triageguard.go:227` (title only when `len(removed) > 0`).
   - Fix: reword step 4 so the bundle's single `lym board merge` carries the task fields and the title, and the outsider check reads the entry after that write.
2. NIT, consistency.
   - Location: commit 44a651d6e.
   - Summary: the subject `fix: bring the dobbyengine package doc back within the file length cap` uses a `fix:` prefix that none of the base's last 400 subjects use. Prefixed subjects there name a package, such as `reed:` or `gatecli:`; the rest are capitalised imperative sentences. The commit also has no body.
   - Evidence: `git log --format=%s 00a3da6d -400`.
   - No written commit-message rule was found: `AGENTS.override.md` has none, and `contracts/specs/loom-plan-spec.md` covers trailers and plan subjects only. So this rests only on convention inferred from history.

No throwaway repositories were created.

Tool calls:
- grep of internal, contracts, docs, plugins and pattern for the old and new wording of the title statements, to find stale or duplicated statements beyond the manifest.
- grep for test files and the stopclass, spec and skill texts that read the triage writes, to find what asserts the changed prose.
- grep of `shuttleparity/producers_test.go` and a search of specs and docs for a commit-message rule, to check prompt-render tests and written commit rules.
- tally of prefixed commit subjects on the base, to establish the commit subject convention.
- second tally by prefix plus a grep of commit-message text in `loom-plan-spec.md`, to tell package prefixes from `fix:` and confirm there is no written subject rule.
