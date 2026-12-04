```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1, F3–F7, F10).

**1. MEDIUM: F5, `docs/gate-farm.md`, "…none of that language's is sent, / so the tests that need them skip on the farm as they would on this machine."**
- The proposal kept the closing line, which the new middle line makes false. With package A lacking, packages B and C, which this machine has, are not sent either. Tests needing only B or C then skip on the farm but run on this machine.
- `runFarmAttempt` (`internal/gatecli/farmattempt.go`) does `continue` for the whole group.

**2. MEDIUM: F5, same sentence, "when this machine's cache lacks any of a language's dependencies the farm needs, none of that language's is sent".**
- This is false when the extra language is Go, as on a dotnet hub with `farm.toolchains: [go]`.
- `moduleArchive` (`internal/farmlisten/dependencies.go:361-372`) runs `go mod download` for lacking modules and sends the whole group if that fetches them. Only a module that is still lacking, or a failed download, drops the group.
- The claim holds only for NuGet (`packageArchive`, line 397).

**3. MEDIUM: F3, the new `TestRunSession` rows.**
- The finding's premise is that no test pins that what the caller writes is what the farm reads. The proposed test builds the streams by hand, so it pins only the farm's side.
- Reversing the caller's order at `internal/gatecli/farmattempt.go:505` (`slices.Concat([]…{dependencies}, extraArchives)`) leaves the new rows green. A grep of `internal/gatecli/*_test.go` for `ExtraDependencies`, `extraGroups` and `extraArchives` found nothing.
- The break can reach a shared cache. `IsNuGetPackageFile` (`internal/farmwire/dependency.go`) accepts a Go module path such as `example.com/m/@v/v1.0.0.mod`, reading it as id `example.com` and version `m`. Go bytes read as the dotnet stream would therefore install into the NuGet folder.

**4. LOW: F1, `_lym/landing/summary.md`, `## Design decisions`, the new bullets.**
- The proposed text covers an unknown toolchain on this machine and failures on the farm. It misses a failure on this machine to send an extra distribution that did resolve, such as an unreadable file or a link loop under the .NET root.
- In that case `hub.provision` (`internal/farmlisten/provision.go`) closes the farm connection on a `writeToolchainRoot` error for any entry in `sent`, extras included. No run of the hub reaches the farm, and each reconnect meets the same error.
- A reader of "On this machine, … left out with a warning, … and the run goes ahead" would not expect that.

No findings against F4, F6, F7 or F10.

Tool calls (3 of 6):
- grep of `farmattempt.go` and the gatecli tests: my context stopped at line 469 of `farmattempt.go` and had no search of those tests.
- `moduleArchive` and `packageArchive` in `farmlisten/dependencies.go`: neither body was in context.
- `farmlisten/provision.go`, lines 100-200: the listener's distribution send path was not in context.

I created no throwaway repositories.
