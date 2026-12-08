# Gate fixer reply

## Fixed

- `TestDeriveCards/MemberGlyphSeed_SelectsOwnersTestClass`: `cmp.Diff` panicked on the unexported `Project.classes` field added in 68fc48699.
  `TestDeriveCards` and `TestDeriveDiff` now pass `cmpopts.IgnoreUnexported(Project{})`, as `narrow_test.go` already does.
  The exported `Path` and `Terms` are still compared in full.
  Commit 8bb098ba4.

## Left

- `TestProject_TermsUnderFilter/FullyQualifiedNameEqual_MatchesParameterizedTestsByStart` (`internal/dotnetimpact/filter_test.go:127`) is not in the report.
  The panic aborted the test binary before this test ran, so it was hidden, not caused by this fix.
  `TermsUnderFilter("FullyQualifiedName=Ns.Cases.Sum(1)")` returns every class in the corpus; the test wants only `FullyQualifiedName~Ns.Cases`.
  The fault is in `filter.go`'s handling of `FullyQualifiedName=` with a parameterized test name, from commit 68fc48699.
  It is a product logic fault outside this report, so I did not chase it.
