```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, running one concrete case through each.

**Per function or branch: the case run, and the result**

- `farmMachineDir`, host `fe80::1`, port `2222`: gives `fe80__1-2222`. Correct. The hosts `a:b` and `a_b` map to the same directory, which is harmless.
- `machineSetupPackages`, case 1, an empty record: gives git and tmux. Correct.
- `machineSetupPackages`, case 2, a record naming `gcc; rm -rf /`: refused. Correct.
- `machineSetupPackages`, case 3, two hubs sharing `git`: each package appears once, in the sorted order of hub paths. Correct.
- `writeFarmMachineSetup`, first pairing with no record: `UpdateJSON` creates the directory, writes the script inside the mutate and then writes the record. Correct.
- `writeFarmMachineSetup`, a bad name in the record: the mutate returns an error before the script is written, and the record is not written. Correct.
- `writeFarmMachineSetup`, `machine.json` holding undecodable bytes: `readJSONUnlocked` returns an `ErrDecode` error. `pair.go:286` refuses with that error and names no way forward. **Finding 1.**
- `writeFarmMachineSetup`, two hubs on this machine whose ssh resolves different identity files for the same host and port: each pairing rewrites the one script with its own key. **Finding 2.**
- `writeFarmMachineSetup`, a hub that was removed or moved: its entry stays in the record forever, and its packages stay in the script. **Finding 3.**
- `renderPackagesProbe`, packages `git tmux libicu-dev`: `dpkg-query -W` prints a line for each known name. An unknown name goes to stderr, which is silenced, and the closing `exit 0` keeps the probe's exit at 0. Correct.
  - Arch-qualified and version-suffixed names cannot occur, because `debianPackagePattern` refuses `:` and `=`.
  - A multi-arch package prints one line per architecture, and the parse handles that.
- `renderPackagesProbe`, a virtual name in `gate.farm.packages`: `dpkg-query` knows no package by that name and prints nothing. The name is reported lacking on every pairing. **Finding 4.**
- `renderPackagesProbe`, a farm machine with no dpkg: every package is reported lacking. This is misleading but bounded, and I found no defect beyond Finding 4.
- `lackingPackages`, empty output: every wanted package is lacking. Lines with `config-files` or `not-installed` count as lacking. Correct.
- `probeFarmPackages`, ssh exits 255 because the connection is refused: `sshRefusal` returns an error wrapping `errFarmUnreachable`. Correct.
- `probeFarmPackages`, `Permission denied (publickey)`: the error wraps `errFarmKeyRefused`. Correct.
- `probeFarmPackages`, a changed host key: the error wraps neither sentinel, so pair refuses and keeps the `ssh-keygen -R` way forward. Correct.
- `probeFarmPackages`, no bash on the farm machine (exit 127): pair refuses, naming the script. Correct.
- `probeFarmPackages`, the 2-minute bound expires: the error is `signal: killed`, so pair refuses. This matches `farmdoc.go`, which says any other failure is a refusal.
- `probeFarmPackages`, ssh missing so the command never starts: the refusal path runs, and logging `cmd.ProcessState.ExitCode()` on a nil `ProcessState` returns -1 safely. Correct.
- `pair.go` switch, unreachable or key refused: pair prints the full setup line, skips the start and exits 0. In the key-refused case the farm-start text is wrong. **Finding 5.**
- `pair.go` JSON field `farm_trusts_key`: an unreachable farm machine reports `false` even when it is paired and only down. **Finding 6.**
- `pair.go`, lacking packages: names them, then takes the start lock and starts the farm. Correct.
- `pair.go`, every package held: the "no setup step" line, then the start. Correct.
- `pair.go`, unreachable at the start after a successful probe: falls through to the "not started yet" line. Correct.
- `pair.go`, `UserStateDir` fails on Windows because `LOCALAPPDATA` is unset: the refusal's way forward says "set HOME". **Finding 7.**
- `sshRefusal` wrapping `errFarmKeyRefused`: the message text is unchanged. Its one other caller, `runFarmStart` (`farmssh.go:505`), checks only `errFarmUnreachable`, so its behaviour is unchanged. Correct.
- `farmSSHCommand`: same arguments as the old inline command. Correct.
- `answeringSSH` test stand-in: it hands `-G` to the resolver, answers the probe by its header and makes the start unreachable. Correct.

**Findings**

1. **LOW, design.** `internal/gatecli/pair.go:286`: a corrupt `machine.json` makes pair refuse with "write the farm machine's setup script: …ErrDecode…" and no way forward. The bad-name path names one (remove the record and re-pair), but a decode or read failure does not.
   Evidence: `internal/state/state.go:139-143` and `internal/gatecli/farmmachine.go:198-209`.
2. **MEDIUM, design.** `internal/gatecli/farmmachine.go:193-209`: the shared script holds only the latest pairing's `publicKey`. Two hubs on this machine whose ssh offers different keys for the same host and port overwrite each other's script before either is run on the farm machine.
   - The earlier hub's probe then keeps getting "key refused".
   - pair tells that hub to run a script which authorizes the other hub's key, so the earlier hub never becomes trusted until it pairs again, and that pairing evicts the other hub's key in turn.
   - Evidence: `farmmachine.go:207`, where `renderFarmSetupScript(target.port, publicKey, installed)` uses only the caller's key, and `pair.go:235`, where the key comes from the hub's resolved identity files.
3. **LOW, design.** `internal/gatecli/farmmachine.go:202`: record entries are keyed by hub path and never pruned. A hub that is deleted or moved keeps its packages in every later script.
   Evidence: `farmmachine.go:199-202`.
4. **LOW, design.** `internal/gatecli/farmmachine.go:218-246`: a virtual package name in `gate.farm.packages` passes `debianPackagePattern`. `dpkg-query -W` never reports it under that name, so every pair says it is lacking and asks for the script once more, even after the script installed a provider.
   Evidence: `farmssh.go:126` and `farmmachine.go:225`.
5. **LOW, design.** `internal/gatecli/pair.go:297`: in the key-refused case, the farm-start line says "the hub's gate calls start it once the farm machine answers over SSH". The farm machine did answer; it refused the key. Background gate starts then fail on the refused key, and `runFarmStart` refuses rather than retrying quietly.
   Evidence: `pair.go:291-297` and `farmssh.go:503-508`.
6. **LOW, design.** `internal/gatecli/pair.go:327`: `"farm_trusts_key": probeErr == nil` reports `false` for an unreachable farm machine, whose trust of the key is unknown. The key is misreported for a paired farm machine that is down.
   Evidence: `pair.go:291` and `pair.go:327`.
7. **NIT, design.** `internal/gatecli/pair.go:282`: the refusal names "set HOME" as the way forward. On Windows, `UserStateDir` fails because `LOCALAPPDATA` is unset or relative, which HOME does not fix.
   Evidence: `internal/standalonestate/standalonestate.go`, `stateRootFor`, which checks `LOCALAPPDATA` on Windows.

No throwaway repositories created.

Tool calls:
1. Grepped `internal/langtable/languages.yaml` for the language table's system packages, to check whether any shipped name is virtual for Finding 4, and read `state.readJSONUnlocked` for how an undecodable record fails for Finding 1. My context had neither.
