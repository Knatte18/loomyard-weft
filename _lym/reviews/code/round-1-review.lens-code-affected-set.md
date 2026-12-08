```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the diff's changes force outside the lines it touches.

**Affected set, per change**

- **New gate mark file in the landing queue directory** (`gate.mark`, `GateMark`, `WriteGateMark`/`ReadGateMark`/`RemoveGateMark`)
  - `internal/landingqueue/doc.go` and the `queue.go` header: covered.
  - `Entries` filters on the `.json` suffix, so the mark is never listed: covered. `Prune` goes through `Entries`: covered.
  - `pattern/PATTERN-landing.md` (Late arrival bullet): covered.
  - `internal/lymdirs/dirs.go:107` (`LandingQueueDirName` doc): **not updated.**
  - `docs/overview.md:369` (package tree line for `landingqueue`): **not updated.**
  - `pattern/PATTERN-lym-files.md:29` (list of `.lym` caches): **not updated.**
- **New config key `landing.batch_restart_min`** (`Config.BatchRestartMin`, `BatchRestart`, `batchRestartMinKey`, `template.yaml`)
  - `config_test.go` (template default, below-0 row): covered.
  - Key named in full in `docs/overview.md`, `contracts/orchrole/role-landing-halts.md`, `pattern/PATTERN-landing.md` and `pattern/PATTERN-daemon-wakeups.md`: covered (PATTERN-config-key-names).
  - Go message built through `keyName(batchRestartMinKey)`: covered.
  - The four recipe Finalize comments (`contracts/recipes/{arras,darn,hardener,sampler}-recipe.yaml:~581/315/183/268`) summarise the queue and name `batch_wait_min`/`batch_max`. They make no pre-verify or gate claim the change falsifies, so they stay accurate: covered.
- **Join watch, a new periodic wait** (`watchForJoiner`, `joinPoll`)
  - `pattern/PATTERN-daemon-wakeups.md`: entry added.
  - Its wording, "every five seconds while a batch leader's gate runs", is wider than the code, which reads only until `TakesUntil` and then once at it (`finalize_join.go:139-157`). The handler's own review already covers this prose; I note it and do not count it here.
- **Pre-verify skip** (`leftToLeader` in `preVerify`)
  - `preVerify` doc, `Finalize` type doc, `doc.go`, `docs/overview.md`, `pattern/PATTERN-landing.md`: covered.
  - `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` row: covered.
- **`landUnderLock` lead step moved into `leadQueued`; `finalize.go` shrinks**
  - `cmd/lym/filelength_test.go` ratchet lowered to 1712, matching the commit message: covered.
- **`gateAndFix`, `checkGate`, `leadBatch` and `gateChainCommit` gain a "stopped by a joining run" return**
  - Doc comments updated on each: covered.
  - Other callers of `checkResult` (`fixerrun.go:448`, `parentalign.go:200`) do not go through `gateWatched`, so they are unaffected: covered.
- **Commit messages and departures**
  - No `Pattern-Departure:` or `Loosened-Check:` trailer.
  - `TestConfig_BatchWait` was renamed and widened; every original row and assertion is kept, so no check was loosened.
  - The commit message's claim of 1712 matches the diff.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.

**Findings**

1. LOW, consistency, `internal/lymdirs/dirs.go:107`. The `LandingQueueDirName` doc says each parent's directory holds "one entry per queued run and at most one move mark". It now also holds at most one gate mark, which the diff adds at `internal/landingqueue/queue.go:36` and names in `internal/landingqueue/doc.go:10-11`.
2. LOW, consistency, `docs/overview.md:369`. The package tree describes `internal/landingqueue/` as "its entries, their outcomes and the move mark". The package now also holds the gate mark; the diff's own `doc.go` and `queue.go` header say so.
3. LOW, consistency, `pattern/PATTERN-lym-files.md:29`. The background lists everything under `.lym` that is a cache, including "the landing queue's entries and move mark". The new gate mark lives in the same never-tracked directory and is missing from the list.

No throwaway repositories created.

Tool calls:
1. Grepped for `batch_wait_min`, "move mark" and "pre-verify" across docs, code and recipes, to find readers of the changed keys and file shapes that the manifest lacked.
2. Read the recipe key lines, the `PATTERN-lym-files` list and the `PATTERN.md` entry lines, to check whether those readers needed the change.
3. Read the Finalize comment in `arras-recipe.yaml` and the lymdirs grep hit, to judge whether the recipe prose went stale and to locate the `lymdirs` description.
4. Read `internal/lymdirs/dirs.go:103-112` and `docs/overview.md:368-370`, to confirm the exact stale wording.
