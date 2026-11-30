```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims checked every sentence the fix added or rewrote against the code at HEAD. Two claims don't hold.

1. MEDIUM. Card 9 says: "Once an active run's runner starts, the farm ends it at its timeout plus twice its grace (card 7)."
   That bound is short by one grace.
   Card 7 starts its end only once the runner "outlives its timeout plus twice the grace". It then "closes the runner's stdin and waits up to the grace for it to exit", and only after that kills.
   So the farm ends a run at up to its timeout plus three times its grace.
   Card 12's "bounds as its drain bound states" inherits the same wrong figure.

2. MEDIUM. Card 7 has a new row: "...returns no result under a deadline of 30 s, so only the closed stdin can have ended the runner".
   That claim holds only if the session's overdue timer and its grace wait do not go through the fake `After`.
   Card 7 gives the runsession test "a fake `After` that fires at once". The only use it names for `Options.After` is the `freeMB` sampler (line 64). It never says which wait the overdue end and the grace wait use.
   If either goes through the fake, the overdue kill fires at once, not only the closed stdin. The same holds for the existing `sleep 600` timeout-flag row.
   The card needs to state that those two waits run on real timers, or on a seam this test leaves real.

These claims hold:
- **`.git`:** `git ls-files` never lists a path with a `.git` component.
- **statfs:** it reports the filesystem that holds `dir`.
- **No ambient capability:** a non-root exec with none holds no capability, and ambient caps survive a non-setuid exec.
- **Unverified ambient cap:** the review already marks the `AmbientCaps` claim with `CLONE_NEWUSER` as unverified; Go's own `TestAmbientCapsUserns` supports it.
- **File descriptor 3:** a descriptor inherited through `ExtraFiles` carries no close-on-exec in the child, so it passes to the child's own children.
- **Process groups:** the prebuild runs in its own process group (`proc.ConfigureGroupKill`, `internal/gaterun/prebuild.go`).
- **Card 12's fixture:** `needsPrebuiltLym` returns true for a `prebuilt_lym` tier whose command holds no targets (`internal/gatecli/tierrun.go:80-84`), and `LYM_PREBUILT_LYM` is `gateslot.PrebuiltLymEnv` (`internal/gateslot/pool.go:32`).
- **buildvcs:** the package is standard-library only (`internal/buildvcs/doc.go:7`).
- **Memory cap:** with `MemoryLimit` 0, a command keeps the calling process's cap (`internal/gaterun/command.go:27`), so "no command carries a memory cap" holds for the sent commands.

Tool calls:
- Read `needsPrebuiltLym`, `gaterun.Command`'s memory fields, `buildvcs/doc.go`'s header and `proc.ConfigureGroupKill`. My context lacked how a targetless prebuilt tier routes, how a carried cap behaves, and how the prebuild group is set.
- Read the value of `gateslot.PrebuiltLymEnv` and `emptyTierFailure`, to check the env name card 12's fixture row uses. My context lacked both.
