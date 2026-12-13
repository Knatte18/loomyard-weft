```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, what outside the touched lines reads, calls or describes it, and whether the diff covers it.

**Per change**

| Change | Set found | Covered? |
|---|---|---|
| `ChainCommit` gains committer fields | `firstParentChain` and `runBoltSquashImport` conversions, `TestFirstParentReads`, `gitrepo/doc.go`, `twins` (unchanged by plan) | yes |
| Log format and `chainFieldCount` | `FirstParentChain` parser | yes |
| `ImportChain`, `ExpireUnreachableReflog` | pinned list in `gitrepoboundary_test.go`, `gitrepo/doc.go` | yes |
| `Action.Chain` and `KeptTip`, `Snapshot.BoltSquash`, three action kinds | runner registry, `fabriccore/doc.go` | yes |
| `OutcomeLeaseRejected` classed ahead of `ErrPushRejected` | `Class == OutcomeFailed` readers (`cleanup.go:187,195`, `pushside.go:461,465`); other lease-error producers (`destroy.go`, `pushclassified.go:441`, which returns no error) | not confirmed: I traced no `destroy.go` lease error through `outcomeClassOf` into those readers, so no finding |
| `KindRemoteBranchUpdated` also covers the board | its doc comment | yes |
| `realignBolt` expires reflogs | pull, reconcile, push retry, `readBoltRealign`, fabric-boundary background, `housekeeping.go` header | yes, except F3 |
| Board history is folded | ended-set walk, `reportengine` (`boardhistory.go`, `raddle.go`, `doc.go`), `docs/overview.md:517` | **no**, F1 |
| `fabric.bolt_squash` | `ConfigSpec`, template, beamcli wiring, config-layers categories | yes, except F2 on its test |
| `KindBoltSquash` | `importance.go` lists and doc comment | yes |
| `State.bolt_squash`, `Deps.BoltSquash`, tick step, re-exec gate | dobby `doc.go`, `docs/overview.md` | yes |
| Destructive-guard rows, builder cap | their tests | yes |
| Declared PATTERN changes | `PATTERN.md`, both background files; `TestRealignVerdict`, named by the new background, exists | landed |
| Commit messages | subjects only, no trailers | nothing to judge |

**Findings**

**F1 — MEDIUM, `decision` (the doc half is `design`), `docs/overview.md:517`, `internal/reportengine/doc.go:193`**

The squash removes history that `lym report` reads, and both documents still promise it.

- `reportengine` reads "the stores at the board tip and, from the board's history, every store a prune removed" (`doc.go:193`, `raddle.go:69`).
- It reads done spans and labels from older board commits, walking the whole history for a zero `Since` (`boardhistory.go`, `listBoardHistory` and `readOlderLabels`).
- After the first squash, everything before the cutoff is one baseline tree. A raddle store or entry pruned before then is gone from `lym report raddle`, and its landing loses its label and time join.
- After later squashes, anything added and pruned within one folded day is lost the same way. Surviving done times move to the last commit of the day.
- `docs/overview.md:517` still says `lym report raddle` reads a removed store from the board branch's history.

The decision record's Constraints call the ended-set walk "the one reader of the board branch's older history". That is false, so the parent should hear it before the switch is turned on.

Fix: state the limit in both documents, and defer the loss of report data to the run's parent.

**F2 — BLOCKING by the constraint rule (borderline, judge it), `design`, `internal/fabricengine/broadsquash_test.go`, `TestLoadConfig_ReadsTheBoltSquashSwitch`**

`PATTERN-fabric-core` says "The engine holds no narrow test of one rule, helper or corner", and this is a narrow test of one config key. Plan card 8 asks for it, so the constraint and the plan conflict, and the prompt says the constraint wins. I did not check whether `fabricengine` already holds other `LoadConfig` tests.

Fix: fold the two assertions into the squash flow test.

**F3 — NIT, `consistency`, `pattern/PATTERN-fabric-boundary.md:159-164`**

The background says the expiry drops only entries "no tip reaches". For the branch and tracking refs, git drops entries that the ref's own tip no longer reaches, even when a `set-aside/` tag still reaches them. Only `HEAD` uses every ref. `housekeeping.go`'s comment on `expireRealignedReflogs` states this correctly (card 9 dictated the looser wording).

Out of lens: the `(test)` mark on the new fabric-boundary overview line sits over a rule its background says no test enforces. Card 9 prescribes that line.

**Tool calls** (no throwaway repository created)

1. grep for outcome-class readers and lease-error producers: the manifest had only `outcomeClassOf`.
2. grep for board-history readers and kind consumers: not in the manifest.
3. grep of docs, contracts and patterns for history and reflog claims, and for `TestRealignVerdict`: not in the manifest.
4. `docs/overview.md:512-518` and grep for trailer and `Log` readers: to find features that read board history.
5. Read `unmadeOriginCommit`, `committedfile.go` and `trailercommit.go`: to tell whether they read the board or records and code branches.
6. Read `reportengine` `boardhistory.go`, `doc.go` and `landings.go` excerpts: to confirm what the reports read from older board commits.
