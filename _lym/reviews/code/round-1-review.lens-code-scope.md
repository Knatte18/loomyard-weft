```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the board entry, and each goal point back to the diff.

## Changes to goal points

The record has no `Added after Discussion` entries, and no commit in the range carries a `Pattern-Departure:` trailer.

1. **`runLabel` in placement, wait, move, pass-over and rerun lines** (`farmchoice.go`, `farmroute.go`), plus the `guard tier1` test row: #549.
2. **`holdsNoTierTest`, used in `farmBar` and `needsPeer`**, plus the `testless` test row: #549 ("if nothing of `tier0` is left to run, the call needs no peer").
3. **`SleepSlack` 3·√(base+4)** and the budget test row: #548. The changed reading in `lowerCounts` is forced, because both use the one allowance.
4. **File length guard markers.**
   - `card` and `//lym:watch *.go`: #542.
   - `batch`: no decision (F3).
5. **`handOver`, the per-peer `handedOver` map and the `rerunOnPeer` loop**, plus the `withdrawnByADrain` row: #540.
6. **`namePassedOver` and `passedOver`**, plus their test row: #540 ("say so in the report").
7. **`faultedMachine` and the "others first" branch in `decideRoute`**, plus two test rows: #538 (retry on another host). It applies to every farm attempt with no standing result, not only crashes. That fits #540 and the entry's opening definition of a retry on another host.
8. **`compilerPanic`, the `panic: ` marker, and the toolchain named in `markToolchainCrash`**, plus test rows: #538.
9. **`judgeRepeatedCrash` and `farmRerun.machine`/`toolchainCrash`**: #538. The entry says to retry "before any fixer runs", so a crash that repeats on a second host may reach a fixer. Traced.
10. **`fixerchanges.go`, `recordFixerStart`, and the report in `fixAndRerun`**, plus tests: #539.
11. **The files changed since an earlier run's fixer started**: #539.
12. **Docs** (`docs/gate-farm.md`, `farmdoc.go`, `doc.go`, `PATTERN-file-length.md`, `PATTERN-test-speed.md`): forced by changes 1 to 10.

## Goal points to changes

- **No fallback to the hub's machine is brought back:** holds. `handOver` returns false only where a local candidate exists, and `rerunOnPeer` never takes local slots.
- **#549:** changes 1 and 2. Built.
- **#548:** change 3. Built. 4 sampled seconds over a baseline of 0 now sits inside an allowance of 6.
- **#542:** change 4. Built.
- **#540, another host within the same call:** changes 5 and 7. Built.
- **#540, say so in the report:** change 6. Partly built (F1).
- **#540, a draining listener finishes the runs it accepted:** no change builds it, and none is needed. `startDrain` cuts only clients whose tree has not ended (`lymnet/farmlisten/drain.go`, `phase != clientUploaded`), and the farm starts nothing before that. Change 5 places a cut run again. Not a finding.
- **#539:** changes 10 and 11. Partly built (F2).
- **#538, host failure, retry elsewhere, name peer and toolchain:** changes 7, 8 and 9. Built.

## Findings

**F1. LOW, `scope`, `internal/gatecli/farmchoice.go`, `namePassedOver`**
- **Summary:** one kind of build mismatch is passed over without a line in the report.
- **Evidence:** `namePassedOver` prints only for errors that unwrap to `*farmRefusal`. `listenerLeaser.Farm` (`internal/gatecli/farmleaser.go`, the case `record.Farms[0].Peer == "" && l.peer != ""`) returns a plain `fmt.Errorf` for a farm that "names no peer, as one of an earlier build does".
- **Effect:** with another peer up, the run goes there and nothing names the mismatched peer. #540 asks for the build mismatch to be said in the report. The new text in `docs/gate-farm.md` ("A peer that refuses runs, as after a build mismatch, is passed over, and the call's output names the peer and the cause") does not hold for this case.
- **Fix:** have that case return a refusal `namePassedOver` recognises, or let it match this cause too.

**F2. LOW, `scope`, `internal/gatecli/detachfixer.go`, `settleLiveFixer` and `fixAndRerun`**
- **Summary:** two paths on which a cold fixer ran and was stopped, or could not be stopped, end without listing the files it changed.
- **Evidence:**
  - In `settleLiveFixer`, when the wait on an earlier run's fixer fails, its strand is stopped and the function returns `changes` as `""`. The gate then runs over whatever that fixer edited. The kit is available there when `on` is true, and `fixer-start.json` lies in the earlier run's directory.
  - In `fixAndRerun`, the branch where both the wait and `kit.fixer.Stop` fail returns exit 1 before `fixerChangesText` is called.
- **Effect:** #539 asks for the files a cold fixer changed to be reported from the tree. On these paths the caller learns nothing of the edits.
- **Fix:** append `fixerChangesText` on both paths when the kit is on.

**F3. LOW, `scope`, `cmd/lym/filelength_test.go:101`**
- **Summary:** the guard also joins the `batch` gate key, which the entry does not ask for.
- **Evidence:** the marker reads `//lym:only card batch darn-guards finalize`. #542 says "Run that test in the card gate when the card adds or edits a production file". `batch` is a separate key (`internal/gateslot/template.yaml:53`). The commit message and both pattern texts state the addition without a reason tied to the entry.
- **Fix:** drop `batch` from the marker and from `PATTERN-file-length.md` and `PATTERN-test-speed.md`, or have the parent accept it.

## Tool calls

1. Grep of `tierName(` in the non-test `farm*.go` files, of `stayLine` and `localPickLine`, and of the `card`/`batch` keys in the gate template. My context lacked the remaining tier-only messages and the definition of the `batch` key.
2. Read `farmattempt.go` 460–560 and grepped for `"batch"`. My context lacked the start of `runFarmAttempt` and any reason for a batch-gate link.

I created no throwaway repository.
