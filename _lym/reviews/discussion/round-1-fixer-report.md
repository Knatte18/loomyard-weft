---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer-report — discussion

F6 is `decision`-class and goes to the parent; this report leaves it out.

## Changes

- **F1 (D11):** D11 now names the exact command, `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./internal/websterengine,./internal/webstercli,./internal/webstercore`.
  It states that the run judges tier0 only, so the tier1 flows land as skipped, and names the stderr line `redundancy: <pkg> (<n> tests)` as evidence.
  Its rationale pins the tool facts: `splitPatterns`, `requireSameTags` and the header tags, the default tags, `tierSelection`, and the splice tests.
  The stale whole-report header goes to the plan-writer notes as a follow-up note, and the D11 criterion matches.
  Premise checked: `cmd/testtiming/splice.go:23,34`, `redundancy.go:19,225,274`, `main.go:220`, `docs/benchmarks/test-redundancy.md:3`.
- **F2 (D3, D5, D10):** D3 drops the master and verify exemptions.
  It keeps the clock, sleeper and id source, plus `gateFake`'s `outcome`, `head`, `recordPreFix` and `commitLog` seams by name.
  It names the scripted master, the scripted gate fixers and `gateFake`'s `verify`, `readLog` and `changedPaths` seams as stand-ins.
  They stay only as standing fakes, and no new test uses them.
  D5's run level now goes through `realMasterStarter` over a real `shuttleengine.Runner`, and its verify gate through `verifytree.Verify` over the rig's repository.
  D10's summary of D3 and the D3 criterion match.
  The unverified fact: `realMasterStarter` runs over `shuttlefake`'s engine (`internal/websterengine/runlevel_test.go:325-328`), so it needs no LLM.
  D5 keeps the fallback that an outcome it cannot reach goes to a core row.
- **F3 (D4):** D4 exempts the git wrapper's boundary tests in `gitwrap_test.go` and `gitwrap_unix_test.go` (all `package websterengine`) and keeps `gitwrapNewScratchRepo` for them.
  The other internal tier1 tests either become D5 flow steps or move their rule into rows first, per D7.
  D4's rationale says why the rig cannot serve them, and the D4 criterion names the exemption.
- **F4 (D9):** D9 reads with `lym gate report --slug test-cut-webster` right after each whole-package tier1 call, with the call's test count and start time beside the figure.
  The rationale records that the unscoped 1936 and 2149 figures came from other tasks' runs, and the criterion matches.
- **F5 (D3):** The nil-`Git` sentence is replaced: no tier0 test reaches a git read through the geometry, checked by tier0 `git_calls` of 0.
  The fifth acceptance criterion matches.
- **Support log:** a `### Round 1` entry under Review rounds.

These checks touch only the decision record and support log, so no test was added or red-checked and no gate applies.

## Self-check

- fix-consistency, MEDIUM, D3's tier0 `--slug` "today" claim contradicts D9's rationale: fixed. It was merged with fix-claims 1, fix-proposal 2 and fix-way-forward's LOW.
  D3 and its criterion now read after a whole-package tier0 call on the final tree, and they say the unscoped report shows 0 today.
- fix-consistency, LOW, D11's follow-up note has no home: fixed, added to Notes for the plan writer.
- fix-consistency, LOW, D3 rationale cites D6 for engine tests: fixed, now D2 alone.
- fix-claims, LOW, the tier0 "today" claim: fixed, merged as above.
- fix-claims, LOW, D9's "on this machine" is wrong for records from another host: fixed, now "of any slug or host".
- fix-proposal, MEDIUM, D4's whole-file exemption keeps the reconcile and mid-merge rule tests: fixed.
  The exemption now covers only the wrapper's probe tests, the rule tests follow D7, and no other test keeps calling the builder or the merge helpers.
- fix-proposal, MEDIUM, the tier0 check has no producing run: fixed, merged as above.
- fix-proposal, LOW, the gate-fixer scripts are left unclassified: fixed. D3 and its criterion name `fakeFixer` and `fixerScript` as stand-ins for `gatefixer` (`docs/research/no-fake-other-modules/webster-shed.md:62`).
- fix-way-forward, LOW, the tier0 "today" claim: fixed, merged as above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
