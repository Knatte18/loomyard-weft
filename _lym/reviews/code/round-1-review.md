---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: The claim that the local figures bound a warm tree's gain does not follow, since the gain is a farm cold time minus a farm warm time and neither was measured.
    fix: "In `_lym/landing/summary.md`, under `## Design decisions`, replace the bullet `The local figures bound the gain: the whole local run, restore and build included, takes 9 to 11 s on an up-to-date tree.` with: `On Neve, with restore already up to date and the build outputs present, the whole local run takes 9 to 11 s; how much of a farm run a warm tree would save stays unmeasured until a farm run reaches the build.` Keep every other line."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#What was measured
    summary: The restore paragraph states as fact that the src projects restored from the sent packages and that the test projects need a package the 13 sent did not cover, but the src projects reference no package and the test projects' three direct references are all in the sent set.
    fix: "In `_lym/landing/summary.md`, under `## What was measured`: change the first restore bullet to `the four src/ projects, which reference no package, restored in 0.40 to 0.41 s each;`. Replace the sentence `The test projects need some package that the 13 sent did not cover.` with `The test projects' direct references (Microsoft.NET.Test.Sdk 17.14.1, NUnit 4.3.2, NUnit3TestAdapter 5.0.0) are all among the 13 sent, yet their restore reached for the feed; which package or file it found missing is not known.` Keep the loopback sentence and the rest unchanged."
---

The review range `a13411626..HEAD` is empty: HEAD is `a13411626278fa2fd3fee84ea85abc602e822ff4`, the base itself, so `git log` and `git diff` over it hold nothing.
The amended entry's winning decision, `Close as no-build`, asks for no warm tree and a stop report with the local figures and the farm restore failure.
It names no repository file, so the empty diff with `_lym/landing/summary.md` as the stop report meets it.
`docs/research/farm-dotnet-live-trial.md` leaves the warm tree and the timed farm runs open, so no preamble change is due.

Figures checked against the lym-csharp gate run records under `/home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/`:

- Farm run `20261204T083801Z-tier2-2011306`: host `septim`, wall 13.34 s, transfer 1.90 s, 13 sent dependencies, exit 1, 0 discovered; src restores 401 to 411 ms; three test projects failed restore in 6.09 to 6.1 s with the quoted `NU1301` and `Resource temporarily unavailable (api.nuget.org:443)` lines.
- Local rerun `20261204T083812Z-tier2-2011306`: wall 11.39 s, 138 of 138 passed, marked `rerun`, opened by the gate's resource-shortage rerun line.
- Earlier local run `20261204T083705Z-tier2-1945246`: wall 9.09 s, 138 of 138 passed, `All projects are up-to-date for restore.`

`internal/farmserve/dotnet.go` at HEAD installs `libunwind8` and `libicu-dev` for a .NET caller, and the farm run reaching restore shows `dotnet` started.
Loopback-only networking is stated by `internal/farmserve/doc.go` and `PATTERN-gate-farm`, whose background names `TestRunnerNamespacesAndMounts` as its test.
That the installed lymfarm on septim was built at or after `a13411626` could not be verified beyond the run reaching restore.

### [MEDIUM] The local figures do not bound a warm tree's gain

**Location:** `_lym/landing/summary.md`, `## Design decisions`, third bullet

**Issue:** A warm tree's gain is the farm's cold run time minus its warm run time.
Neither was measured, since the farm run stopped at restore.
The local runs ran on Neve, a different machine, with restore up to date and build outputs present.
At best they estimate what a warm run costs, not what it saves.
The bullet states a bound that the quoted figures do not give.

### [LOW] Restore inferences stated firmer than the evidence

**Location:** `_lym/landing/summary.md`, `## What was measured`, restore bullets and the paragraph below them

**Issue:** The four `src/` csproj files under `lym-csharp/dotnet/src/` hold no `PackageReference`, so they restored nothing from the sent packages.
Each test csproj references `Microsoft.NET.Test.Sdk` 17.14.1, `NUnit` 4.3.2 and `NUnit3TestAdapter` 5.0.0, all three listed in the farm run's `sent_dependencies`.
Their restore still reached for `api.nuget.org`, so something was missing from the farm's global packages folder, but the log does not show what.
It may be a transitive package, or a sent package NuGet did not accept.
The follow-up restore fix starts from this paragraph, so it should not present a guess as the cause.
The claim that every later farm run of the same tree stops at the same step follows from the same sent set and a loopback-only run, and is kept.

## Rejected

- Tooling names in the change description: `lym-csharp`, the hub and the farm are this repository's own subject, not the tooling that wrote the change.
- Merge danger: `two-way` with blast radius `none` is right for an empty diff, and the format holds one word on each line.
- The `NU1301` misclassification bullet defers a separate change, which the close decision does not forbid, and matches the gate's rerun line in the 083812Z log.
