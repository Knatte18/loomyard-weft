```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced every function and branch the diff adds or changes with concrete inputs, including the failure paths. I found nothing wrong.

**Functions and branches, the case run for each, and the result:**

- **`farmcore.AttemptEndOf`** (`internal/farmcore/attempt.go:103-121`): correct in every case below.
  - Zero facts gives `EndNoResult`.
  - `{Failed}` gives `EndFallback`.
  - `{Cancelled, Failed}` gives `EndCancelled`.
  - `{DeadlinePassed, Cancelled, Failed}` gives `EndDeadline`.
  - `{Finished, LowFreeSpace, Refused}` gives `EndLowFreeSpace`.
  - `{Finished, Refused, ResultsFile}` with the file not whole gives `EndRefused`.
  - `{Finished, ResultsFile}` with the file not whole gives `EndNoResultsFile`.
  - `{Finished, ResultsFile, ResultsWhole}` gives `EndVerdict`.
  - `{Finished, DeadlinePassed, Cancelled, Failed}` gives `EndVerdict`.
  - Each case gives the same end as the old switch plus its after-check (base `farmattempt.go`, removed lines 214-245 of the diff). The old after-check `finished && noVerdict=="" && results!=nil && !resultsWhole` ran only after a plain finished result, which matches the new third case's place, after low free space and refusal. The order holds: a finished result outranks a passed deadline, a passed deadline outranks a cancel, and a cancel outranks an error.
- **`runFarmAttempt`'s new switch** (`internal/gatecli/farmattempt.go:625-646`): correct in every case below.
  - When the run did not finish, `result` is the zero value, so `Refused` is false and `LowFreeSpace` is false. `Finished` gates both anyway.
  - `results == nil` makes `ResultsFile` false, so a non-pytest tier never gets `EndNoResultsFile`.
  - `results != nil` but not complete gives the same message as before.
  - On the `EndFallback` path `err != nil` is guaranteed, because `Failed` is the only way to reach it, so `err.Error()` cannot panic on nil.
  - The switch has a case for every enum value. The `EndVerdict` case is empty, so `noVerdict` stays `""` and the verdict branch runs as before.
- **`dotnetFarmRig.gate` returning a zero record** (`farmdotnet_integration_linux_test.go:209-216`): correct in every case below.
  - With an empty record list it returns a zero `RunRecord`, where it used to index `-1` and panic.
  - Subtest 1 discards the record.
  - In subtest 2 and in the umask test, an empty list would fail with `Host ""` against the machine name and print the output.
- **Moving the package aside and back** (`farmdotnet_integration_linux_test.go:259-270`): correct in every case below.
  - `aside` is under the subtest's `t.TempDir()` and `words` under the parent's, both from the same temp base, so the rename stays on one filesystem.
  - The cleanup is registered after `TempDir`, so the LIFO order renames the package back before the temp dir is removed.
  - If `rig.gate` fails with `t.Fatalf` partway, the cleanup still runs and the package goes back.
  - If the first rename fails, the subtest fails before it registers any cleanup, and nothing is left half done.
  - If the rename back fails, the subtest reports it with `t.Errorf`. The next subtest's farm run then fails visibly with "lacks", so nothing passes silently.
- **Dropping the second `restore` from subtest 2**: correct. The cleanup restores the only thing subtest 1 removes, `fixture.words`. The lock files from the first restore stay, and the `obj` directories are removed just as before.
- **`farmRig.startServer` under `serverUmask`** (`farmrun_integration_linux_test.go:265-268`): correct in every case below.
  - With `serverUmask=""`, argv is unchanged.
  - With `"077"`, the argv is `/bin/sh -c 'umask 077 && exec "$0" "$@"' <binary> serve ...`, where `$0` is the binary and `$@` the remaining arguments. `exec` keeps the pid and the process group from `Setsid`.
  - Ambient capabilities survive `execve` into a binary without file capabilities, so the server still holds `CAP_SYS_ADMIN` and the rest.
  - The pid users still work: `killServer` (`farmrun_integration_linux_test.go:317`) kills the group `-pid`, and the `/proc/<pid>/root` reads at `farmdotnet:314` and `farmrun:966` and `:1076` resolve to the server.
  - Only the umask test sets the field, and its rig never reaches those paths before `awaitState` sees the server connected, by which time the exec has happened.
  - If the shell cannot exec the binary, it exits, and `awaitState` reports that the farm never connected.
- **The umask test with `t.Parallel()`**: correct. The test no longer calls `syscall.Umask`, so no process-wide state is shared, and running in parallel is safe.

**Findings:** none.

**Tool calls:**
1. I grepped `internal/gatecli` for `startFarm`, `connect`, `reconnect`, `killServer` and the users of `r.server.Process.Pid`. My context did not show whether any of them relied on the server's own pid or argv in a way the `sh -c exec` wrapper would break.

I created no throwaway repository.
