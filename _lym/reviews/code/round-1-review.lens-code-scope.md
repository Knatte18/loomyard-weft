```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the decision record (lens code-scope).

**Decisions** (the record has no `Added after Discussion` entries)
- **G1:** no file with broken layout is committed, and no lead or worker has a step to remember for it.
- **G2:** the same holds for the other `readerOf` languages, as far as the hub has a formatter.
- **G3:** agents start on a short prompt that names the full one. `check` still finds them by the opening line and fails a block whose agent did not read its full prompt.
- **G4:** the coordinator only organises. A fresh subagent checks and corrects each area, answers in a few lines and puts the details in a file.

**Changes and the decision each traces to**

| Change | Traces to |
|---|---|
| `check.go` `checkSourceFiles`, `Sources.Format`, `Verdict.Notes`, `pathOf` | G1, G2 |
| `check.go` puts a file back when formatting changes its code | forced by G1: the formatter must not change code |
| `cli.go` `formatterOf`, `notes` output, `check` help | G1, G2 |
| `formatterOf` obeys `gate.format: false` | G2, "as far as the hub has a formatter"; it follows the hub's existing switch |
| `divide.go` short prompt, `PromptFile`, `fullPrompt`, `WritePlan`; `check.go` `withPromptFile` | G3 |
| `withPromptFile` accepts a plan with no prompt file | forced by G3, for stored plans |
| `divide` help: `prompt_file` text | G3 |
| `divide` help: cuts to the rate sentences | forced: a command's Long is capped at 2000 bytes (`cmd/lym/clitree_test.go:172`) |
| Spec: coordinator rules, pilot, section 3 steps, section 4, `## A checker`, `## A block that fails` | G4 |
| Spec: a lead passes the short prompt and does not read or copy the full one | G3 |
| Spec: a lead reports `notes`; the checker settles them and re-runs `check` | G1, G4 |
| Spec: the other leads wait until the first area is checked and committed | forced by G4: the coordinator no longer reads block results |
| `docs/languages.md`, `docs/overview.md`, `rewriteengine/doc.go` | forced by G1 and G3 |
| `lymdirs/dirs.go` comment, `PATTERN-lym-files.md` | forced by G3, a new file kind |
| `rewrite_integration_test.go` | forced by G1 and G3 |

**Changes that build each decision**
- **G1:** formatting in `check`, and the spec's `notes` handling. Partly built, see findings 1 and 3.
- **G2:** `formatterOf` over `sourceformat` with the shipped language table. Built, with the side effect in finding 2.
- **G3:** short prompts, prompt files and the read check. Built.
- **G4:** the spec rewrite. Built.

No change is without a decision, and no decision is without a change.

**Findings**

1. **LOW, scope**, `internal/rewritecli/cli.go:427`
   - **Summary:** a rewritten file under `testdata` is left unformatted without a note, so its broken layout can be committed unseen. This falls short of G1, and of the help's "notes names what was left unformatted".
   - **Evidence:** `sourceformat/format.go` `Format` skips `UnderTestdata` files and adds no note. `SelectFiles` in `divide.go` does not leave such files out. The spec's section 1 only suggests excluding fixtures.

2. **MEDIUM, scope**, `internal/rewritecli/cli.go:428`
   - **Summary:** on a Rust repository, `check` can rewrite files outside the block, which no goal point asks for. They are neither noted nor put back.
   - **Evidence:** the `sourceformat/doc.go` text on "The format step" says rustfmt follows modules from a file it was given, and that the step puts such files back. `formatterOf` calls `Format` alone, without `PutBackUnasked`, and `checkSourceFiles` (`check.go:120`-`133`) compares only the block's own files. The change description concedes the effect.

3. **LOW, scope**, `contracts/specs/rewrite-coordinator-spec.md`, `## A checker` step 7
   - **Summary:** a checker may answer `commit` for an area with a block that still fails. A source file whose code changed is never formatted, so G1 then rests on the checker formatting it by hand.
   - **Evidence:** step 6 records "each block that still fails and why", and step 7 does not bar `commit` in that case. `check.go:110`-`113` skips formatting for a file whose code changed.

**Tool calls**
- One grep over `cmd` and `internal` for a cap on help length. My context did not show whether the cuts to the `divide` help were forced.

I created no throwaway repository.
