```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1–F10).

- **LOW**, F6 trailer commit, `Loosened-Check: TestStepCmd_PostStepOrderingAndScope`: the trailer declares only that "PostStep staying uncalled on a failed step is no longer asserted", but the deleted test also asserted that `PostStep` receives the step's result (`postStepRes.Producer == "Only"`), and I found no kept test that asserts it.
  - The review's F6 proposal started from the figures file, which says `TestStepCmd_AfterStep` "holds the order" and counts only the never-called cases as dropped.
  - The one remaining `PostStep:` hook (`internal/shedverbs/step_test.go:249`) is `func(res shedengine.StepResult) { out.WriteString("POSTSTEP-MARKER\n") }`, which ignores `res`.

I built no breaking case against the other proposals as carried out.

Tool calls:
1. Grep of kept transient, persist, PreGoto, PostStep and seed tests, to check what the trailers say is no longer asserted; my context did not show those bodies.
2. Read `internal/shedverbs/step_test.go:276-341` and grepped for unknown-key and `PostStep` holders; my context lacked the rest of `TestStepCmd_AfterStep`.
3. Grepped the goto way-forward fields and the drive notice rows, to check the holders of those trailers and figure lines; my context did not show them.

I created no throwaway repositories.
