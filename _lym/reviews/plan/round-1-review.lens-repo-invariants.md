```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens. For each card, check seam-struct coverage, tier tags, doc text a card falsifies and gate-passing card order.

**Per card, each invariant checked:**

- **Card 1**
  - Seam: `Request`, `Response` and `Options` get no field from this card, and no reflective test covers creelengine structs. Held.
  - Tier: the new rows go into the existing `TestDaemon_Lifecycle`, so there is no new test file. Held.
  - Doc: `creelengine/doc.go` is extended. Held.
  - Order: the card needs only the dependency's `IsBrokerVerb` and `Request.Broker`. Held.
- **Card 2**
  - Seam: no reflective test walks `Runner` or `Run`; the only reflective walk is envkit's over `shedrecipe.Env`. Held.
  - Completion-signal scan:
    - `completionSignalScannedFiles` is the only test that pins file names (`wait.go` among them), and the card edits it.
    - The moved members return no verdict.
    - No scan names `run.go`, and `paneinputs.go` and `shellnudge.go` hold no audited return.
    - Held.
  - Ratchet: the same card lowers both `fileLengthRatchet` entries. Held.
  - Doc:
    - `PATTERN-reed-panes` names `Runner.Inject` by symbol only (`pattern/PATTERN-reed-panes.md:90,95,121`), so moving it unchanged falsifies nothing.
    - `PATTERN-daemon-wakeups:217` fits the join.
    - `shuttleengine/doc.go` is edited.
    - Held.
- **Card 3**
  - Order: After 1 and 2; the strandbroker types come from the dependency snapshot. Held.
  - Doc: the strandbroker, creelcli and loomcli `doc.go` files are all extended. Held.
  - File length: one risk; see finding 1.
- **Card 4**
  - The `allowedImports` edit and the `seam_enforcement_test.go` header are both named. Held.
  - Order: After 2 and 3. Held.
- **Card 5**
  - Order: After 2, 3 and 4. Held.
  - Doc: `gatecli/doc.go` is extended. Held.
- **Card 6**
  - The burlercli and weavercli `doc.go` files are extended. Held.
  - battencli's `doc.go` was not checked: no tool calls were left.
- **Card 7**
  - Doc and order. Held.
- **Card 8**
  - Seam: `shedarbiter.Deps` gains `Brokered`, but `shedrecipe.Env` does not reach `shedarbiter` (a grep of `internal/shedrecipe` found no `shedarbiter.` reference), so envkit's `collectSeamStructs` never walks it. Held.
  - Ratchet: `wiring.go` is not edited, and the files it edits are under the cap (`cli.go` 584, `start.go` 739, `resume.go` 368, `drivewiring.go` 522, `arbiter.go`; `shedarbiter/call.go` 615). Held.
- **Card 9**
  - Doc: the orchroute, creelengine and creelcli `doc.go` files are extended. Held.
  - Order: the card edits `daemon.dispatch` and creelengine's `doc.go`, as card 1 does, but has no `**After:**` on card 1. It uses nothing card 1 creates, so its own gate passes from the prior state. Held.
  - File length: one risk; see finding 1.
- **Card 10**
  - Order: After 2 for `NoBrokerRequest`. Held.
  - Doc: the reedcli, areacli and orchcli `doc.go` files are extended. Held.
- **Card 11**
  - Tier: the test is tier2 in creelcli, beside `smoke_tmux_test.go`, which already carries `tiergate.Require`. The `TestMain` file `testmain_test.go` carries no tier tag and needs none. Held, as long as the new test goes into a tier2 file and not a tier0 or tier1 file. The card names no file.
  - Order: After covers every card it drives. Held.

**Findings:**

1. **LOW, design** — `_lym/plan/09-creel-parent-from-daemon.md` (`creelcli#postCmd`) and `_lym/plan/03-strandbroker-client.md` (`creelcli#BrokerDial`).
   - Summary: card 9 grows `postCmd` in `internal/creelcli/cli.go`, which has 958 lines against the 1000-line cap and no ratchet entry. Card 3 adds `BrokerDial` beside `clientSeam`, which lives in that same file, and names no file for it.
   - Neither card states a line budget or a new file, so together they can push `cli.go` past `PATTERN-file-length`'s cap.
   - Evidence: `wc -l internal/creelcli/cli.go` gives 958; `internal/creelcli/cli.go:331` holds `func postCmd`; `cli.go:57` holds `type clientSeam`; `cmd/lym/filelength_test.go:27-59` has no creelcli entry.
   - Fix: card 3 puts `BrokerDial` in a new file, `internal/creelcli/brokerdial.go`, and card 9 states that `postCmd`'s tented branch keeps `cli.go` under the cap, or moves it out.

No other invariant is broken.

Tool calls:
1. Searched for reflective seam tests over the edited structs, and the tier tags of creelcli's test files. The manifest had neither.
2. Read envkit's `collectSeamStructs` and checked whether `shedrecipe.Env` reaches `shedarbiter.Deps`, to see if card 8's new field is walked.
3. Counted the lines of every file the cards edit and looked for CLI annotation tests, for the file-length cap. The manifest had counts only for ratcheted files.
4. Located `postCmd`, `daemonOptions`, `hubGeometry` and `clientSeam`, and read the header of `clitree_test.go`, to find which file cards 3 and 9 grow.
5. Searched the pattern and doc files for text citing `post --parent` or the members card 2 moves, for falsified doc text.
6. Searched for scans that pin `run.go` or `wait.go` by file name, and read `PATTERN-reed-panes:84-96`, for card 2's move.

I created no throwaway repositories.
