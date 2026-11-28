```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Set per change (covered or not)**

| Change | Set checked | Verdict |
|---|---|---|
| `OriginRunStatus` returns bytes | `pairteardown/runread.go`, `originreads`/`fabriccli` tests, card 4 | callers covered; error text changed (F4) |
| `originStatusAtTip` moved to `handover.go` | `OriginParentRunStatus`, `OriginBattenStatus`, `ReadUpstreamTakeover` | signatures covered; error text changed (F4) |
| `OriginCodeTip` uses the status codec | `pairteardown`, `battencli/codetipsettle.go`, codetip tests | covered; error text changed (F4) |
| Required seams, setters, installer | `cmd/lym/main.go`, prerunseams test, `hubforge`, `fabriccli`/`hubforge` docs, `uncontainedWrite` allowlist, seamless test repos | covered, except `pushdeferral` (F3) and doc claims (F5, F6) |
| `snapshotReader` reads `FieldSeams` | engine `doc.go` field list | not covered (F6) |
| Shed status codec | `shedengine/doc.go`, shed tests | doc overclaims (F5) |
| Push rules moved to core; unseeded refusal; merge `98be3b800` | `DiscardWorkFlag` users, clone singlerepo test texts, engine `doc.go` | texts covered; constant dropped (F1) |
| Failed-push texts and filters in core | `pull`/`bolt`/`landing`/`anchorstop` callers, kept engine wrappers | covered |
| Reconcile judge, ended and moves in core | production `ReconcileOrigin` callers, `remoteRefsLock` allowlist, deleted-name references | covered |
| Tests moved to `boardengine`; `gitkit.CommitOnBare`; `boardkit.BoardFile` | `PATTERN-test-isolation`, kit docs, `replay_integration_test` | support restated (F2) |
| New core files | `fabriccore/doc.go`, leaf-packages closed set | closed set holds; doc omits one rule group (F7) |
| `PATTERN-fabric-boundary` recorder clause | D4 wording | landed; no declared-changes list was rendered |
| Commit messages | trailers in the range | no `Pattern-Departure` trailers; nothing to judge |

**Findings**

- **F1. BLOCKING, design.** `internal/fabriccore/pushside.go:225`
  - The refusal spells `--reset --discard-work` as a literal. The flag already has a named constant, `fabricengine.DiscardWorkFlag` (`internal/fabricengine/clone.go:46`).
  - The parent's side of merge `98be3b800` built this line from that constant; the conflict resolution replaced it with a literal in core.
  - This breaks `PATTERN-code-conventions` "Named constants". Core cannot import the engine, so the constant would have to move to `fabriclayout` or arrive as a snapshot fact.
  - `pushside_test.go` asserts the same literal.

- **F2. BLOCKING, design.** `internal/boardengine/originreconcile_integration_test.go:129-143` and `:489-515`
  - The `reconcile`, `entryOf` and `branchOf` closures restate fabric's test helpers of the same names (`originreconcile_integration_test.go:132,173` and `originreconcilemoves_integration_test.go:79` in `internal/fabricengine`).
  - `entry`, `newHub`, `publishBoard`, `reconcile` and `entryOf` are also declared once per test function inside `boardengine`.
  - `PATTERN-test-isolation` says shared support is never duplicated per package. Card 12 says moved rows assert inline, "adding no helper to `boardengine_test`", and that shared support is never restated.

- **F3. BLOCKING, design (conflicts with D13 and card 7; the handler should weigh it).** `internal/fabricengine/pushdeferral_integration_test.go`, `installRunRecordPaths`
  - It hand-writes all four `RunRecordPaths` functions, a seam that shed fills in production. `PATTERN-test-stand-ins` names "a function in a seam field" filled by another module as a stand-in.
  - D13 and card 7 license a test supplying paths under its own temp repos, and the constraint wins over them.
  - Mitigation: these tests appear never to call the functions, so the "value the code never interprets" exemption is arguable.

- **F4. LOW, design.** `internal/fabricengine/handover.go` (`originStatusAtTip`), `internal/pairteardown/runread.go:136-138`, `internal/fabricengine/originreads.go:138-141`
  - D5 asks every verb to refuse and print as before, but the parse-failure texts changed.
  - The base text was `parse <statusPath> at <tip> in <root>`.
  - The `handover` text now names only the slug and drops the status file path.
  - The `pairteardown` text drops the path, tip and repository.
  - The `OriginCodeTip` text now reads `read the status record of … : parse the status record: …`.

- **F5. LOW, consistency.** `internal/fabricengine/doc.go` (`# Required seams`) and `internal/shedengine/doc.go:103-106`
  - The engine doc says fabric "keeps run records, takes a run's locks and reads a status record only through seams". The shed doc says "fabric holds only the record's bytes".
  - Both are false after this diff. `upstreamrun.go`, `codetipsettle.go`, `takeover.go` and `handover.go` still decode `shedengine.Status`. `replay.go`, `pull.go`, `add.go` and others still take paths from `shedrun`.
  - Both docs need to be limited to the push and origin reads.

- **F6. NIT, consistency.** `internal/fabricengine/doc.go` (`snapshotReader`, "The fields are:")
  - The list omits the supplied seams, although `snapshotread.go` now reads `FieldSeams`.

- **F7. NIT, consistency.** `internal/fabriccore/doc.go`
  - The added paragraphs describe every new rule group except `originrecord.go` (beam mark, origin-record read, remote-only read).

Outside my lens: `PushSideFacts.AfterRecords`, `Ceiling`, `Landings`, `OwedUnrecorded` and `RunSlug` are filled by the engine, and I saw no read of them in `stepPush`.

**Tool calls**

1. One grep call covering three searches the manifest lacked: the definition and users of `DiscardWorkFlag`; fabric's test helper declarations that `boardengine` might restate; and stale references to the deleted test files and to `OriginRunStatus`.
