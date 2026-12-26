---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tiers.go:373
    summary: "The option check knows only a leading \"-\", so an all_targets value with an MSBuild switch spelled with \"/\", such as \"All.sln /p:RunSlowTests=true\", is split. It ran as one valid command before the change; now All.sln runs without its property and a second command has no project."
    fix: "In scopeInvocations, treat a word as an option when it starts with \"-\" or is a slash switch: \"/\" then letters, ended by \":\" or the end of the word, as in \"/p:X=1\", \"/m:4\" and \"/nologo\". A bare \"/\" prefix check is wrong, since an absolute path to a project starts with \"/\" too. One way is a documented package variable compiled from `^(-|/[A-Za-z]+(:|$))`, used in place of strings.HasPrefix (tiers.go does not import regexp yet). Name both forms in the places that state the rule: internal/gatecli/doc.go (\"unless one of them starts with `-`\") and docs/dotnet-hub.md (\"a value holding a word that starts with `-`\"). In internal/gatecli/tiers_test.go, extend the existing row \"a whole run under the dotnet scoper keeps all_targets that hold an option in one invocation\": also give tier0 the all_targets \"All.sln /p:RunSlowTests=true\", request tiers 0 and 1, and expect \"tier0 all dir=. All.sln /p:RunSlowTests=true\" beside the tier1 line. Unverified: that the extended row fails when the slash form is dropped from the check."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tiers.go:373
    summary: "An all_targets of only spaces gives no words, so under the dotnet scoper the split leaves a whole run with no invocation, and the tier passes without running a test. Before the change it ran dotnet test once in the tier's dir."
    fix: "In scopeInvocations, split only when there is more than one word: add `len(allTargets) > 1` to the condition that guards the Chunk loop. One word and no word then keep the single invocation runsWhole starts with, which is what a one-word split makes anyway. No new test is needed."
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: docs/dotnet-hub.md:57
    summary: "The new sentence says to name one solution file for a whole run that may go to the farm, right under an example tier with results: trx, which never goes to the farm however many projects it names."
    fix: "In docs/dotnet-hub.md, replace the sentence \"A run over several projects stays on the calling machine, so name one solution file for a whole run that may go to the farm.\" with: \"A run over several projects stays on the calling machine, and so does any run of a tier with `results: trx`. For a whole run that may go to the farm, name one solution file and leave `results` out.\" Break it as one sentence per line. The rule it states is in lymnet/farmcore/placement.go RunBar (BarResultsFile, BarCountedInvocations) and docs/gate-farm.md."
---

The diff makes the change the board entry asks for.
A whole run under the `dotnet` scoper runs once per project, and the green record judges a module's invocations together.
I confirmed on SDK 10.0.116 that `dotnet test A.csproj B.csproj` fails with `MSB1008`, which the entry had only read from the code.
I did not run a whole gate over two real .NET test projects.

What the focus asked, and where it came out:

- **`recordPass` and `ranAllTargets`: correct.**
  A failing project gives a non-zero exit, so `RecordsPass` refuses the pass and nothing is written.
  One project of two, or a partial invocation in the module, is not whole.
  Two passing invocations write the same key twice, and `joined` keeps one entry.
- **`subtract` and `carriesOverInert`: correct.**
  `carriedWhole` is set only for a whole entry or an inert carry, so the Go package path is unchanged.
  Explicit targets in another order than `all_targets` are only left unrecorded, which is safe.
- **Callers of the planned invocations: none assumes one invocation per module.**
  The farm claim in the guide holds for several projects; F3 is about the advice beside it.
- **`scopeInvocations`: only the dotnet scope kind sets `oneTargetPerInvocation`.**
  The option rule is too narrow (F1), and a blank value is mishandled (F2).
- **Comments, docs and tests: they agree with the code**, apart from what F1 and F3 name.

### [MEDIUM] MSBuild switches spelled with a slash are split off as targets

**Location:** `internal/gatecli/tiers.go:373`

**Issue:** `scopeInvocations` keeps `all_targets` in one command only when a word starts with `-`.
`dotnet test` also takes MSBuild switches such as `/p:RunSlowTests=true`.
On SDK 10.0.116, `dotnet test A.csproj /p:RunSlowTests=true` takes `A.csproj` as the project,
and `dotnet test /p:RunSlowTests=true` alone fails with `MSB1003` in a directory with no project.
So a tier with `all_targets: All.sln /p:RunSlowTests=true` worked before the change and breaks now.
Its first command runs without the property, and its second fails or runs whatever project the tier's `dir` holds.
In that second case the tier can pass with the slow tests never run, and the pass is recorded as whole.

### [LOW] A blank `all_targets` passes without running a test

**Location:** `internal/gatecli/tiers.go:373`

**Issue:** `decodeTier` refuses only an empty `all_targets`, so a value of spaces loads.
`strings.Fields` then gives no words, the loop over `slices.Chunk` adds nothing, and `runsWhole` stays nil.
`runListed` prints that the scope is empty, and the tier passes with nothing run.
Before the change the value gave one invocation with no target.

### [NIT] The farm advice does not fit the example tier above it

**Location:** `docs/dotnet-hub.md:57`

**Issue:** The example tier sets `counter: vstest` and `results: trx`.
`RunBar` keeps such a run on the calling machine before it looks at the number of invocations.
A reader who follows the advice and names a solution file in that tier still gets no farm run.

## Rejected

- `lens:code-scope`, LOW: `A.csproj B.csproj -c Release` still goes into one command and fails with `MSB1008`.
  The board entry is about a value that names projects, and that case is fixed.
  This value failed before the change too, it fails loudly, and the guide says so and names the way out.
