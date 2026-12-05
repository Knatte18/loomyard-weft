```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Lens: fix-affected-set. I searched for every `t.Skip` or `t.Skipf` call that mentions dotnet or .NET in the repository's `_test.go` files, which is the set F1 and F3 rest on.

- F1 (and F3, which shares the same set): every remaining dotnet skip is a "dotnet is not on PATH" check on a missing program. The four hits are `internal/gatecli/dotnetfixture_integration_test.go:48`, `internal/gatecli/redfirstdotnet_integration_test.go:41`, `internal/gatecli/farmdotnet_integration_linux_test.go:175` and `cmd/lym/csharpfixtures_integration_test.go:61`. No skip on a dotnet that runs and errors is left, so the fix covers the whole set.
- F2, F4: each concerns a single site, not a set, so I did not check them.

Calls:
1. `grep -rnE "Skipf?\(.*(dotnet|\.NET)" --include=*_test.go .`: the set search for F1. My context held no repository-wide list of dotnet skips.

I created no throwaway repositories.
