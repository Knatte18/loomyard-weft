---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/area-trial-lyt.md:177
    summary: "The report's body records a later code change (a positional word got past the help, \"the verb now refuses one\"), which PATTERN-research-preamble keeps to the preamble and the index entry."
    fix: "In docs/research/area-trial-lyt.md, delete the last two lines of the final bullet, lines 177 and 178, from \"A positional word, as in\" to \"the verb now refuses one.\". Keep lines 175 and 176, the correction the decision record asks for. Change nothing in the preamble outcome or in docs/research/README.md: both already state that the verb now refuses any positional word."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: tools/sandbox/SANDBOX-WEBSTER-SUITE.md:151
    summary: "Scenario W1 tells its reader to run `lym reed attach <guid>`, which worked while the word was ignored and is now refused with exit 1."
    fix: "In tools/sandbox/SANDBOX-WEBSTER-SUITE.md line 151, replace \"attach early (`lym reed attach <guid>`)\" with \"attach early (`lym reed attach`, from the run's worktree)\". Leave the rest of the line as it is."
---

The verb change is correct and does what the decision record asks.
Two documentation findings remain; the blocking one is small, and blocks because it breaks a listed constraint.

### [BLOCKING] The trial report's body records a later code change

**Location:** `docs/research/area-trial-lyt.md:177-178`

**Issue:** `pattern/PATTERN-research-preamble.md` says a change that acts on a study updates the preamble and the index entry, "and leaves the rest of the report as it was".
`docs/research/README.md` says the same: a report "is not rewritten when the code changes", and "only its preamble follows what became of the study".
Lines 177 and 178 put what became of the study into the body.
The decision record licenses correcting the false `--help` line and naming the operator's own client, which lines 175 and 176 do.
It does not ask for the other two lines, and no `Pattern-Departure:` trailer explains them.
The refusal is already in the preamble outcome and the index entry, so deleting the lines loses nothing.

### [MEDIUM] The webster sandbox suite still passes a word to `reed attach`

**Location:** `tools/sandbox/SANDBOX-WEBSTER-SUITE.md:151`

**Issue:** The line reads "attach early (`lym reed attach <guid>`)".
With `cobra.NoArgs` at `internal/reedcli/attach.go:50` that command exits 1 with `unknown command "<guid>" for "lym reed attach"`.
Before the diff the word was ignored and the attach went ahead, so this diff breaks the step.
A search of the repository's Markdown, Go, YAML and shell files found no other command that passes `reed attach` a word, apart from the trial report's own examples.

## Focus answers

- **The refusal's place.**
  Cobra checks the help flag, then the arguments, then runs the pre-runs.
  A bare word and a word after `--` are therefore refused before anything is resolved, booted or attached, and `--help` still prints help.
  The exit code is 1 and the error is the usual JSON envelope.
- **Callers.**
  The terminal window, the VS Code task, the machine start line and the shipped shortcuts pass no positional word.
  Words an operator adds to `lym a` or `lym s` reach `reed attach` and are refused there.
- **The test row.**
  The row passed in a tier0 run over `cmd/lym` and `internal/reedcli`, filtered to the neighbouring tests: 171 passed, 0 failed, 1 skipped.
  I did not run it without the fix.
  Traced through the code, it would then fail on the error text, "not a git repository" in place of "unknown command".
  The test entry point puts `t.TempDir()` in a private run directory, so an accepting attach stops at the repository lookup and reaches no tmux session.
  The doc comment and the `testtiming:keep` line still describe the rows.
- **The trial report.**
  The trial's transcript holds the call at 15:03:28 UTC on 2026-12-15, and its output is the help text.
  The trial gave the operator the plain attach command six seconds later, and found the tmux client after that.
  "Most likely the operator's own client" is therefore supported, and not proven.
- **Docs of the verb.**
  `internal/reedcli/doc.go` and the comment in `attach.go` agree with the code.
  The help text does not mention the refusal, and nothing in it contradicts it.

## Rejected

- Lines 175 and 176 of the trial report also change the body, but the decision record asks for that correction, and the answer key is not this review's subject.
- The code-scope lens traced lines 177 and 178 to the decision's refusal and correction points; the decision asks for neither sentence in the report, so F1 stands.
