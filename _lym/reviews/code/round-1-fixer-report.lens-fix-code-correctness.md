```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens `fix-code-correctness`).

no findings

I traced these inputs through the changed code:
- **Readiness wait:** a missing, empty or unparsable `readyFile` keeps `waitUntil` polling until it times out. `$$` inside `bash <script>` is the immune shell's own pid, and `echo` writes it in one write.
- **Checks before `Down`:** a dead immune shell or an already-present `lateFile` fails the test. Nothing sends SIGHUP before `Down`.
- **Checks after `Down`:** the parent's red runs show that the new `immunePID` assertion fails with the force-kill removed, and the pre-`Down` check fails with an early fork.
- **`reapExitTimeout`:** only its doc comment changed, so no caller is affected.

Tool calls made: none.
