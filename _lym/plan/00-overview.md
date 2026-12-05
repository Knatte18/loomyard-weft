---
format: 5
approved: false
language: go
---

# Plan: the pytest counter reads JUnit XML results, on this machine and from the farm

D3 of the decision record: a tier with `counter: pytest` and `results: junit` counts its pytest runs from the JUnit XML file the gate asks for.
On this machine the gate puts `--junit-xml=<file>` at the front of `{args}` and reads the file after each invocation.
On the farm the hub renders `--junit-xml="$LYM_JUNIT_FILE"`, the farm sets the variable to a file outside the tree,
and sends the file back in results-chunk frames ahead of the run's result, which the hub counts as a local file.
Exit code 5 reads as a zero-test pass, and a missing file fails the tier locally and has no verdict on the farm.

## Card Index

1 — pytest-tier-config — accept counter pytest with results junit and {args} in gateslot's tier validation
2 — junit-reader — the JUnit XML reader, pytest recordings and their tier1 contract test
3 — results-file-seam — move the per-invocation results-file handling out of tierrun.go and lower its ratchet entry
4 — pytest-counter — the pytest counter, the gate's --junit-xml word, its refusal and exit 5 judged as 0 on this machine
5 — farm-results-wire — farmwire's JUnit variable, results-chunk frame, request field, 32 MiB cap and protocol 10
6 — farm-results-send — the farm sets the variable and sends the file in results chunks ahead of the run's end
7 — farm-results-relay — the listener relays results chunks and the lease hands them to a receiving output
8 — farm-junit-attempt — the hub renders the farm word, counts the returned file, bars multi-invocation tiers

## Shared Decisions

### Decision: farm-path-tests

- **Decision:** The farm half of the acceptance criteria is pinned in two tiers.
  `tier0` holds the parts that need no farm: `farmBar`'s row, `farmRunRequest`'s rendered lines,
  the hub's chunk assembly (`TestFarmResultsFile`), the farm's chunk split (`TestResultsFileChunks`) and the wire's frame pins.
  `tier1`, on a live farm through `farmkit`, holds the end-to-end paths:
  a file sent back ahead of the result counted as a local one, and a missing file read as no verdict
  (`runAttemptRows`, `TestSocketWithAFarm`).
- **Rationale:** the acceptance criteria ask for one `tier0` test, but a `tier0` farm attempt would need a hand-written `farmLease`
  standing in for `gateslot` and `farmserve`, which PATTERN-test-stand-ins forbids;
  the existing farm attempt tests run in `tier1` on `farmkit` for that reason.
- **Applies to:** cards 5, 6, 7, 8

### Decision: listener-relays-chunks

- **Decision:** `internal/farmlisten` changes too (card 7), though the record's package list names four packages.
- **Rationale:** every farm frame reaches a gate call through the listener's relay, so the results chunks the record asks for
  can reach `gatecli` no other way; the change is the relay's share of the record's own design, not a scope addition.
- **Applies to:** card 7

### Decision: farm-file-in-run-tmp

- **Decision:** The farm's JUnit file is `junit.xml` in the run directory's `lymdirs.FarmRunTmpName` directory,
  the run's `TMPDIR`, rather than in the subdirectory `lymtemp.Dir()` makes below it (`runner.go:126`).
- **Rationale:** the server, not the runner, sends the file, and it must find it before it empties the run directory;
  a fixed path in the run's temporary directory keeps the file outside the tree, as the record asks,
  and lets the server open it through `os.OpenInRoot` on the run directory.
- **Applies to:** card 6

### Decision: chunks-through-the-output

- **Decision:** `gateslot.FarmLease.Run` keeps its signature;
  it hands results chunks to its output when the output implements `gateslot.FarmResultsReceiver`.
- **Rationale:** a new parameter would re-sign `Run` and every caller and `farmLease` implementer across four packages' tests,
  while the output the hub passes is already the attempt's own writer.
- **Applies to:** cards 7, 8

### Decision: one-exit-judgment

- **Decision:** `pytestCounter.readInvocation` turns the exit code of an invocation into the code the tier is judged by,
  on this machine in `invocationResults.finish` and on the farm in `runFarmAttempt`, before `finishTierRun` reads it.
- **Rationale:** the verdict, the run record, the green record, the halt code, the call's exit and `farmRerunCause` all read that one code,
  so exit 5 reads as a pass in every one of them without a branch of their own.
- **Applies to:** cards 4, 8

### Decision: tierrun-ratchet

- **Decision:** Card 3 moves the TRX directory handling out of `tierrun.go` before card 4 adds the JUnit file,
  and no later card grows `tierrun.go`.
- **Rationale:** PATTERN-file-length lists `tierrun.go` on its ratchet, so the file may only shrink.
- **Applies to:** cards 3, 4, 8

### Decision: recordings

- **Decision:** The JUnit recordings come from a real pytest through `TestPytestJUnitContract`'s `-record-junit` flag,
  run through `lym gate test`, with `sources.txt` naming each one's command, exit code, date and pytest version.
- **Rationale:** PATTERN-test-stand-ins asks for recorded answers of an outside program and a contract test that compares with them;
  the gate's run of pytest is no agent shell command, so `shuttle.deny_python` does not stop it.
  A recording rebuilt without a real run stays marked as rebuilt, and the contract test replaces it.
- **Applies to:** cards 2, 4, 8

### Decision: tier0-budget

- **Decision:** The plan's new and widened `tier0` tests add about 1 second to one `tier0` run:
  card 1 under 0.05, card 2 0.1, card 4 0.5, card 5 under 0.05, card 6 0.1, card 8 0.15.
- **Rationale:** the hub's plan tier0 budget is 60 seconds.
- **Applies to:** cards 1, 2, 4, 5, 6, 8
