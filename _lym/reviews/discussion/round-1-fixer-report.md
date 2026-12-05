---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Took the first of the two choices but keyed it on the scope kind `go-packages`, not the gate extras kind `go`: the gate extras kind covers the guard step, markers, carry-over and prebuild, none of them a Go package boundary, so a later row reusing it for its guard step would join the overlap count (self-check, fix-proposal lens)."
  - id: F4
    disposition: fixed-differently
    reason: "Extended the exempt rule as proposed, but as a rule (each file that holds a registry entry or implements a kind, plus the three scope-kind packages) rather than a closed file list, and stated that every other Scope site reads its literals from the row: the tree holds kind-code literals in more files than the proposal listed, such as internal/gatecli/dotnetscope.go and internal/farmlisten/dependencies.go. internal/loomshed/docgo.go is not a kind implementation, since its check runs on every plan (internal/loomshed/docgo.go:122-135), so it moved to the Scope plan-check sites and D5 gives it a reading instead of an exemption."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 1 fixer-report — discussion

All changes are to `_lym/discussion/decision-record.md`. F10 is `decision`-class and left to the parent.

## Changes

- F1: D2's Gate group gains the narrowing source field. D5 states that only the go row sets it (`.go`, `testdata`), so `gateslot.Config.NarrowingTrusted` stays false for none, dotnet and python.
- F2: D2's Files group splits the build-config facts into two lists, each with its reader: the shell guard's refused extensions and the fixer cap's base names and extensions, with the per-row values from `rows.go:311` and `fixcap.go:23-26`. The shell guard's extensions are written dot-led (`.go`, `.mod`) to match F9's "after its dot" rule. `.fsproj` and `.vbproj` join neither list. D5's every-hub bullet names which list each site reads.
- F3 (fixed differently): Scope names `computeOverlap`'s Go package overlap. D5 gives it the reading "source extensions of the rows whose scope kind is `go-packages`".
- F4 (fixed differently): D6's exempt set covers each file that holds a registry entry or implements a kind, plus `internal/dotnetimpact`, `internal/pythonimpact` and `internal/impactset`. D6 states that every other Scope site reads its literals from the row. Scope names the kind implementations.
- F5: D2's rationale names both readers of the test-file patterns. D5's every-hub bullet adds the fixer cap's union reading and states that python's patterns, once set, join the union in every hub.
- F6: the citation check moves to the every-hub bullet, with the glyph-alphabet-rows reading and its Go package walk behind the go row's extension and fixture directory.
- F7: the formatter leaves the plan's-row bullet for a new reading by file extension. D1 refuses a source extension that two rows share, and the D1 acceptance bullet adds that case.
- F8: the farm block no longer lists cache directory names. D3's toolchain kind names its cache directories by `lymdirs` constants in its server registry entry, and the PATTERN-lym-files line matches.
- F9: D1's Bound is replaced as proposed, with "file facts" reworded to "facts" (self-check). D1 refuses an extension that is not lowercase letters and digits after its dot, and the acceptance bullet adds that case.
- F11: D5 adds the exception for plans naming `dotnet` or `python`. The D1 resolution bullet adds `python` resolving with glyph checks off.
- F12: D3's value-handoff rule is scoped to consumers that load a hub's config. It names the farm server and the shell guard as readers through the one load in `internal/langtable` (new). The PATTERN-test-only-code line matches (self-check).
- Gate repair: the citation check refused the possessive form of `internal/langtable` on the F12 line, since the package does not exist yet. The sentence now cites it as `internal/langtable` (new).
- F13: D6's Bound states that a literal holding an extension inside a longer string passes the scan, and review reads such a site.
- F14: Open risk 1 is dropped. The first Auto-mode assumption keeps the pick, adds that a new language then takes a lym release, and cites the entry's Open list naming shipped with lym as one option.

No test was added or changed, since the target is a decision record. No red-check applies.

## Self-check

- fix-proposal, MEDIUM: an absent test-file pattern list on the plan's-row path would match nothing and loosen the fixer cap. Merged with fix-claims MEDIUM. Fixed: D5 states that a row with no patterns reads every path as a test file, as today, and adds nothing to the union.
- fix-proposal, LOW: tying the overlap to the gate extras kind couples it to the guard step. Fixed differently: keyed on the scope kind `go-packages` (see F3).
- fix-consistency, MEDIUM: D5's opening contradicted the kind implementations Scope now names. Fixed: D5 opens "Every site named in `## Scope` but the kind implementations".
- fix-consistency, MEDIUM: D6's closed exempt list misses other literal-holding files. Fixed differently: the exempt set became a rule, and D6 states that the other Scope sites read the row (see F4).
- fix-consistency, LOW: "file facts" in D1's Bound named facts from the Gate and Plan groups. Fixed: reworded to "facts".
- fix-consistency, LOW: the PATTERN-test-only-code line was not scoped like D3. Fixed: it now names consumers that load a hub's config.
- fix-claims, MEDIUM: duplicate of fix-proposal MEDIUM, merged above.
- fix-claims, LOW: `docgo.go` is not behind a Go plan kind. Fixed: it moved to Scope's plan-check sites, and D5 has it read the `go-packages` rows' extensions, as it does in every plan today.
- fix-claims, LOW: `.fsproj` and `.vbproj` also live in the NuGet dependency reader. Fixed: D2 names the `nuget-lock` dependency kind's code too.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
