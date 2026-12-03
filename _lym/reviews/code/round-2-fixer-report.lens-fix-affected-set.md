```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens over the F1 fix, checking that every site tied to the missing-NuGet-package fallback is covered.

Findings left unchecked: none. F1 is the only finding in this review, and F2–F6 are marked resolved.

**no findings**

- `internal/gatecli/doc.go`, `docs/gate-farm.md`, the `runFarmAttempt` doc and `_lym/landing/summary.md` now describe the refusal. The searches showed no other Go, docs or config text still saying a missing NuGet package keeps the tier local.
- `runFarmAttempt` has two production callers, `runFarm` and `rerunOnFarm`. `runFarm` already handles a refusal. `rerunOnFarm` gets a `followUpLease` that names no missing dependency, so the new refusal cannot occur there.
- The Go fallback wanted at `farmmodules_integration_linux_test.go:187` is unaffected, since `moduleArchive` does not wrap `ErrPackagesLacking`.
- The only test line asserting the NuGet missing-package behaviour that the searches showed is the reworked subtest in `farmdotnet_integration_linux_test.go`.

Tool calls:
- A grep over `internal`, `cmd`, `docs` and the top-level markdown for the fallback wording, `dotnet restore` and the callers of `runFarmAttempt`, `Dependencies` and `Archive`. My context held no repository-wide search for these after the edit.
- A narrower grep over Go, markdown and YAML for text tying dependencies or packages to a fallback. The first search's wording could miss other phrasings.
