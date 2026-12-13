```yaml
lens: fix-proposal
outcome: reported
```

Fix check through the fix-proposal lens: what the carried-out proposals for F1 and F2 get wrong or break.

**MEDIUM: `internal/beamcli/dobbytriage.go`, `filingRunsInFlight`, `case ..., runfsm.NoRun:` (F2's proposal)**
An in-flight run whose batten record is not on this machine reads `NoRun`, so its notes are released at once.
- **Evidence:** `ReadRun` reads batten's record only from the local prime file (`internal/pairteardown/followup.go:47`, via `shedrun.StatusFile(prime, slug)`).
  The child record, by contrast, falls back to origin when the pair is absent (`runread.go`, `childOnOrigin`).
- **Result:** with no batten record, `Derive` cannot reach `Starting`, `Running` or `Landing` through `BattenFound` or `BattenStarted`.
  A child that is `running` and not at Finalize, on a task whose board status is set (so not `Released`), falls through to `NoRun`.
- **Case 1:** machine B drives the run, and this machine's prime records checkout has not yet received B's batten record. The board says `running · …`, and this machine's dobby lists the follow-up notes immediately.
- **Case 2:** a loom run started without batten. loom's seam still writes the board status (`internal/loomcli/wiring.go:243`).
- **What changed:** the replaced board read held the notes in both cases. The docs still say a run's note waits until the run lands, halts, pauses or is cancelled, and the old summary's reason was that "any machine can read" the board status.
- **Not verified:** how stale the prime records checkout can be on a second machine.
- **Possible change:** release on `NoRun` only when there is no child record either (`!records.ChildFound`), or treat a found, running child as in flight.

**F1's proposal:** no findings. The flag runs inside the walk's board write and reads through `ReadTasks`, as `RenamedAccountLetters` already does. It sits behind the same marker, and the upsert command carries the entry's whole `run_settings`.

Outside my lens: commit `637b89942` is titled "fix F3", but F3 is not a finding of this round.

Tool calls:
1. Read `commitstatus.go` around the board write and grepped the `SetRunStatus`/`ClaimStatus` callers. My context lacked which seams write the board status.
2. Grepped `battenshed/innerrun.go` and `runfsm/doc.go` for batten-level halts and cross-machine records. My context lacked both, and neither yielded a finding.

I created no throwaway repository.
