```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the amendment (commits `81d2d5843`, `023878b7c`, merge `02f7784d0`).

**Per function or branch: the case I ran, and whether it is correct**

- **`providerlessPairRegistration`** (`smoke_helpers_test.go`), case `reedConfig` = the bad-reed closure, with the mouse line present and then absent. Present: it builds the hub with the swapped reed config, as before. Absent: `tb.Fatalf` on the template's `tb`, as before. Correct.
- **`wiredPairRegistration` / `newWiredPairFixture`**, case: a test copies the template, and `lymcwd.Resolve` fails. It fails the test with `t.Fatalf`. The slug comes back as `wiredPairSlug`, and `badReedUpSlug` equals it. Correct.
- **`reseed`** (`smoke_prebootstrap_integration_test.go:178-184`):
  - No seed file (the first fixture has no seed): `os.IsNotExist` is tolerated, then the seed is written. Correct.
  - A committed go seed: the file is removed and the llm seed written. That leaves an uncommitted change, which the next `start` commits in its step 3. Correct.
- **Subtest "resume reconciles the hub config before arming"**:
  - Stamp-missing branch: one `Errorf` became `Fatalf`. That is stricter. Correct.
  - Broken-loom.yaml path: the assertions match the old test. Correct.
- **`requireStartRefusal` on the go-driver case** (it now runs after the resume subtest wrote the stamp): the stamp assertion at `:264` passes whatever `start` does, because the stamp exists before `start` runs. The check reports a pass it cannot fail. **Incorrect** (F-a).
- **`requireStartRefusal` on the llm-driver case** (it now runs after the go-driver `start` seeded and committed `status.json`):
  - `seedAndCommitBootstrap` gets `ErrSeedExists` and takes the re-entry path (`sharedbootstrap.go:141-176`). It skips `writeRunUsage`, the stencil pins and the friction clear. `refuseOwnedElsewhere` and `refuseByAct` now judge an existing status file (`ownercheck.go:129`).
  - The helper accepts any `ok:false` with exit 1. So the case no longer pins that a first llm bootstrap reaches reed Up and refuses there.
  - A refusal from an earlier gate would pass unnoticed. Weak (F-b).
- **"wrong-parent seed" `step`** (status file now present): the disagreeing seed is refused at `bootstrapStageSeed` (`sharedbootstrap.go:122-127`), before the status file is consulted. The expected kind `unseeded` and the `rm` message still follow. Correct.
- **Cascade on failure**: if the resume subtest dies before it restores loom.yaml, every later `start` refuses at the config load. `requireStartRefusal` then fails on the missing stamp, and the go-driver step fails on its kind. The failure is loud, not swallowed. Correct.
- **`battencli` `intentionallyNil` entry for `CommentLintExtensions`**: a nil seam that batten never reads. Correct.
- **Merge `02f7784d0` ratchet numbers**: these are the parent's own lowered values. Correct.

**Findings**

- **F-a: MEDIUM, design.** Location: `internal/loomcli/smoke_prebootstrap_integration_test.go:262-266`.
  After the fold, the stamp check in `requireStartRefusal` can no longer fail. The resume subtest writes the stamp at `:234`, before any `start` runs. So "the start gate reconciles the hub's config before reed comes up" is no longer checked by any of the three start cases. The only other stamp check, `smoke_resumearming_test.go:42`, pins `resume`, not `start`.
  Fix: before the start cases, remove the stamp file (`hubStampPath(loc)`) in `reseed` or in `requireStartRefusal`. Alternatively, run one start case on a pair that is still unstamped.
- **F-b: LOW, design.** Location: `internal/loomcli/smoke_prebootstrap_integration_test.go:246-259` and `:298-304`.
  The llm-driver `start` now runs on a pair whose `status.json` the go-driver `start` already committed. It takes the re-entry path in `seedAndCommitBootstrap` (`sharedbootstrap.go:141-176`), not a first bootstrap. `requireStartRefusal` accepts any `ok:false`, so nothing shows that this `start` still refuses at reed Up rather than at an earlier check.
  Fix: assert that the refusal names reed's config error, or remove `status.json` in `reseed` as well as the seed.

**Tool calls**

- Read `internal/loomcli/sharedbootstrap.go:60-230` and `shedrun.SeedFile`, to trace the re-entry path a second `start` takes on the folded pair. My context held only grep fragments of it.

No throwaway repositories were created.
