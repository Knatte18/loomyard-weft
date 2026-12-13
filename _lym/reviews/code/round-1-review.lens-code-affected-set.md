```yaml
lens: code-affected-set
outcome: reported
```

This fork applied the code-affected-set lens: what the diff's changes force outside the lines it touches.

## Per change: the affected set, covered or not

1. **Grouping rule in `contracts/orchrole/role-triage.md:26-27`** ("a group of one note as a task of its own, and a group of two or more as one bundle").
   - Line 16 ("otherwise you propose the bundles"), the `## When you propose the bundles` heading (56) and line 59 ("Propose each bundle to the operator"): **not covered**. Under the diff's own split a lone note is no longer a bundle, so below `full` nothing tells the orch to propose a lone note.
   - The line text `triageLine` (`internal/dobbyengine/triage.go:491`, "notes to propose to the operator as darn-task bundles"), sent below `full`: **not covered**, same gap.
   - `README.md:79` ("Below `full` the orch proposes bundles of them to you"): **not covered**, same gap.
   - Lines 42-43, 47 and 49 ("After the merges and before the promote, read the kept entry again", "project of the kept note", "naming the notes bundled"): worded only for a merge. A lone note goes through them with no merge and no kept note. **Partly covered**: line 23's first-read skip catches `outsider_text`.
   - Line 46 (profile `light` for one note): covered.
2. **Agent stencil step 3 in `contracts/stencils/beam/beam-template-triage-agent.md:39-40`.**
   - Step 4 (41-42, "After the merges and before the promote … leave the bundle a note") and step 6 (45, "kept note's project"): worded only for a bundle. The agent's own vocabulary is "create write", and a group of one has no merge or promote. **Not covered**, LOW.
   - Line 25, the `due` mark: still true. Covered.
   - Line 65 ("A refusal because a note is parked or carries depends_on is one to escalate"): now hit on the first line that lists a lone note carrying `depends_on`. Before, that happened only once, when the note came due. `covered()` (`triage.go:84-96`) does not exclude `depends_on`, and every line re-lists every covered note outside the held set (`triage.go:414-427`). So the agent escalates to the orch on every line until the dependency clears. Step 1 (33-34) does not tell the agent to leave such a note out. **Not covered.**
   - `contracts/stencils/stencils.go:755` (doc comment: "bundles the line's notes"): "bundle" is used as a verb, so it still reads true. Covered.
3. **`triageAgentWrites` darn text in `internal/dobbyengine/triageagent.go:72-77`.**
   - Board guard `internal/boardengine/triageguard.go:196-233`: an upsert of one note with kind, recipe, profile `light`, body and labels passes. Priority `normal` is stored empty (`internal/boardengine/task.go:327,374`), so that passes too. Covered.
   - `triageWrites` way forward (`triageguard.go:71-74`): consistent. Covered.
   - Tests asserting the old string: none found. Covered.
4. **`beam.triage_wait_h` wording** in `config.go:115-116,154-155`, `template.yaml:29`, `doc.go:910-911`, `docs/overview.md:2371-2372` and `README.md:81`.
   - Agrees with `postTriage` and `sweepCandidates` (`triage.go:424`, `:345`). `doc.go:886` and `:935-939` are unchanged and still true.
   - `docs/overview.md:2372` ("It never holds back a note a line lists: each package group on a line, a lone note too, becomes one task on that line"), `README.md:81` and `template.yaml:29` ("a note a line lists becomes a task on that line, alone or bundled") state this for every level. Below `full` (darn-from-triage row: operator / operator / lym) the line only asks for proposals. At every level, notes that stay notes (wide/project work, `feature` per its row, `triage_skip`, `outsider_text`) do not become tasks. **Not covered**: the claim is too broad.
   - `internal/hubgeom/beammodes.go` and `internal/boardengine/beammodes.go:380`: they render the value only. Covered.
5. **`contracts/stencils/autonomy/autonomy-kind-triage.md`** (unchanged): "bundle each group into one draft darn task" still holds for a group of one. It names no profile and says `lym board upsert` even for a bundle, but both gaps predate the diff. Covered, no finding.
6. **Settlement-table texts** (`internal/stopclass/actions.go:62,306,311,343,348` and `docs/overview.md:2533-2541`): "bundle into a darn task" is a verb, and the `task-from-note` row already says "promotes a note to one". Covered.
7. **PATTERN:** no declared changes. `PATTERN-config-key-names`: the keys are written out in full. The config meaning check under `PATTERN-config-layers`: the code's meaning of `beam.triage_wait_h` is unchanged, so no reinterpretation is needed. Covered.
8. **Commit message (60d3f572):** no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, and none is needed. Its claims match the diff. Covered.

## Findings

- **MEDIUM | design | `contracts/orchrole/role-triage.md:16,56,59`**: under the new split, below `full` the orch proposes only "bundles" (two or more notes), so a lone note gets no proposal. The same gap is in `triage.go:491` ("as darn-task bundles") and `README.md:79`. Evidence: role-triage.md:26-27 against :16/:59.
- **MEDIUM | consistency | `docs/overview.md:2372`, `README.md:81`, `internal/dobbyengine/template.yaml:29`**: each says every group a line lists becomes a task on that line, at every level. Below `full` it is only proposed (`triage.go:491-494`, darn-from-triage row at `docs/overview.md:2533`), and notes that stay notes never become tasks (`role-triage.md:61-69`, stencil step 2 at :38).
- **MEDIUM | design | `contracts/stencils/beam/beam-template-triage-agent.md:33-34,65`**: a lone covered note carrying `depends_on` is now written on every line that lists it. The guard refuses it (`triageguard.go:203-204`), and the stencil has the agent escalate each time. Before, a lone note waited and this happened once, when it came due. Evidence: `triage.go:414-427` re-lists every covered note outside `Held`, and `covered()` at `triage.go:84-96` ignores `depends_on`.
- **LOW | consistency | `beam-template-triage-agent.md:41-42,45` and `role-triage.md:42-43,47,49`**: the re-read "after the merges and before the promote", the "kept note's project" and the "notes bundled" `why` are worded only for a merge. A group of one has no merge.

No throwaway repositories were created.

Tool calls:
1. A grep of tests and docs for the old and new triage wording, with reads of `internal/dobbyengine/doc.go:880-890` and `contracts/stencils/stencils.go:750-758`. My context had no test search and neither span.
2. A read of `doc.go:890-900` and a grep of the docs, contracts and pattern files for due and lone-note wording. My context lacked the rest of that doc.go section and any search of `pattern/` and docs beyond `docs/overview.md`.
