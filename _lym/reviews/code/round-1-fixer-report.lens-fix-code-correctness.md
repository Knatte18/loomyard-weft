```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the fix change set (F1–F8) for correctness.

One finding.

- **LOW**, `runWithFixer` doc comment in `internal/gatecli/detachfixer.go`, a sibling of the F3 change.
  It says "The files changed since a fixer of an earlier run started are named on stderr, unless the call is abandoned."
  F3 changed `settleLiveFixer`'s comment to add the card-fixer-off exception, but not this one.
  With the fixer off, a live record is stopped and the run goes on, not abandoned, with `changes` empty, because the new branch is guarded by `on && live.ReportPath != ""`.
  The sentence should also exclude the card-fixer-off case. The new line in `doc.go` sits in the waited-on paragraph and reads correctly for a fixer that is on.

I found no wrong result, broken caller or vacuous test elsewhere:

- **F1:** both callers pass `granted`. A peer missing from the list has a zero `since`, so it is not kept. The new row failed with the condition removed.
- **F2:** both callers pass `decision`, and the refusing peer alone in `Candidates` prints nothing.
- **F3:** a failed `kit.content()` or a missing start file yields "unknown". The `NoKit` row would fail if the `on` guard were dropped.
- **F8:** a `before` entry below a path that is now a file reads as `""` and is listed as changed.
- **F4–F7:** the text agrees with the code paths I traced.

Tool calls: none. Throwaway repositories: none.
