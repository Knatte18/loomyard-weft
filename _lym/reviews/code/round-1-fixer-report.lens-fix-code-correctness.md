```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fixer's change set.

**MEDIUM**
- **Changed text:** the doc comment on `TestCommand_RemoveScenario`, `internal/fabriccli/removelanding_integration_test.go`.
- **Summary:** the comment still says the test runs "over two landed-pair hubs", but with the restored two-row pushes-off loop it uses three.
- **Evidence:** the first line reads "drives `lym fabric remove` and the pair teardown over two landed-pair hubs.", two lines above the edited "The pushes-off landing's teardowns each take a further copy." The loop calls `copyLandedPairHub(t)` once per row (`PushesOffStillOff`, `PushesOffBackOn`), on top of the shared `h`. `summary.md` was updated to "three copies".

I found no wrong result, broken caller or restored test that passes with its defect in place in the rest of the change set.

Tool calls:
1. `grep` for `get-url` and `config --list` in non-test Go under `internal` and `cmd`, to check the new "Lookups still run through git" list in `summary.md` is complete. My context only had a grep of `gitexec` and `gitrepo`. It is complete: the other hit, `refscanner.go:587`, is a `case` label and spawns nothing.
