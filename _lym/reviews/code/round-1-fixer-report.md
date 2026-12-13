---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Only the verdict and verb values are decoded as YAML, not why and question as the fix key proposed: decoding free text would cut it at a ' #' such as a pull request number. The unverified fact holds: the test row with 'verb: |-' passes, so yaml.v3 decodes a bare block indicator into an empty string."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The added parked sentences are merged into the existing driver-starting sentences instead of appended, because innerrun.go sits at its file-length ratchet (1273 lines)."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence put lym loom start's Long help past the 2000-byte cap (TestCLIForm_EveryCommand: 'Long is 2105 bytes'), so both help texts name the parked kind inside the act-rule sentence, without the dobby clause; the 'cancelling or cancelled' example is replaced by the parked one."
  - id: F7
    disposition: fixed-differently
    reason: "The sentences sit after the lym loom resume sentences, not after the paused one, so 'the same branch' keeps its referent, and they name the --resume-parked exception the proposed wording left out."
  - id: F8
    disposition: fixed
---

## Changes

- F1, F2 (`internal/dobbyengine/piecer.go`): the line-by-line reader decodes the verdict and verb values as YAML,
  and only the first line of each key sets its field.
- F1, F2 (`internal/dobbyengine/piecer_test.go`): one new `TestPiecer_RunNotice` row,
  `ABrokenVerdictsYAMLWordsAreDecodedAndALaterKeyLineKeepsTheFirst`.
  Red-checked in tier 0, one break at a time:
  with the decoded value discarded, and with the first-key guard removed,
  it failed each time with the piecer left unsettled and no settle event.
- F3 (`innerrun_spawnconfirm.go`, `battenshed/doc.go`): the wait reason names the park only until the respawn cap is spent.
- F4, F5 (`innerrun.go`, `deps.go`): the Call and Spawn docs name `ErrChildParked`.
- F6 (`loomcli/start.go`, `loomcli/resume.go`): the help texts name the `parked` kind.
- F7 (`docs/overview.md`): the overview names the `parked` refusal and its exception.
- F8 (`_lym/landing/summary.md`): blast radius is `runs`.
  The description's piecer and test text follows the F1 and F2 change; `lym loom validate-description` passes.

The last gate run over `internal/dobbyengine`, `internal/battenshed`, `internal/loomcli` and `cmd/lym` passed.

## Self-check

- fix-code-correctness: no findings. Its note outside its lens, the dropped "cancelling or cancelled" help example, is covered under F6.
- fix-code-consistency, MEDIUM, description's piecer and test text stale: fixed.
- fix-code-consistency, LOW, overview insertion breaks "the same branch": fixed.
- fix-proposal, LOW, overview omits the `--resume-parked` exception: fixed.
- fix-proposal, LOW, overview insertion placement: fixed (same as the consistency finding).

## Disputed

None.

## Deferred

None.

## Rulings

None.
