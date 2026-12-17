```yaml
lens: code-scope
outcome: reported
```

Task restated: code-scope lens. I trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

## List

The answer key is a decision record alone. It has no `Added after Discussion` entry and no ruling.

**Decisions (goal points)**
- **G1**: a `lym loom` verb prints the current row's output files as absolute paths, by name, for the caller's worktree, from any directory inside it.
- **G2**: every stencil that names an output path tells the agent to get it from the verb right before writing, and never to copy it into a handoff or note.
- **G3**: the stencil an agent follows to write its own handoff says output paths stay out, and names the verb.
- **G4**: the darn change description is the first case; every row whose agent writes an output file follows the same rule.
- **G5**: extend the existing loomcli verb tests over a subdirectory anchor and the stencil-text tests, with no new test file.

**Per change**

| Change | Traces to |
|---|---|
| `outputpaths.go`, the `cli.go` wiring and `strandName` | G1 |
| `shuttleengine/runoutputs.go` and its `doc.go` line | G1 |
| `prompt_path` in the envelope | G4; it serves files the run record does not declare |
| `lymcwd.ResolveInside` / `resolveTolerant` | G1, "any directory inside it" |
| `docs/overview.md`, `docs/shared-libs/lymcwd.md`, `loomcli/doc.go`, `PATTERN-cwd-resolution.md` | forced by G1 |
| `### Output files` in both edit-directive copies | G2, G4 |
| `editdirective/doc.go`, `PATTERN-stencil-ownership.md` | forced by G2 and G3 |
| `darn-template-write.md` | G2, G4 |
| `orch-template-note.md` | G3 |
| `govalues_test.go` rows | G5 |
| `lymcwd_test.go` assertion | forced by G1 |
| `wiringfamily_drift_test.go` renamed to `wiringfamily_backendhub_test.go`, test renamed, new step added | G5. The old file is deleted, so the file count does not grow. Nothing in the repository still names the old file or test. |

No change traces to nothing.

**Per decision**
- **G1**: built, except for a resumed driver (finding 2).
- **G2, G4**: built through the directive in every opening stencil, except for the read-only answerer (finding 1), the resumed driver (finding 2) and the webster fork (finding 3).
- **G3**: built for the orch note, but not for the orch's ordered handoff file (finding 4).
- **G5**: built.

## Findings

**1. BLOCKING, class `scope`. Location: `internal/shellguard/readonly.go:33`**
- **Summary:** The answerer's prompt now tells it to run `lym loom output-paths`, but its read-only launch refuses that verb.
- **Evidence:**
  - `lymReadOnlyAllowed` lists `"loom": {"peers"}` only.
  - `internal/autonomyengine/answerer.go` (`AnswererSpec`) sets `ReadOnly: true` and declares the verdict as its output file.
  - `contracts/stencils/autonomy/autonomy-answerer.md:15` renders the edit directive.
  - `contracts/stencils/engine/claude/edit-directive.md:29` orders the verb.
- **Why BLOCKING:** `PATTERN-refusal-way-forward` says "no refusal, stencil or spec names a step agents' settings deny". The directive's "When it refuses" fallback softens the effect but still names the denied step.
- **Fix direction:** add `output-paths` to the `loom` list, update the comment above the map, and add a row beside `loom_peers` at `internal/shellguard/rows_integration_test.go:502`. One thing to check first: the verb's pre-run calls `hubgeom.ReconcileBeforeLoad`, which can write hub config when the build stamp is stale, so it is not strictly a read.

**2. MEDIUM, class `scope`. Location: `contracts/stencils/shed/shed-template-driver.md:165`**
- **Summary:** After a resume, the verb and `prompt_path` both give the driver its old stop-report path, and the directive forbids using the path it was told.
- **Evidence:**
  - `internal/loomcli/driverresume.go:50` composes a fresh report path, and `driverresumeline.go:19` types it into the pane.
  - The stencil says to write every later stop report to that path.
  - `OutputFiles` is set once, at `internal/loomcli/driverspec.go:58`. I saw no write of the resumed path to the run record: `resumeReportPath` writes it to a separate file (`driverresume.go:54`).
  - The directive says to write to the path the verb prints and never to "a path you remember".
- **Fix direction:** state in the driver stencil's Resume section that the resume line's path wins over the verb's. Alternatively, have the verb print the resumed path.

**3. MEDIUM, class `scope`. Location: `contracts/stencils/webster/webster-body-implementer.md:190`**
- **Summary:** For a webster implementer fork, the verb answers with the Master's files, and the directive's fallback does not lead to the fork's own report path.
- **Evidence:**
  - The fork runs inside the Master's session, so it asks under the Master's strand name.
  - That record's `OutputFiles` are `outcomePath, summaryPath` (`internal/websterengine/runlevel.go:737`).
  - `contracts/stencils/webster/webster-prefix-fork.md` says never to write either file, because doing so forges the run's judgment.
  - The fork's `{{.report_path}}` is in a prompt file whose path comes from the `begin-batch` envelope. The Master's prompt does not name that file, so "an instruction file that prompt names" is false here.
- **Fix direction:** say in `webster-prefix-fork.md` that the verb prints the Master's files, and that the fork re-reads its report path from its own prompt file right before writing. The cold recovery strand has its own record and is not affected.

**4. LOW, class `scope`. Location: `contracts/orchrole/orch-role.md:364`**
- **Summary:** The orch's operator-ordered `.scratch/handoff.md` is a handoff an agent writes for itself, and its instruction does not keep output paths out or name the verb.
- **Evidence:** line 364 covers only when the file is written. The rule was added only to `contracts/stencils/orch/orch-template-note.md:8`, and the orch does not render the edit directive.
- **Fix direction:** add one sentence to that bullet.

## Tool calls
1. Searched for the old test file and test names. My context did not show whether anything else referenced them.
2. Searched the orch role, operator-agent, sampler, raddle, webster and weaver texts for handoff and note instructions, and read the denied-step lines of `PATTERN-refusal-way-forward`. My context held only part of both.
3. Read the move-note procedure in `contracts/orchrole/role-beams.md`, to judge whether it is a self-written handoff. It is not: the writer replies by mail, and the edit directive already covers that session.

I created no throwaway repository.
