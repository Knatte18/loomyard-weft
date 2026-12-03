```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, find what reads or describes it outside the changed lines, and report what the diff left wrong.

## Affected set per change

1. **Protocol version 5 → 6** (`farmwire/messages.go`). Affected: the refusal assertions in `farmlisten/relay_test.go`, `socket_test.go` and `state_test.go`, and the field list in `farmwire/pairing_test.go`. All are updated, and a search finds no "protocol 5" left outside `_lym`. Covered.
2. **New wire fields** `LeaseAnswer.Trees` and `RunRequest.BaseTree`, `PackBytes`, `Removed`. Affected: `pairing_test.go`'s field list and the protocol prose in `farmwire/doc.go` and `farmserve/doc.go`. All updated. Covered.
3. **A lease outlives its run** (farmserve `endRun`, the `serveClient` loop, `FarmLease.receive`). Affected:
   - Package docs: `farmlisten/doc.go`, `farmserve/doc.go`, `gateslot/doc.go`, `farmwire/doc.go`. Updated, covered.
   - The `farmlease.go` type and `Run` docs. Updated, covered.
   - File headers `farmlisten/socket.go:1-2`, `farmlisten/relay.go:1` and `gateslot/farmlease.go:1`. Not updated: finding F2.
   - The ramroot trim test's release step. Updated, covered.
4. **The budget re-run now runs on the farm** (`farmroute.go` `rerunOnFarm`, `rerunOnOwnSlots` removed). Affected:
   - `docs/gate-farm.md:125` is updated.
   - `internal/gatecli/doc.go:663` is not updated: finding F1.
   - `gatecli/doc.go:99` and `:542` still hold.
   - `rerunOnOwnSlots` has no callers left.
5. **`farmCandidates(listen,…)` and the one-host listener** (`farm.go`, `farmssh.go`). Affected:
   - `farm.go`'s `Long` help and `docs/gate-farm.md:85-91` are updated.
   - `internal/gatecli/doc.go:466` is not updated: finding F3.
6. **`pickListenAddress` and `pair --listen`** (`pair.go`). Affected:
   - `pair`'s `Long` help, `docs/gate-farm.md` and `farm_test.go` are updated.
   - `internal/gatecli/doc.go:414-415` is not updated: finding F3.
7. **The farmTree interface** (`Delta`, `Write(w, delta)`). Affected: `hookedTree` and `farmrun_integration_linux_test.go`, both updated. The other callers (`heavytree_test.go`, `farm_integration_linux_test.go`, `pair_integration_linux_test.go`) only matter for compiling, which is the gate's job. Covered.
8. **New gitrepo git-running methods.** `TreePack`, `WorktreeChanges`, `TakePack` and `CheckOutTree` are pinned in `cmd/lym/gitrepoboundary_test.go`. `HeadTree` and `PresentTrees` read through `readGoGit`. `WriteFilesTar` runs no git. The `gitrepo/doc.go` and `treestream.go` headers are updated. PATTERN-gitrepo-client-boundary is met. Covered.
9. **Tree store in the RAM root** (`lymdirs` names, sweep, trim). PATTERN-lym-files is met, since the names come from `lymdirs`. The `farmserve/doc.go` trim and sweep prose, the `ramRoot.boundMB` comment and the `DefaultCacheBoundMB` doc are updated. Covered.
10. **PATTERN-gate-farm, "which of the caller's files travel".** A pack of tree and blob objects is still the tree, and no commit or history travels. No violation.
11. **Declared PATTERN changes:** the directive declares none, so there is nothing to check. **Commit trailers:** the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and the record asks for no bug fix. Nothing to flag.

## Findings

- **F1**
  - Severity: MEDIUM. Class: consistency.
  - Location: `internal/gatecli/doc.go:663`.
  - Summary: The package doc still says "A farm run's budget re-run takes the tier's slots on this machine, since the farm lease ends with the run." The diff makes the opposite true: the re-run runs on the farm under the held lease (`farmroute.go:208`, `:228-236`).
  - Fix: say that a farm run's budget re-run runs on the farm under the attempt's own lease, as a follow-up run.
- **F2**
  - Severity: LOW. Class: consistency.
  - Location: `internal/farmlisten/socket.go:1-2`, `internal/farmlisten/relay.go:1`, `internal/gateslot/farmlease.go:1`.
  - Summary: These file headers still describe one run per lease:
    - socket.go: "each connection carries one lease and its run"
    - relay.go: "one run's relay … from the lease to the run's end"
    - farmlease.go: "a lease of slots on the farm and the run under it"

    The diff changed the type docs and `farmlisten/doc.go` to say a lease carries its runs one after another.
  - Fix: reword each header to name a lease and the runs under it.
- **F3**
  - Severity: MEDIUM. Class: consistency.
  - Location: `internal/gatecli/doc.go:414-415` and `:466`.
  - Summary: The pair section still says "Otherwise it writes the wildcard host with a free port" and never mentions `--listen`. The listen section still says "The farm is told to dial this machine's host name and every non-loopback address of its up interfaces." The code now does two things the doc does not say:
    - `pickListenAddress` keeps the asked or written host (`pair.go:353-371`).
    - `farmCandidates` returns a host-bound address as the one candidate (`farm.go:238-246`).
  - Fix: state that pair keeps the `--listen` or written host, and the wildcard host only when neither names one. State that a listener on one address gives the farm that address as its one candidate.

## Tool calls
1. A grep for stale "protocol 5", own-slots and one-run-per-lease wording, and for the callers of the changed gatecli and gitrepo symbols. My context had no repo-wide search.
2. A read of `gatecli/doc.go` lines 495-560, a grep for budget and farm wording in `gatecli/doc.go` and `docs`, and a grep of `docs/gate-farm.md` for lease and follow-up wording. That package doc was not in the manifest.
3. A read of `gatecli/doc.go` lines 96-101 and 655-676, and greps of `docs/gate-farm.md` and the gatecli, farmserve and farmwire docs for candidate wording. I needed the exact text of the budget section.
4. A read of `gatecli/doc.go` lines 405-470, filtered to its listen and candidate lines, and a grep for wildcard and interface wording across gatecli, gateslot and `docs`. This was the pair and listen prose the change affects.

I created no throwaway repositories.
