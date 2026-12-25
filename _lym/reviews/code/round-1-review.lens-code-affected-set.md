```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set, covering what the diff's changes force outside the lines it touches.

**List: per change, the set found, covered or not**

1. **`scopeInvocations` takes `cfg`.** Both callers, `planTierRuns` (`tiers.go:211`) and `unrunNestedLine` (`nestedmodules.go:72`), are updated. No test calls it directly. Covered.
2. **`scopeKind.oneTargetPerInvocation`.** It is set for `ScopeDotnetProjects` alone, behind a declared kind, so it fits `PATTERN-language-table`. `docs/languages.md:223` describes only how kinds narrow, so it is not stale. Covered.
3. **Explicit .NET targets become several invocations.** Covered in each place:
   - Rerooting (`targetpath.go:24-32`) works per invocation and now prints one line per rerooted project.
   - `runReachesProject` reads every invocation.
   - `runInvocations` stops at the first failure, as computed scopes do.
   - `farmBar` keeps such a vstest run on this machine, and `docs/gate-farm.md:1058` already says so.
   - `green.go` subtract and record work per invocation.
   - `docs/overview.md:1628` states no invocation count.
   - `docs/dotnet-hub.md` and `doc.go` are updated.
4. **`vstestCounter.Unparsed` returns a line.** Its readers are `finishTierRun`, `mergeCopies` and `tierFailedRun`, and all take a slice. The `counter` interface doc is updated. The junit and go-json counters are unaffected. Covered.
5. **Local silent runs now render `its output:` plus a line, instead of the "no failing test or error line" text.**
   - `FailedTests`, `RerunTargets`, `NamedFailedTests`, `TierRunFailures`, `TierFailureNames` and `PackagesFailedOutsideTests` in `gateslot/runlog.go` all skip four-space lines and treat `ReportOutputLine` as no failure. The verdict for such a run is unchanged.
   - `ReportFindings` now returns the error line, which is useful.
   - `runplan.ParseVerifyRun` still falls to its opaque identity.
   - Descriptions of these lines: not fully covered, see finding 2.
6. **Study outcome.** The preamble and index entry both changed, their status agrees, and the report body is untouched. Not covered on one field rule, see finding 1.
7. **PATTERN and stencils.** No PATTERN change is declared. No PATTERN entry or stencil my searches reached describes the changed behaviour. The commit has a `Root-Cause:` trailer that names the defect and needs no departure trailer.

**Findings**

1. **BLOCKING by the constraint rule (small in effect), class `consistency`, `docs/research/csharp-run-trial.md:10-11`.**
   - Summary: the new outcome item names no landing commit or slug.
   - Evidence: `docs/research/README.md` defines `outcome` as "what was done because of the study, each item with its landing commit or slug". `pattern/PATTERN-research-preamble.md` says "The index defines each field."
   - Mitigation: the existing first item lacks one too, and the enforcing test does not check it.
   - Fix: add the slug `dotnet-gate-several-projects` to the new item. The index entry may stay shorter.

2. **NIT, class `consistency`, `internal/gatecli/failurereport.go` (doc of `reportLines`) and `internal/gateslot/runlog.go:509` (`ReportOutputLine`).**
   - Summary: both still call these lines output "no test event carried". The diff replaced that wording in the sibling docs `failedRun.unparsed` and `renderFailureReport`, because a vstest or silent run's error line is not defined by test events.
   - Evidence: `reportLines` says "The output no test event carried follows them.", and `runlog.go:509` says "opens the output lines no test event carried".
   - Mitigation: the build and farm cases already made this wording loose before the diff.
   - Fix: use the new wording, "output lines kept outside any test", in both.

**Tool calls (5)**

1. Read `gateslot/runlog.go` and `failedruns.go`, and grepped docs and patterns for dotnet and invocation text: the report's parsers and those docs were not in context.
2. Grepped the repository for text on failure reports, error lines and explicit targets: to find describers and stencils.
3. Grepped the counter declarations, the farm trial and the `docs` listing: for the farm facts on several invocations.
4. Read the `runlog.go` parsers and the gate section of `docs/overview.md`: to check how they handle the changed lines.
5. Read `runplan/verifyparse.go` and the vstest passage of `docs/gate-farm.md`: a further report reader, and the farm doc's claim.

I created no throwaway repository.
