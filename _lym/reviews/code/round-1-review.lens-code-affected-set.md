```yaml
lens: code-affected-set
outcome: reported
```

I checked everything outside the changed lines that reads or describes what the diff changes. Two findings, both about where the text moved out of the Long help ended up.

**What each change reaches, and whether it is covered**

1. **The new `--skill` flag and `Spec.Skills` on `lym shuttle run`** (`run.go`):
   - The flag text, the Long help, the doc comment of `TestRunCmd_FocusFlag` and its `SkillsInOrder` row are covered.
   - The `--skill` sentence added to `docs/overview.md` is covered.
   - The start and load path needs no edit. `start` checks the skill loader, `loadSkillsThenPrompt` loads the skills, and the brokered start passes `Spec.Skills` through. These are `internal/shuttleengine/run.go:640-649` and `:892-921`, and `brokered.go:342-355`.
   - The doc comments on `Spec.Skills` and on `HandWrittenPrompt` still hold (`spec.go:58`, `:193-213`; `shuttleengine/doc.go:34`).
   - `pattern/PATTERN-shuttle-provider-seam.md:64` and `pattern/PATTERN-engine-parity.md` still hold.
   - The shellguard row `lym shuttle run x` (`internal/shellguard/rows_integration_test.go:520`) does not depend on flags.
   - Nothing under `contracts/stencils` or the `_bolt` stencils and specs shows `lym shuttle run` with flags.
   - The reed template uses `lym shuttle open --skill` (`internal/reedengine/template_posix.yaml:74`), so it is not affected.
   - `tools/sandbox/SANDBOX-SHUTTLE-SUITE.md` has no `--skill` scenario, and nothing forces one.
   - The commit log has a `Root-Cause:` trailer on 7dc9190, and it names the defect the diff fixes. No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed.
   - No PATTERN changes were declared, and the diff makes none.
2. **Help text dropped from the Long help: the reason behind the refusal of `--anchor hidden`** (`run.go`):
   - The reason is still in the `--anchor` flag help (`run.go:216`) and in the refusal message (`run.go:131-133`).
   - The assertion on that message (`cli_test.go:132`) still matches.
   - Covered.
3. **Help text dropped from the Long help: a session that died stalled on an API error ends with outcome `died`, `deathCause` `api-error` and the error in `apiError`** (`run.go`):
   - Before, the Long help was the one place a caller of the command could read this. The output still emits `deathCause` (`run.go:200`).
   - The fact now sits only in a Go source comment, `cli.go:24-25`.
   - `docs/overview.md:919-924` says nothing of `deathCause` on a `died` outcome.
   - Not covered: see finding 1.
4. **Six run-specific lines added to the file header of `cli.go`** (`cli.go:21-26`):
   - The header has a blank line before `package`, so it is a file-level comment, and no file in `internal/shuttlecli` has a `// Package shuttlecli` doc.
   - The lines describe how the `run` verb behaves, and that behaviour lives in `run.go`, whose own header covers the run verb.
   - Not covered: see finding 2.

**Findings**

1. **MEDIUM, consistency** — `internal/shuttlecli/run.go:85-92` (the Long help)
   - **Summary:** commit 3b19d80 removed the only text a caller of `lym shuttle run` could read about the envelope key `deathCause`: "A run whose session died stalled on an API error ends with outcome died, deathCause api-error and the error in apiError." Callers still get the key in the output and are no longer told what it means.
   - **Evidence:**
     - Removed lines 102-103 of `.lym/burler/review-2380403025/diff/002-internal-shuttlecli.diff`.
     - `run.go:200` still emits `fields["deathCause"]`.
     - `cli.go:24-25` is a source comment that no `--help` shows.
     - `docs/overview.md:919-924` names no `deathCause`.
   - **Fix:** keep a short form of the fact in the Long help and cut other wording to stay under `maxLongBytes` (`cmd/lym/clitree_test.go:169`), or document it in `docs/overview.md`.
2. **LOW, consistency** — `internal/shuttlecli/cli.go:21-26`
   - **Summary:** behaviour of the `run` verb was moved into `cli.go`'s file-level header, which describes the command tree and points to other files for each verb's details. The facts belong in `run.go`'s header, which describes the `run` verb.
   - **Evidence:**
     - `cli.go:1-20` maps each verb to its own file.
     - `run.go:1-3` is the `run` verb's file header.
     - No `// Package shuttlecli` doc exists anywhere in the package.

I created no throwaway repositories.

Tool calls:
1. A grep for the dropped help sentences and for `--skill` mentions across the repository: my context had no search for who asserts or quotes the changed text.
2. A grep for `--skill` in the reed templates, the sandbox suite and agentconfig, and for every `lym shuttle run` mention: to find descriptions of the command my context lacked.
3. A grep for `shuttle run` in `shuttleengine/doc.go`, `spec.go`, the shellguard rows, the provider-seam background and the `_bolt` stencils and specs, plus the skill lines of the engine-parity background: their content was not in my context.
4. A grep for a `// Package shuttlecli` doc and for every `deathCause` or `api-error` description: to see whether the removed help fact survives anywhere a caller reads.
