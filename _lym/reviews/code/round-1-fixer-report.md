---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The config-load way forward names no `lym config shuttle`: the read-only answerer's guard refuses that call, and the LoadConfig error already names what to fix. The clause leads with the prompt's path instead."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The constant and the write sit in the new file internal/shuttleengine/startprompt.go (prepareStart), not beside promptFileName in run.go: run.go is at its file-length ratchet entry, and the gate failed on the proposed placement."
  - id: F5
    disposition: fixed-differently
    reason: "The last proposed sentence also covers the fork's friction note: the verb does not list it, and the fork's prompt_path is Master's start prompt, which names Master's own note."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1: `lym loom output-paths` is on the read-only allow list, with a row in `rows_integration_test.go`.
- F2: the config-load and record-read refusals of the verb end in a `way forward:` clause.
- F3: the driver stencil's `## Resume` section says the resume line's report path replaces the printed one.
- F4: a start writes `start-prompt.md` into the run directory, and the verb gives it as `prompt_path`, or `prompt.md` for a run without it.
- F5: the webster fork prefix tells the fork never to write a path the verb prints, and where to read its own report and note paths.
- F6: a named strand that no readable record names gets an error when a record does not read. The verb's help, `internal/loomcli/doc.go` and `docs/overview.md` say so.
  A row in `wiringOutputPaths` covers it, since the defect handed a caller another agent's files.
- F7: the orch role's handoff bullet keeps output paths out and names the verb.
- F8: the header of `lymcwd_test.go` lists `ResolveInside`.

Red checks, each through `lym gate test --tier 1` with the code broken, then restored (`git diff` empty):

- F1: with `output-paths` off the allow list, `TestRows_PatternsDenyAndAllow/read-only-lym_loom_output_paths` failed.
- F4: with the start prompt written under another name, the rows of `OutputPathsPrintTheRunsFilesFromAnyDirectory` that expect `start-prompt.md` failed.
- F6: with the refusal disabled, `AStrandWhoseRecordDoesNotReadIsRefused` failed with exit 0 and the other agents' files.

## Self-check

- fix-code-correctness, LOW, `ReadRunOutputs` doc comment's last sentence ignored the new error: fixed.
- fix-code-correctness, LOW, verb help omitted the new refusal: fixed.
- fix-code-consistency, LOW, verb help and `docs/overview.md` omitted the new refusal: fixed (merged with the line above for the help).
- fix-proposal, LOW, an older readable record of the same strand answers for an unreadable newer one: disputed, every fix worse.
  An undecodable record cannot be attributed to a strand, so closing this means refusing every strand while any record does not read
  (`internal/shuttleengine/runoutputs.go:65`), and one stale record would then disable the verb for every agent of the worktree.
- fix-proposal, LOW, a strand with no record is refused while any record does not read, and neither way forward helps it: disputed, every fix worse.
  Falling back for such a strand is the F6 defect again, since its own record may be the unreadable one (`internal/shuttleengine/runoutputs.go:79`).
  The message names the run directory of the record.
- fix-proposal, LOW, the config-load way forward names a command the answerer's guard refuses: fixed.
- fix-proposal, LOW, the fork's friction note path still led to Master's prompt: fixed.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
