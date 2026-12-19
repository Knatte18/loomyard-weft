Fixed `cmd/lym` `TestCLIForm_EveryCommand`: the `lym gate report` long help was over the 2000-byte cap.
I shortened it and moved the details it dropped and the package doc lacked into the `# Report` section of `internal/gatecli/doc.go`.
The fix is committed as `fix: shorten the gate report command's long help to its byte cap`.

Checks:

- `lym gate test --gate darn-guards` passed.
- `lym loom lint-comments --base 989001895953cb94b0fd8292d77ea415ac325ef1` reported nothing.
- `lym gate test --gate darn-write` passed.
  It reported one test skipped on both machines for a missing program (`cargo` is not on PATH, `TestNextestJUnitContract`), so the verdict does not cover it.

No listed failure is left.
