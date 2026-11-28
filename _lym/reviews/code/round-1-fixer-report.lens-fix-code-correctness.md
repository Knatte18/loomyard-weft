```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (F1, F2, F3).

no findings

The change set is three prose edits (`8f874ff72`, `1d2c7c489`, `be035a329`). It changes no function, branch, signature or test. The behaviour F3's sentence states for jacquard holds: `recipeIsLoom` gates `EscalateJudgedFirst` and `RestepHold = landingshed.EscalateHalt`, jacquard declares `contract: loom`, and `EscalateHalt` is no hand-back.

Tool calls:
1. Read `internal/landingshed/handback.go`, the arm block of `internal/loomcli/arm.go` and the callers of `EscalateHalt`/`HandsBack`: my context did not show how an escalate halt is routed after it is raised.
