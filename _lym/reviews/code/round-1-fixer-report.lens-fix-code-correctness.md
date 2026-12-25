```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by this round's fix.

No findings.

The only Go change is one line of the package comment in `internal/cliwire/doc.go`. No function, branch, signature, behaviour or test changed, so there is no input to step through, no caller to break and no added test to check.

Tool calls: none.
