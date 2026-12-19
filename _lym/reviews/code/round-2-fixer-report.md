---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Split and three rows as proposed, with two changes. The goroutine-panic row's body blocks on a release channel the test closes afterwards, not on ctx.Done(), since the panic path ends that context and the body would then be free to return, so the row could not show that the call returns while the body still runs. runPassInProcess takes no primeAnchor, since only the injected body uses it."
---

# Round 2 fixer report

## What changed

- F1, `internal/battencli/inprocess.go`: `RunPassInProcess` keeps its signature and passes its command body to the new `runPassInProcess`, which holds the catcher, the `gopanic.Go` call and the select.
  The `inProcessPass` and its deferred `end` stay in `RunPassInProcess`, so a panicked pass's record is still removed without waiting for its body.
- F1, `internal/battencli/inprocess_test.go`: `TestRunPassInProcess_APanicEndsThePassAlone`, with rows for a panic of a goroutine the body started, a panic of the body and a body that returns.
- Self-check follow-up: `TestRunPassInProcess_AnExitDoesNotOvertakeAPanicStillBeingLogged` drives the `panicking` flag, using a panic value whose formatting holds the catcher inside a `synctest` bubble.

The review left one fact unverified, that the `c.inProcess` wiring needs no change.
Read in `inprocess.go`: `registerSeededRun`, `stopOnCancel` and `endPassOnCancel` use `c.inProcess`'s `keepUnregister` and `stop`.
The command body still sets `pass.ctx` and `c.inProcess` before the command runs, and `pass.stop` cancels the parent of that context.

## Red checks

- Panic path returning 0 in place of `dobbyengine.PassExitPanicked`: both panic rows failed with `runPassInProcess() = 0; want 84`.
- The `panicking` flag ignored for an exit of 0: the overtake test failed with `runPassInProcess() = 0 while the panic was being logged`.

The final tree passed `lym gate test --guards ./internal/battencli`.

## Self-check

- fix-code-correctness, LOW, no row drove the `panicking` flag: fixed differently, with a deterministic test where the fork expected none to be possible without a new seam.
- fix-code-correctness, LOW, the comment said a panicked body never returns: fixed.
- fix-code-consistency, LOW, the same comment: fixed.
- fix-code-consistency, LOW, the same untested flag: fixed differently, by the same test.
- fix-proposal, LOW, the same untested flag: fixed differently, by the same test.

## Disputed

## Deferred

## Handed to the parent

## Rulings
