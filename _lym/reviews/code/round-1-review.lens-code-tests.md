```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I looked for the test that would fail if it broke, and checked whether any new test is narrower than it needs to be.

**Per critical behaviour, the test that pins it**

- **Every paired hub's packages merge into one shared setup script.** If this broke, a farm machine would lose another hub's packages when the script ran again. Pinned by `TestWriteFarmMachineSetup` (`internal/gatecli/farm_test.go:638`): the script holds `git tmux jq libunwind8`, and the returned list is checked exactly.
- **A hub that pairs again replaces only its own packages and keeps the other hubs'.** If this broke, the record would lose data. Pinned by `TestWriteFarmMachineSetup` (`farm_test.go` diff lines 35–38).
- **A package name in the record that is not a Debian package name is refused.** That name would otherwise reach a script that runs as root. Pinned by `TestWriteFarmMachineSetup` (`farm_test.go` diff lines 40–46).
- **The farm machine's directory gets a plain name for an IPv6 host.** Pinned by `TestWriteFarmMachineSetup`, which expects the literal `fe80__1-2222`.
- **The shared setup script holds the public key and the SSH port, and never the farm token.** Pinned by `TestFarmPair` (`internal/gatecli/pair_integration_linux_test.go:628-635`), now reading the script from the per-machine path.
- **A farm machine that does not answer gets the setup script named, and pair does not fail.** Pinned by `TestFarmPair` (`pair_integration_linux_test.go:636-639`).
- **A farm machine that trusts the key: the lacking packages are named, or no setup step is asked for when it holds them all.** Pinned by `TestLackingPackages` (pure parse, `farm_test.go` diff lines 49–71) and `TestFarmPair` (diff lines 507–522, through the `answeringSSH` stand-in).
- **The integration test writes the per-user state directory only inside an isolated location.** It does. `internal/gatecli/testmain_test.go:59` runs `tmuxkit.Main`, whose `setTempEnv` sets `XDG_STATE_HOME` to the test's temporary directory (`internal/testkit/tmuxkit/tmuxkit.go:607`). `lymbin.RunWithEnv` only appends to the inherited environment, so the test process and the `lym` it starts both resolve the same isolated `UserStateDir`.

**Findings**

None.

- Neither unit test duplicates what `TestFarmPair` covers. `TestLackingPackages` is a cheap table over parse corners that `TestFarmPair` does not reach: a package dpkg does not know, the `config-files` status, and empty output. The two new `pair()` calls in `TestFarmPair` test how pair acts on the probe's result, not the parse, and they sit inside the existing broad test, not in a new one.
- Some branches have no test: the refused-key branch, a probe that exits non-zero but not 255, the real `renderPackagesProbe` running against dpkg (the stand-in ignores the program it receives), and the `farm_trusts_key` and `farm_lacks` keys in the JSON result. None of these breaks would lose data or corrupt a record or run state, so by the lens's rule none is a finding.
- I found no loosened assertion. The old assertion on the setup script's path was moved to the new location, not dropped.

Throwaway repositories created: none.

Tool calls:
1. Read `internal/gatecli/testmain_test.go`'s `TestMain`, `TestFarmPair` lines 620–668, and grepped for package-config keys in the test. My context lacked whether gatecli's `TestMain` uses `tmuxkit.Main`, and the pre-existing assertions that use the setup script path.
