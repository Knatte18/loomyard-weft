```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

no findings

The three commits change comments and doc text only. No function, branch, signature or test assertion changed, so there is no input to run and no caller to break. The facts the rewritten comments state agree with the grep output in context: `newResolver` is called by `NewFinalize` and `NewParentAlign` and calls `deps.OpenFabric()`. The gate run over `./internal/loomcli` and `./internal/shedrecipe` reported 0 failed.

Further tool calls: none.
