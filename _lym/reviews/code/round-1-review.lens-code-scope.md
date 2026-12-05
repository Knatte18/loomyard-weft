```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry.

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries)
- G1: the farm needs no root login; the hub reaches it only as an unprivileged farm user, and its key is never authorized for root.
- G2: root steps run once, from the operator's setup script on the farm machine: sshd, the farm user, and the RAM root as a farm-user tmpfs in `/etc/fstab`.
- G3: `lymfarm` runs as the farm user, and each run's namespaces come from an unprivileged user namespace.
- G4: the key is authorized only for the farm user, with `restrict`, and with `from=` where the verbs allow it.
- G5: `pair --ssh` and `start` work against `ssh://&lt;farm user&gt;@host:port` and refuse a root destination, naming the farm user.
- G6: the start probes refuse a `lymfarm` that runs as root.
- G7: `docs/gate-farm.md` describes the new setup and how to move a root-paired farm.
- G8 (Open for the run): every other root need in start, update or upkeep gets an unprivileged way or a setup-script step.
- G9 (Switch-over): the operator's own step after landing; no code.

**Changes → decision**
- C1, `farmssh.go` `resolveSSHTarget` farm-user check, refusal texts, `pair.go` help and flag text, `runFarmStart` refusal, `gateslot` `CheckFarmSSH` text and template `ssh:` comment → G5. Refusing any user other than `lymfarm` goes further than refusing root, but it follows from G1's "farm user of its own".
- C2, setup script rewrite (steps 3–5: packages, `useradd`, install and toolchain directories, fstab tmpfs, `PermitRootLogin no`, `restrict` key for `lymfarm`, removing the root key) → G1, G2, G4.
- C3, `farmSetupPackages`, `debianPackagePattern`, `pair` refusal of a bad package name, packages printed in `pair`'s output → G8 (package installs need root, so they become a setup step); the name check is forced because the names are written into the script.
- C4, `probeNotRoot` in `ProbeMachine`, `cmd/lymfarm` doc, `farmserve` doc → G6.
- C5, `runnerAttributes(nested)` always nested with ambient caps, `startInNamespaces` always trying nested first → G3.
- C6, removal of the run user (`RunUser`, `ensureRunUser`, `createRunUser`, `-uid`/`-gid` flags, `ownPath`, `ownTree`, `runDir.own`, `ownSharedDirs`, `Credential` drop in `RunInit`, `prepareInstallDirs`) → G3 and G8.
- C7, apt installer removal (`installer`, apt constants, `Options.AptGet`, `-test-apt-get`, `farmwire.ProvisionState.Installed`, `finishProvision` and `provision` signatures, the `farmlisten` log field), and serving without a missing package → G8. The wire field and `farmlisten` edits are forced by the installer's removal.
- C8, `mountTmpfs` keeps a mounted tmpfs as it is, with no resize → G2 and G8 (a server without root cannot remount the fstab tmpfs).
- C9, `serverFileMasks`, `makeStores`, `clearAmbientCapabilities` → forced by C5/C6: runs now share the server's uid, so masks and a capability drop are needed to keep the isolation `PATTERN-gate-farm` requires.
- C10, `FarmToolchainParent` moves `/var/lib` → `/var/lib/lymfarm-toolchains` → G8 (the lock files in `/var/lib` needed root).
- C11, `kill … as the farm user` texts (`runningError`, `farmSlotsLine`, start help, `noRootRefusal`, `prepareRAMRoot` warning) → G8 (stopping the server).
- C12, `LimitCoreDumps(true)` in `serveCommand` → forced by G3 (no root to raise a hard limit).
- C13, the rename `NonRoot` → `StandIns`, `NonRootRunnerFlag` → `StandInsRunnerFlag`, and the test call sites → forced by C5: "non-root" no longer marks test mode once production also runs without root.
- C14, `docs/gate-farm.md` (new setup, migration section, probe list, packages section) → G7. `docs/overview.md` → forced (it described a root destination and farm installs).
- C15, `PATTERN.md` and `pattern/PATTERN-gate-farm.md` new clauses, `PATTERN-test-isolation` `StartRootFarm` removal → forced rule documents (G1, G3, C17).
- C16, comment-only edits: `gaterun/child_unix.go`, `gatecli/doc.go`, `langtable` `SystemPackages`, `gateslot` `Packages` comment and template `packages:`, `lymdirs` (`FarmUserName`, install-dir and RAM-root comments, doc.go), `runner.go` `runShell`, `dependencies.go`, `openToEveryUser` → forced by C6, C7, C10.
- C17, test and kit removals (`StartRootFarm` and helpers, its test, `farmdotnetrootmode` test, apt tests, `connection_integration` test, `rootprep` test, `farmkit` `apt.go`, apt-get testdata, `TestAptCommands`, `TestAptReaders`, `ValidPackageName` rows, `export_test` entries, `lymbin.go` doc) → forced by C6, C7.
- C18, new and changed tests (`TestProbeNotRoot`, the `TestFarmPair` root refusal, `TestRenderFarmSetupScript` additions, `TestFarmSetupPackages`, `TestRun` provision rows and `ServerFileMasks_` rows, `TestRunnerNamespacesAndMounts` installdir and capability checks, the held-update lease test, the `TestServerReusesItsRAMRoot` change, the `TestDecodePairing` names, `update_test` signature edits, `serve_test` `kill … as the farm user` rows) → forced by C1, C2, C3, C4, C7, C8, C9.
- C19, the setup script stopping a root `lymfarm` (`pkill`) and `chown -R` of the install directory → G7 (the migration of a root-paired farm).

**Decisions → changes**
- G1: C1, C2, C4.
- G2: C2, C8.
- G3: C5, C6, C9, C12.
- G4: C2. `restrict` is built. `from=` is left out on the stated ground that the Windows port proxy hands sshd only the host's own address (`farmssh.go` `farmSetupScript` doc, `docs/gate-farm.md` "The key's restriction names no source address"). That fits the entry's "where … allow it" condition, so it is no scope finding.
- G5: C1.
- G6: C4.
- G7: C14, C19.
- G8: C3, C6, C7, C8, C10, C11. "Slot cgroups": the manifest's grep found no cgroup use in `farmserve` beyond the memory-filesystem type list in `namespace_linux.go`, so nothing needed root there.
- G9: none needed; it is the operator's step.

**Findings**

None. Every change traces to a goal point or is forced by one that does, and every goal point that asks for code is built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none; the inherited context held everything this lens needed.
