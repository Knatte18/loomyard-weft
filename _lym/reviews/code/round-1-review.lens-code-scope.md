```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions that ask for it (lens code-scope).

**Per change → decision**
| Change | Traces to |
|---|---|
| `cmd/lym` root wiring tests folded into `TestRootWiring`, five test files removed (card 1) | D6, D1 |
| `fileLengthRatchet` entry for `dobbydeps.go` lowered 1137→1123 | D8 (forced by card 27) |
| driftengine: `backuprule.go` and `nextFreeBackup` calling it, `steprules_test.go` | D2 (backup numbering) |
| driftengine rig files (`commitstore_test.go`, `capturerig_test.go`) | D3 |
| `TestDriftVerify` table, `TestRunCapture` and `TestRunCompare` flows | D4 |
| driftengine narrow-test cuts | D5, parent and arbiter deletion entries |
| farmserve: `updaterules.go`, `provisionrule.go`, `rootrules.go`, `exitcodes.go`, their callers and tables | D2 |
| farmserve `rig_test.go`, `rig_linux_test.go` | D3 |
| `TestRun`, `TestRunSession` | D4, answerer entry on granted or waited leases |
| farmserve cited-test trims and cuts | D4, D5 |
| orchengine rig options | D3 |
| orchengine trigger table, cycle flow, restart flow | D4, D5 |
| orchengine cuts | D1, D5 |
| orchcli `choices.go` and its callers (`watch.go`, `remotecontrol.go`, both notifiers), its tables | D2 |
| orchcli rigs; start, beam and notifier flows; cuts | D3, D4, D5 |
| beamcli `dobbyrules.go`, `landrules.go`, their callers and tables | D2 |
| beamcli rig, four flows, cuts | D3, D4, D5 |
| "Format the changed source files" commit | Forced by the traced changes |

No change traces to no decision.

**Per decision → changes that build it**
- **D1:** all six package cuts. Test lines and top-level tests (without `TestMain`), merge base → HEAD:

  | Package | Test lines | Tests |
  |---|---|---|
  | `cmd/lym` | 11777→11661 | 111→97 |
  | `internal/driftengine` | 11144→10875 | 48→41 |
  | `lymnet/farmserve` | 10334→10326 | 94→91 |
  | `internal/orchengine` | 8102→7691 | 142→100 |
  | `internal/orchcli` | 7502→7204 | 80→71 |
  | `internal/beamcli` | 8027→7722 | 75→59 |

- **D2:** the new production files above. Each moved function I searched for has a row in a test file of its package. The families with no move are covered by the plan's already-pure reading or the answerer's three-family entry.
- **D3:** the rig files and options above.
- **D4:** the flows above. The orchcli "dobby's end" flow is the existing `TestWireCLI_EndDobbyMarksItsEndForTheNextDriver`, which card 24 keeps as it is.
- **D5:** the cuts. A search of the touched packages, `pattern/`, `contracts/` and `PATTERN.md` found no leftover reference to a removed test or helper name. I excluded the generic names `emptyTree`, `readFile`, `modTime` and `writeFileAt`.
- **D6:** card 1.
- **D7:** no change in the diff builds it. It is delivered by the change description, and `_lym/landing/` does not exist yet. The commit messages carry only partial per-package lists and no after figures. I raise no finding, since there is nothing in the diff to fix yet.
- **D8:** the ratchet edit. No `pattern/` or `doc.go` edit was needed by the search above.
- **Added entries:** the parent's and arbiter's deletion entries and the parent's redundancy spelling are built by the cut cards (process, with no file in the diff). The answerer's three-family entry is honoured, since no function moved for those families. The answerer's lease entry is honoured, since `serve.go` is not changed.

**Findings: none.**

No throwaway repositories created. I wrote three temporary lists under `.scratch/` (`scope-*.txt`) and removed them.

**Tool calls**
1. Grep for moved-function names in tests, the orchcli beam test names and the `filelength_test.go` diff: the manifest held no test files.
2. Removed test and helper names against references: not in the manifest (the output was mostly noise from generic names).
3. Narrowed stale-reference search and card 24 text: the plan cards were not read.
4. Per-package line and test counts, base and HEAD, plus the stale search limited to the touched packages: not in the manifest.
