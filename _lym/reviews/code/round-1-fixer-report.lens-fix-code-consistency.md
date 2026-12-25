```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that F1–F8 agree with their surroundings and cover every member of their sets.

**Sets left unchecked:** none.

**Findings**

- **LOW**, the `runWithFixer` doc comment in `internal/gatecli/detachfixer.go`: the sentence "The files changed since a fixer of an earlier run started are named on stderr, unless the call is abandoned." now disagrees with its sibling on `settleLiveFixer`.
  - The F3 fix added "when the card fixer is off" to the cases where `changes` is empty. `runWithFixer`'s sentence names no such exception.
  - With the card fixer off, `if on && live.ReportPath != ""` names nothing, and the `NoKitStopsTheStrand` row asserts that.
  - The sentence was already too broad for this case before the fix. The new line in `internal/gatecli/doc.go` ("also when a failed wait stopped it") has the same unstated scope, but it sits in the card-fixer hand-off section, so a reader can infer it.

Calls I made:
1. Grepped `docs` and `internal` for the crash-rerun and `toolchain_crash` sites (F6, F7), because my context lacked a repository-wide list.
2. Grepped for the drain, pass-over, fixer-report, damaged-cache and sleep-sample wording (F1–F5), because my context held only the files the fixer opened.
3. Read the `toolchain_crash` passage of `internal/gateslot/doc.go` and grepped `docs` for cold-fixer prose, because neither was in my context. Both agree with the fix.
