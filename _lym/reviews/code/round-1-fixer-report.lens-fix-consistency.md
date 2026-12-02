```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the F1–F6 change set.

**LOW — `internal/boardengine/doc.go`, the added `RunStatusShowing` line (line 216)**
- The line looks about 1–3 characters past the 120-character limit that the prose skill sets for text after `//`. I didn't count it exactly.
- Evidence: `grep -n` reported 130 bytes for the line, including the `216:` prefix and two 2-byte `·` characters. That leaves about 121 characters after `// `.
- The line breaks naturally after the first comma, before `which RunStatusProducer ...`.

Everything else agrees:
- **F1:** `board.html:282` is the only `isRunStatus` twin in the repository; no other JS or HTML copy splits on ` · `.
- **F3:** `RunStatusShowing` exists in `boardengine`, and `loomcli/wiring.go:374` and `runlock_test.go:343` use it as the three docs now describe it.
- **F4:** no `every Webster session` or `reaches Webster` text is left in `internal`.
- **Remaining `Webster` hits:** the other `Webster` strings are test fixtures and the `docs/research` files, which the review already rejected as arbitrary row names or out of scope.

Tool calls: one `grep` batch covering `RunStatusShowing` use, `isRunStatus` twins, leftover `Webster` phrases and the new line's length. My context lacked a repo-wide search for twins and the line's measured length.

No throwaway repositories created.
