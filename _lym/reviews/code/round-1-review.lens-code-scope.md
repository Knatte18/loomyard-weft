```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions that ask for it, in both directions (code-scope).

**Decisions**
- G1: profile a waiting `loom step`, the dobby and the board pusher, and name what each keeps live.
- G2: cut what they keep live that the wait or the next pass does not need.
- G3: make `gate test --gate card` release what it loaded before it waits.
- G4: give each long-lived kind a heap bound in a test that fails if it grows back.
- G5: state before and after anonymous memory in the change description.
- A1 (Added after Discussion, 2026-12-20):
  - add the SIGUSR1 hook;
  - find the holders from code plus tier1 fixture tests that drive the suspected holders, with the same tests carrying the bounds;
  - give before figures only, with after figures and live profiles left to the operator;
  - cut the pusher's work where it runs, and leave its process layout alone.

**Changes → decision**

| Change | Traces to |
|---|---|
| `dropHeld` and the idle drop of the pack index in `gogit.go` | G2, A1 |
| `ReleaseObjectMemory` | G3 (its only caller is the gate front) |
| The release call in `front.run`, `detachfront.go:512` | G3. It also covers `gate card-verify`, which shares the front; this follows from the shared code and is not separate scope. |
| `heapsignal_unix.go`, `heapsignal_other.go` and the `main.go` call | A1 |
| Rename `startHeapReport` → `heapReport` and `measureStartHeap` → `measureHeap`, with its test edits | Forced by A1's hook, which reuses them |
| `TestObjectStore_ReleaseReturnsPackIndexMemory` and its helpers | G4, A1, in part (findings 1 and 2) |
| `gitrepo/doc.go`, `PATTERN-gitrepo-client-boundary.md` | Forced by the idle drop |
| Study preamble and `docs/research/README.md` entry | Forced by `PATTERN-research-preamble` |

No change is unrequested scope.

**Decisions → changes**
- G1: partly built. The hook lets the operator profile later, and one shared holder is named from code (finding 2).
- G2: built for idle waits, not for the dobby's and pusher's growth during work (finding 3).
- G3: built.
- G4: partly built (finding 1).
- G5 and A1's figures: built. The before table is there, and the after figures and live profiles are handed to the operator.
- A1's hook: built. A1's pusher layout: untouched, as asked.

**Findings**

1. **MEDIUM, scope, `internal/gatecli/detachfront.go:512`.** The `gate test --gate card` kind has no heap bound that fails if it grows back.
   - The diff's only heap test calls `ReleaseObjectMemory` directly (`internal/gitrepo/gogit_test.go:695`). Deleting the call in `front.run` would leave that test green.
   - The only other heap test, `cmd/lym/startheap_integration_test.go:29`, measures a command's start, not its wait.
   - The change description's claim that "The heap bound for every kind is the one shared holder's test" therefore does not hold for this kind.
   - Evidence: `gogit_test.go:683-698`, `detachfront.go:510-514`, and a search of the test files for `HeapAlloc`, `HeapInuse` and `ReadMemStats`.

2. **MEDIUM, scope, `internal/gitrepo/gogit_test.go:683` (and `_lym/landing/summary.md`).** What each kind keeps live is named for one shared holder only, and the figures leave most of it unexplained.
   - A1 asks for fixture tests that drive the suspected holders. The diff drives one, a synthetic pack in `gitrepo`, and nothing in `loomcli`, `dobbyengine` or `runpusher`.
   - The description says "most of what" the step, dobby and pusher keep live is the pack index. It puts that index at about 40 MiB, against 134–187 MiB for a step and 329 MiB for the dobby.
   - It assigns the rest to go-git's offset map and collector headroom without measuring either. No other holder is named or ruled out.

3. **MEDIUM, scope, `internal/gitrepo/gogit.go:269-292`.** The growth the entry names for the dobby and the board pusher, 210–220 MiB within two minutes of work, is not cut.
   - The index is dropped only after 30 s with no object lookup, so it stays through a busy period.
   - The entry asks to drop what the next pass does not need, load it per pass, or move the work to a short-lived child. None of these is done for either process.
   - The change description says so itself: "Their working peak itself is not cut here". No added entry or ruling licenses that omission.
   - The study's finding 3 says "their peak, not their idle floor, is what they hold" (`docs/research/wait-process-live-after-figures.md`).

**Tool calls**
1. Read `internal/runpusher/run.go:90-300` and searched for heap-measuring tests and callers of `HeadContains`, `codeTipAt` and `CommitExistsAt`. My context held only the pusher's timer lines and no survey of heap assertions across the test files.

I created no throwaway repository.
