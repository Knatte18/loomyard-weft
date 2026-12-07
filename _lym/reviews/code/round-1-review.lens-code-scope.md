```yaml
lens: code-scope
outcome: reported
```

Restating my task: the code-scope lens. I trace each of the diff's changes to a goal point of the decision record's board entry, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- **G1:** Pair once per host machine. The farm host trusts the machine's SSH key once, through one setup script run by hand.
- **G2:** A new hub on a paired machine reuses that pairing. It sets up its own token, listener and packages over SSH, with no new script on the farm host.
- **G3:** `docs/gate-farm.md` describes the per-machine pairing and the per-hub step.

**Per change**
- **C1. One setup script per farm machine, plus a record of every paired hub's packages:** `internal/gatecli/farmmachine.go` (`farmMachine`, `farmMachineDir`, `machineSetupPackages`, `writeFarmMachineSetup`), the new constants in `internal/lymdirs/dirs.go`, and the `pair.go` lines that write the script under `standalonestate.UserStateDir`. Traces to G1.
- **C2. The SSH package check and the pair flow that branches on it:** `renderPackagesProbe`, `lackingPackages` and `probeFarmPackages` in `farmmachine.go`, the `probeErr` switch in `pair.go`, the start skipped while the farm machine does not trust the key, and the `farm_trusts_key` and `farm_lacks` envelope keys. Traces to G2: the new hub reuses the machine's pairing and needs no script unless a package is lacking.
- **C3. `errFarmKeyRefused`, wrapped by `sshRefusal`** in `farmssh.go`: forced by C2, which must tell a refused key from other failures.
- **C4. `farmSSHCommand` extracted** in `farmssh.go`: forced by C2, since the check and the start share the ssh invocation.
- **C5. Docs:** `docs/gate-farm.md` traces to G3. `docs/overview.md`, the Farm section of `farmdoc.go`, pair's help text in `pair.go` and `lymdirs/doc.go` are forced by C1 and C2.
- **C6. Tests:** `TestWriteFarmMachineSetup`, `TestLackingPackages`, and the `TestFarmPair` changes with the `answeringSSH` stand-in. Forced by C1 and C2.

No change traces to nothing.

**Per decision**
- **G1:** C1, with C5 and C6. Built.
- **G2:** C2, with C3 and C4. The token and listener parts are built. The "packages over SSH" part is not: a lacking package still needs the setup script run on the farm host. See finding 1.
- **G3:** C5. Built.

**Findings**

1. **MEDIUM**, class `scope`, location `internal/gatecli/pair.go:300-302` (the lacking-packages branch, which asks for the setup script once more).
   - **Summary:** The diff does not build G2's "sets up its own … packages over SSH, with no new script on the farm host". A hub whose packages the farm machine lacks still sends the operator to run the setup script there. No `Pattern-Departure:` trailer on any commit in the range records this difference. Both commit messages are in `git log 1183a61e2..HEAD`, and neither carries a trailer.
   - **Constraint conflict:** `PATTERN-gate-farm` says the farm "runs as an unprivileged farm user, never root, root steps only in the farm machine's setup script" (`pattern/PATTERN-gate-farm.md`, rule line and the "Root steps only in the setup script" bullet). That forbids installing packages over SSH, so the constraint wins over the board entry here. The diff's way is right; the trailer that records it is missing. The writer explains the choice only in `_lym/landing/summary.md`, under "Packages are not installed over SSH".
   - **Fix:** Add a new commit (no amend) whose message carries a trailer like `Pattern-Departure: PATTERN-gate-farm — installing a lacking OS package needs root, which runs only from the setup script, so a lacking package still asks for the script`.

I made no tool calls and created no throwaway repositories.
