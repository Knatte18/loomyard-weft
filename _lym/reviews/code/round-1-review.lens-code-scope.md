```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the decision it builds and each decision to the changes that build it.

**Decisions** (the Goal points of the board entry, plus its one `Added after Discussion` entry):
- G1: An approve that names no hub, at a terminal, lists the offer's hubs and asks which to admit, all by default. Off a terminal it refuses, naming `--hubs`. A re-approve that would leave the peer with no hub refuses the same way.
- G2: With no `--slots`, approve takes the machine's own slot capacity, prints it in the prompt, and the figure is recorded as a decision.
- G3: Every approve shows the pairing code and asks for the yes.
- G4: Add `lym version`, printing the build and the release serial.
- G5: Prove each item with rows in the existing table tests of `internal/peercli`.
- A1 (Added after Discussion, parent): the slot source order is the retired `gate.farm.slots`, then the largest `gate.slots`, then the thread default. The figure is confirmed at a terminal, and a run with no terminal and no `--slots` is refused, naming `--slots`. `lym version` lives in `internal/versioncli` with its own table test. An empty hub answer takes every listed hub except those declined with the same packages.

**Changes → decision:**
- C1: `approve.go` `runApprove` and `subjectOf` send the token, pending and change forms through one flow with the code and the yes → G3.
- C2: `admittedHubs`, `hubChoices`, `hubChoiceText`, `chosenHubs` and the no-hub refusal → G1, A1 (empty answer).
- C3: `slotCapacity` and `askedSlots`, `linkedHub.Slots` and `RetiredFarmSlots` in `link.go`, and `gateslot` `Config.RetiredFarmSlots` with `retiredFarmSlots` → G2, A1 (source order, confirmation).
- C4: the no-terminal refusal naming `--hubs` and `--slots` → G1, A1.
- C5: `cli.go` flag handling (`Changed`, `--slots` default 0), the `ask` seam and the shared stdin reader, the Long help and the flag help → forced by C1–C4.
- C6: `verbs.go` drops the old `runApprove`, and `approvedResult` reports `default_slots` as the capacity → G2 (prints the figure), and forced by C1.
- C7: the `ownUserOfferNote` wording → forced (C2/C3 made the old text stale).
- C8: `internal/versioncli` (`version.go`, `testmain_test.go`), its mount in `cmd/lym/main.go` and the Available modules line → G4, A1.
- C9: the `docs/overview.md` tree row and sandbox scenario S14 → forced by C8 (the overview tree and the sandbox coverage test in `cmd/lym/sandbox_coverage_test.go`).
- C10: `docs/gate-farm.md`, `peercli/doc.go`, `gateslot/doc.go` and `pattern/PATTERN-peer-join.md` → forced by C1–C3.
- C11: `cli_test.go`, which adds `--hubs` to existing rows, adds refusal rows and adds the subtest "an approval with no --hubs or --slots asks for both…"; the `gateslot` `config_test.go` row; `version_test.go` → G5, A1.
- C12: `approvalText` drops its "Hubs: none" branch → forced by C2, since no-hub approvals are now refused.

**Decision → changes:**
- G1: C2, C4, C11. The re-approve no-hub refusal is built in `admittedHubs` but has no row (F2).
- G2: C3, C6, C11.
- G3: C1, C11. The token, pending and change forms each assert the code and the yes.
- G4: C8, C9, C11.
- G5: C11, partly (F1, F2).
- A1: C3, C4, C2, C8, C11. The middle slot source has no row (F1).

No change traces to nothing: each untraced hunk is an edit that a traced change forces.

**Findings:**

1. **F1:** LOW, scope.
   - Location: `internal/peercli/cli_test.go`, the new subtest "an approval with no --hubs or --slots asks for both…" (diff 004, lines 957–1015).
   - Summary: G5 asks for a row proving each item of the Change. No row proves A1's middle source, the largest `gate.slots` of the live hubs, with no retired count.
   - Evidence: the only rows run the thread default (no live hub) and the retired count (`{Slots: 6}, {Slots: 3, RetiredFarmSlots: 8}` gives 8, diff 004 lines 991 and 1000). The `case slots > 0` branch of `slotCapacity` (diff 004, lines 601–605) is never reached.
2. **F2:** LOW, scope.
   - Location: `internal/peercli/cli_test.go`, the refusal table (diff 004, lines 919–931).
   - Summary: G1's "a re-approve that would leave a peer with no hub refuses the same way" has no row. `AnOfferOfNoHubAndNoHubs` refuses a first approval of a pending offer that names no hub, not a change of an approved peer.
   - Evidence: diff 004, line 928, and the change branch of `hubChoices` (diff 004, lines 541–550).

Tool calls: none, since the inherited context held everything this lens needed. I created no throwaway repositories.
