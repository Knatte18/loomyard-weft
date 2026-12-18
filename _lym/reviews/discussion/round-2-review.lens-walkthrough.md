```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case and checked its end state against the decision's own purpose.

**Decisions walked**
- **D1:** an `internal/fabricengine` registration whose Build calls `addBroadPair` (D8 widens it to take a `testing.TB`), copied with `CopyRegistered`. Purpose met.
- **D2:** a one-repository registration with no pair, copied by `newBroadOneRepoHub`'s two callers (`broadsquash_test.go:39` and `broadarchiveexpiry_test.go:55`). The steps run in this order:
  - The build makes one origin under the template root.
  - The check and the fold follow the board's own upstream ref.
  - `hubAt` rebases `CodeBare` and `RecordsBare` onto the same copy path.
  - `CloneSecond(copy)` then makes a one-URL clone, because `CodeBare == RecordsBare` (`hub.go:339-347`).
  - Purpose met.
- **D2 shape refusal:** a one-repository mark is part of `name()`, so `shapeRegistration` finds no entry and stops with a fatal error (`template.go:98-100`). Purpose met.
- **D3:** broadsquash's OneRepository row now starts from a D2 copy and takes `CloneSecond` in its own test. No second-clone template is left. Purpose met.
- **D4:** battencli's catch-up tests (`catchup_integration_test.go:218` and `:244`). One adds pair `alpha` with SkipPush and the other adds none, so both copy one no-pair one-repository registration under the add-one-pair clause. Purpose met.
- **D5:** every writer in the cases above takes its own copy. Purpose met.
- **D6:** part 1 runs D2, then fabricengine, then the outcome update, with the battencli check before and after. Purpose met.
- **D7:** a package with target 2,000, measured fall 1,000, and its untouched tests named. **Not met:** see finding 1.
- **D8:** cap 66. Part 1 reads the count with the cap set to 1, then restores 66. It routes the copies through one helper and lowers the cap if the count falls below it. Purpose met.
- **D9:** parts 1 to 3 each extend the outcome while the status stays `open`. Part 4 then sets `acted-on` while recommendations 2 and 3 of the study are still unacted. **Not met:** see finding 2.

**Findings**

1. **MEDIUM, design. `_lym/discussion/decision-record.md#D7`, the paragraph on a package that misses its target, and the D7 criterion.**
   - **Summary:** the escape asks the part to state "the git calls each [test] still builds", but no step D7 names produces that figure.
     - `package_costs.latest` is a single figure for each package and tier; it has no figure for each test (`internal/gatecli/report.go:311-314`, `:402-417`).
     - The study got figures for each test from the costkit census flags with `-parallel 1` (study Method, `docs/research/test-git-call-sources.md` lines ~25-35). D7 does not name that run.
   - **Effect:** the summand that lets a package pass is self-reported and unpinned, and a reviewer cannot check the sum.
   - **Fix:** name the census run, its flags and the figure it gives for each test, or drop the summand and keep only the half-target floor.
   - This overlaps prior finding F6, so the handler may carry it as F6 instead.

2. **MEDIUM, design. `_lym/discussion/decision-record.md#D9`, "Part 4 sets the preamble and the index entry to `acted-on`", and the matching D9 Review criterion.**
   - **Summary:** after part 4, the study would read `acted-on` while two of its three recommendations are still unacted:
     - the production git-lookup cut, owned by `git-lookups-in-process`;
     - the `internal/battencli` and `internal/fabriccli` restructure (`docs/research/test-git-call-sources.md:212-228`).
   - **Precedent:** studies with partly acted recommendations keep `open` and say which parts are still open (`docs/research/README.md:575`, `:582`).
   - **Effect:** the end state misstates what became of the study, against the purpose of `PATTERN-research-preamble` (`pattern/PATTERN-research-preamble.md:3-4`).
   - **Fix:** part 4 keeps `status: open` and writes an outcome saying the template recommendation was acted on by this task and the other two are still open.

**Tool calls**
- Read `NewOneRepoHub`, `CloneSecond` and `cloneHub` in `internal/hubforge/hub.go`, to check how a one-repository copy and its second clone get their origin. My context held only the call sites.
- Grepped `BOARD_SKIP_GIT` readers, to check whether a battencli test's `Setenv` could leak into a template built on first use. Only board writes read it, so there is no finding.

I created no throwaway repository.
