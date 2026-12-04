```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on one concrete input.

**Per function or branch, the case I ran:**

- **`farmserve.Run`, the `opts.AptGet == "" && !opts.NonRoot` default** (`internal/farmserve/serve.go:175`).
  - Non-root with empty `AptGet`: the installer program stays `""`. Correct.
  - Root with empty `AptGet`: it becomes `aptGetProgram`. Correct.
  - Non-root with `-test-apt-get /x`: it stays `/x` (`cmd/lymfarm/main.go:241,258`). Correct.
  - The only `installer.install` call is behind the new guard (`provision.go:470`), so nothing else runs an empty program.
- **`machine.provision`, the no-package-tool branch** (`internal/farmserve/provision.go:465-468`).
  - A .NET request on a machine whose dpkg status lacks `libicu-dev`, with git and tmux unparsed: `install` is `[libunwind8 libicu-dev]`, the branch logs and returns `[]string{}, ""`, and `finishProvision` sends `Ready:true` with nothing installed. Correct for packages.
  - A request where the machine's git version line parses and fails lym's floor: `packagesToInstall` adds `git` (`provision.go:96-97`), the branch returns ready, and `toolBelowFloor` (`provision.go:476`) never runs. The refusal the install path gives for a tool below the floor is lost. Incorrect; see finding 1.
  - Later provisions: `m.state` is read again each time, so the next one finds the same lack and skips again. Consistent. `rememberPackages` is unchanged, and the Hello lists only installed packages. Correct.
- **`provisions` test helper, its loop** (`internal/farmserve/serve_test.go:135-148`).
  - A frame that is not a ProvisionState is skipped. Correct.
  - A ProvisionState with `states == nil`: it returns without sending. Correct.
  - A body that does not decode: nothing is sent, and the subtest reports that no state was read. Acceptable.
  - Receive fails: it returns. Correct.
  - The channel has buffer 1, so the send never blocks.
- **Subtest `ANonRootServerWithNoPackageToolProvisionsWithoutInstalling`** (`serve_test.go:527-553`).
  - The answer goroutine sends to `states` before its deferred `conn.Close`. The farm sees the close, the connection ends, the redial floor calls `After`, which cancels, and `Run` returns. So the state is in the channel before `select` runs. The `default` branch is not racy, provided `opts.After` is first called at the redial floor; the existing `AHelloLists…` subtest relies on the same.
  - It is hermetic on the new code: no apt-get runs, git and tmux are `""`.
  - It cannot hang on a failed Provision, since `finishProvision` always sends a state, a Down one included.
  - Correct.
- **`farmRig.awaitProvisioned`** (`internal/gatecli/farmdotnet_integration_linux_test.go:220-239`).
  - `Provisioned` is written only from the farm's ProvisionState (`farmlisten/accept.go:154`, the only writer), and `Down` from that state or from `markDown` (`update.go:59`, a build mismatch, which is also a refusal). A fresh rig's record cannot hold a stale `Provisioned:true`.
  - Down set: it fails naming the cause. Correct.
  - Provisioned set: it returns. Correct.
  - `ReadState` error: `t.Fatal`. Correct.
  - Farm dropped (`len 0`): it keeps polling until the deadline, then fails with the last state. Correct.
  - A listener-side provision failure that never sends a ProvisionState only surfaces at the 3-minute bound, not at once. It is reported clearly, and it is not the refusal the board entry names. Acceptable.
- **`cmd/lymfarm` flag doc**: it matches the behaviour above. Correct.

**Findings**

1. **LOW, design**, `internal/farmserve/provision.go:465-468`. A non-root farm with no package tool reports Ready even when git or tmux fails lym's floor.
   - The branch returns before `toolBelowFloor` (`provision.go:476`), which on the install path refuses with the floor cause and a way forward.
   - `packagesToInstall` puts `git` or `tmux` in `install` for a tool below the floor (`provision.go:96-101`), so those reach this branch. The log line then calls them "packages it lacks", and the run fails later with no cause given.
   - Fix: in the no-tool branch, return `nil, m.toolBelowFloor()` when it is non-empty before reporting ready. Or skip only the named packages and keep the floor refusal.

Tool calls:
- Read `internal/farmserve/provision.go` lines 80-109, for `packagesToInstall`'s git and tmux floor additions, which the manifest's read did not cover.
- grep for `Provisioned` in `internal/farmlisten`, to confirm the field's only writer, which the manifest did not show.

I created no throwaway repositories.
