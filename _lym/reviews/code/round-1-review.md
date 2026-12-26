---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: docs/dotnet-hub.md:274
    summary: "The sentence that a run that cannot go to the farm still runs on the caller's machine is false under `farm` when no peer can take runs, a restore fails or a package is missing; those calls fail or are refused."
    fix: "In `docs/dotnet-hub.md`, section `Where the gates run`, replace the sentence at line 274 with text that says: a tier the farm does not take still runs on the caller's machine, and `## Tiers` above names two such cases; any other run fails when no farm is connected or expected, and is refused when its packages cannot be restored on the caller's machine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:277
    summary: "The claim that only `local` keeps the Finalize gate on the caller's machine contradicts line 58 of the same guide: a tier with `results: trx` or a run over several projects stays there under every value."
    fix: "In `docs/dotnet-hub.md` line 277, say that under `auto` the Finalize gate also waits for the farm and never weighs the caller's machine, so it fails when no farm can take it; that `local` keeps it on the caller's machine; and that a tier the farm does not take runs on the caller's machine under every value."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: docs/dotnet-hub.md:213
    summary: "With the solution in a subdirectory that has its own `Directory.Build.props`, the root file the section describes is never imported, so the threshold is ignored and the build fails at the default of 25."
    fix: "In `docs/dotnet-hub.md`, section `A complexity limit in the build`, change line 213 and line 219 so that `CodeMetricsConfig.txt` goes beside the `Directory.Build.props` the projects already use, or at the repository's root when there is none. Add one sentence with the reason: MSBuild imports only the nearest `Directory.Build.props` above a project, so a root file is not read by projects that have a nearer one."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: docs/dotnet-hub.md:229
    summary: "The section tells the owner to take the highest value already in the repository but not how to find it, so the owner cannot follow the steps to the end."
    fix: "In the `First threshold` bullet of `docs/dotnet-hub.md`, add how to find the value: set the severity to `warning` and a low threshold such as `CA1502: 10` for one full build (`dotnet build --no-incremental`), read the highest complexity the CA1502 warnings name, then set that value and severity `error`. If no warning comes, any threshold from 10 up passes. Not run against a real solution: the message text, which names each method's complexity, is read from the analyzer library of SDK 10.0.116."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: docs/dotnet-hub.md:228
    summary: "The claim that the build and the gate pass with `warning` is false for a repository that builds with warnings as errors."
    fix: "In the `Severity` bullet of `docs/dotnet-hub.md`, line 228, limit the claim: with `warning` the build and the gate pass, unless the repository treats warnings as errors, and no agent is asked to act on it."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/energy-analyzer-study.md:9
    summary: "The new outcomes name no landing commit or slug, which `docs/research/README.md` line 29 asks of each item."
    fix: "Add the slug `swappable-params-lens-ca1502` in parentheses to the items this change lands: in the `outcome` of `docs/research/energy-analyzer-study.md`, after `ideas 1, 2 and 3 are taken over`, and in the `outcome` of `docs/research/csharp-farm-trial.md`, after `Decided on 2026-12-26`. Add it at the same two places in the entries of `docs/research/README.md`. Keep the first word of each index outcome as it is."
---

The change makes what the board entry asks for, and nothing in it is blocking.
The findings concern sentences in `docs/dotnet-hub.md` that claim more than the code or MSBuild does, and one index rule.

Focus entries:

- **CA1502 against Microsoft's documentation:** the default state, the `AnalysisMode` `All` exception, the file syntax, the `AdditionalFiles` item, the threshold of 25, "greater than" and the `EnableNETAnalyzers` note all match.
  The configuration files of SDK 10.0.116 name no CA1502 either.
  The rule was not run on a real solution.
- **Can an owner follow it from start to end:** not fully; see F3 and F4.
- **Where the gates run:** `auto`, the default value and the `lym config beam` command are right.
  The fallback and the Finalize sentence are not; see F1 and F2.
- **Figures and recorded decisions:** 2 s, 14 to 41 s and 218 s match the trial, for the same tier.
  Both reports and their index lines agree with each other and with the board entry, apart from F6.
- **The numerics lens:** it asks for what the entry asks, and leaves the judgement to the reviewer.
  No finding.

### [MEDIUM] `farm` has no general fallback to the caller's machine

**Location:** `docs/dotnet-hub.md:274`

**Issue:** `farmBar` keeps a tier here only for what the run or the hub is, such as a results file or several projects.
Under `farm`, `failPlacement` fails a run no peer can take, and `placeUnsendable` refuses one whose packages cannot be sent, bar a request over the frame cap (`internal/gatecli/farmchoice.go`).
The trial's call 4 was refused this way (`docs/research/csharp-farm-trial.md:60`).
An owner who picks `farm` on this sentence expects a fallback that is not there.
Also reported by `code-affected-set`.

### [MEDIUM] The Finalize sentence is too absolute

**Location:** `docs/dotnet-hub.md:277`

**Issue:** Line 58 says a run over several projects and any run of a tier with `results: trx` stay on the calling machine, and the guide's own example tier is both.
`farmBar` applies those rules whatever the gate key.
The sentence also leaves out the cost: under `auto` a Finalize call that may go to the farm fails when no farm can take it (`finalizeOnFarm` and `failPlacement`).
Also reported by `code-correctness`.

### [MEDIUM] A nearer `Directory.Build.props` hides the threshold

**Location:** `docs/dotnet-hub.md:213`

**Issue:** `Microsoft.Common.props` of SDK 10.0.116 finds the file with `GetDirectoryNameOfFileAbove` from the project's directory and imports that one alone.
The C# sandbox hub has its solution and its `Directory.Build.props` in `dotnet/`, so files placed at the root as described would not reach its projects.
A root `.editorconfig` still applies unless a nearer one sets `root = true`, so the rule would run with the default threshold.
Raised from LOW, since the section then breaks the build it describes on a layout already in use.

### [LOW] No way given to find the highest value

**Location:** `docs/dotnet-hub.md:229`

**Issue:** The first threshold depends on a number the owner does not have, and the section names no way to get it.
The analyzer gives it: its message reads "'{0}' has a cyclomatic complexity of '{1}'".

### [LOW] A warning can fail the build

**Location:** `docs/dotnet-hub.md:228`

**Issue:** Microsoft's code analysis overview says that with `-warnaserror` all code analysis warnings are also treated as errors.

### [LOW] The outcomes name no commit or slug

**Location:** `docs/research/energy-analyzer-study.md:9`

**Issue:** The index defines `outcome` as "what was done because of the study, each item with its landing commit or slug".
Neither the energy study's outcome nor the decisions added to the farm trial's outcome name one.
