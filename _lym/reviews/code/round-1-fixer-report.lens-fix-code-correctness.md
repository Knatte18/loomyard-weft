```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's correctness through the code-correctness lens.

The fix changed only comments and docs, with no code, signature or test change. The only code-level check is that `internal/gatecore` still compiles. It did, and the comment lint passed.

One claim in the new text rests on code behaviour. The new `ExactTreeOnly` and `OpenGreen` comments say Finalize carries inert-only history only from an ancestor's pass that ran on the ancestor's tree. I did not re-read the code to confirm that, because the fixer copied the wording from the `greenRun.exactTreeOnly` comment at `internal/gatecli/green.go:399-403`. I checked it against that comment and the review's own account of `green.go:602`.

no findings

Tool calls: none. My context already held every changed file, and the diff was comment-only.
