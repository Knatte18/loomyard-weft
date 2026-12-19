---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed wording, a pull's remote calls, is false for Bolt.Pull, which uses the carried context only for its pause admission, so the added sentence names a Fabric's pull. The proposal also kept the following line unchanged, which would claim that any ended wait fails the verb, while a weft fetch logs its error and carries on, so that line now says the wait fails that call."
---

## Changes

- `internal/fabricengine/fabric.go`, `SyncOptions.Context` doc: added that the remote calls of a Fabric's pull go through the carried gate, and changed "fails the verb with that context's error" to "fails that call with the context's error".
  Commits `9c683274b` and `213281939`.
  Doc only, so no test was added or red-checked.
  `lym gate test --guards ./internal/fabricengine` passed before each commit.

## Self-check

- fix-code-consistency, MEDIUM, the added sentence also covered `Bolt.Pull`, whose fetch goes through the installed gate: fixed (`internal/fabricengine/bolt.go:368`, `:380-381`).
- fix-code-correctness, LOW, "fails the verb" overclaimed once "there" covered a pull's remote calls: fixed, merged with the next line.
- fix-proposal, LOW, the same overclaim: fixed (`internal/fabricengine/pull.go:132-134`).

## Observation

`internal/battencli/catchup.go:302` passes a context to `Bolt.Pull`, whose fetch does not wait at that context's gate.
The review raised no finding on it and this round changed no behaviour there.

## Disputed

## Deferred

## Handed to the parent

## Rulings
