```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens: for each function and branch it adds or changes, I ran one concrete input step by step.

**Cases run**

- `watchTenterPolicy`, `Fingerprint` nil: returns nil and reads nothing. Correct.
- `watchTenterPolicy`, interval reads at +0s, +59s and +60s: two reads. Correct.
  A failed read also waits a minute, because `lastTenterPolicyRead` is set before the read. Acceptable.
- `watchTenterPolicy`, `Fingerprint` returns "" because tenting is off: returns nil and leaves the record alone. Correct.
- `watchTenterPolicy`, `Fingerprint` returns an error: the error goes to `stepFailed` and nothing is recorded. Correct.
- `watchTenterPolicy`, `ReadState` fails with an I/O error: the error is returned. Correct.
- `watchTenterPolicy`, `ReadState` hits a decode failure: it reads as `State{}`, so `seen` is "" and the new digest is recorded with no post. A change is lost. See F3.
- `watchTenterPolicy`, `seen` = "a", read = "a": nothing happens. Correct.
- `watchTenterPolicy`, `seen` = "", read = "x" (first read): records without posting. A change that came before the baseline is never told. See F4.
- `watchTenterPolicy`, `seen` = "a", read = "b", `Notice` fails: returns the error and records nothing, so the next minute posts again. Correct.
  With no orch, `Notice` goes through `handDobbyLine` to `module.Hand`. That path returns `ErrNoOrchStrand`, or the direct path's `requirePosted` error (`dobbyevents.go:21`), so the post retries. Correct.
- `watchTenterPolicy`, `seen` = "a", read = "b", `Notice` succeeds and `UpdateState` fails: the line was posted but not recorded, so it is posted again every minute while the write keeps failing. See F2.
- `tick` (`loop.go:846-920`): the watch runs after the steps that return early. A persistent error in `drivePasses`, `tearDownLeftovers`, `settleParkedRuns`, `resumeParkedRuns`, `startReady`, `clearEveryAccountWait` or `countLandings` skips the watch on every tick. See F5.
- `hubTenterPolicy`, `LoadConfig` fails: wrapped by `TentingUnreadable`. Correct.
- `hubTenterPolicy`, tenting off: returns "". Correct.
- `hubTenterPolicy`, tenting on: the confinement's `ConfigDir` comes from `fabriclayout.BoltDir(prime.HubPath)`. That matches `cfg.BoltDir`, which `ConfigDirs` sets to the same path when Bolt exists. Correct.
- `hubTenterPolicy`, operator edits and approves the policy, or reverts it to the approved content: a notice still goes out claiming the next launch is refused. See F6.
- `PolicyFingerprint`, directory missing: `fs.SkipAll` gives the empty digest. Correct.
- `PolicyFingerprint`, empty directory: empty digest. Correct.
- `PolicyFingerprint`, a link to a file inside the directory: the file's content is read. Correct.
- `PolicyFingerprint`, `configDir` itself is a link to a directory: `WalkDir` uses `Lstat` on the root, so it does not descend. `ReadFile` on the directory fails with EISDIR on every read, so the watch never works. See F1.
- `PolicyFingerprint`, a link to a directory inside the policy: EISDIR fails the whole digest. See F1.
- `PolicyFingerprint`, a file removed between the walk and `ReadFile`: `ErrNotExist` fails this read and the next minute retries. Correct.
- `PolicyFingerprint`, framing (path NUL length NUL content): unambiguous, and the walk order is lexical, so it is deterministic. Correct.
- `ConfigDirOf` and the `ForAgent` refactor: same path as before. Correct.
- `TestSpawnDetachedPush_StartsNoPusherInsideATent`: the skip variables are set to "" and checked with `== "1"` (`spawn.go:31`). The mark is "1" or "", and `Inside()` is `!= ""`. With the mark set it returns nil; without it, `ErrSpawnUnderTest`. Correct.

**Findings**

- **F1.** MEDIUM, design. Location: `internal/tenting/tenting.go`, `PolicyFingerprint` (diff lines 38–58).
  When the config directory is a link to a directory, or holds a link to a directory, every read fails with EISDIR. The watch then stops for good and only logs a step failure.
  The doc comment says "a link is read as the file it names", which hides this.
  Evidence: `filepath.WalkDir` takes the root with `Lstat` and never follows links, and `os.ReadFile` is called on every entry that is not a directory (tenting.go diff lines 40–47).
- **F2.** LOW, design. Location: `internal/dobbyengine/tenterpolicy.go:47-55`.
  When `Notice` succeeds and the following `UpdateState` fails, the change was posted but not recorded. The same line is then posted again every minute until a write succeeds.
  Evidence: `tenterpolicy.go` diff lines 124–132.
- **F3.** LOW, design. Location: `internal/dobbyengine/tenterpolicy.go:41`.
  A state record that does not decode reads as absent (`state.go:206-208`), so `seen` is "". The current digest is then recorded as a first read with no post, and a change the dobby has not yet told the orch about is lost silently.
- **F4.** LOW, design. Location: `internal/dobbyengine/tenterpolicy.go:49-51`.
  The first read only sets a baseline. Some changes come before it: a pull before the first build that carries the watch, the tenting switch turned on over a policy no one approved, or a lost record. The orch is never told about these, although the next launch is refused.
- **F5.** LOW, design. Location: `internal/dobbyengine/loop.go:920`.
  The watch runs after the tick's early-returning steps, from `drivePasses` to `countLandings` (`loop.go:888-918`). Any of them failing on every tick keeps the watch from ever running.
- **F6.** LOW, design. Location: `internal/beamcli/dobbyprime.go`, `ChangeLine`.
  A notice goes out on any change to the content, including an edit the operator made and approved on this machine, and a revert to the approved content. The line still says the next launch or restart is refused until approval.
  A read in the middle of a pull can also record an in-between digest, which posts twice for one change.
  Evidence: `tenterpolicy.go` diff lines 120–127 compare only digests.

**Tool calls**

1. Read `SpawnDetachedPush` and searched for `notifyOrch`, because the manifest lacked the test's subject and how a post with no orch behaves.
2. Read `scopedOrchNotice`, to confirm that a failed direct delivery returns an error.

I created no throwaway repositories.
