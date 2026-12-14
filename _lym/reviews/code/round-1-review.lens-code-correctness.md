```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

- **`tenting.KernelEnforces` and `kernelEnforces`** (`sync.OnceValue`): a kernel with ABI 8 makes `CheckKernel` return an error, so it reports false. Off Linux, `LandlockABI` returns `ErrUnsupported`, so it reports false. It asks once per process. This matches tenter's own landlock layer, which `internal/approval/report.go:106` computes with the same `CheckKernel(LandlockABI())`. Correct.
- **`tenterSeams.state`**: kernel false with the switch on gives n/a; kernel true with the switch off gives off; kernel true with the switch on gives on. A nil kernel field falls back to `tenting.KernelEnforces`. Correct.
- **`Config.TentingState`**: it uses a zero `tenterSeams`, so it asks the real kernel. Correct.
- **`CodeRunConfinement` and `codeRunConfinement`**:
  - In n/a the outer function skips `lymtemp.Dir` and the inner one returns a zero `Confinement`, so no check start runs.
  - In state on both ask the kernel, both through `KernelEnforces` in production, so they agree.
  - Correct.
- **`reviveRecordingTented`**: n/a with the switch on gives `on` false, so `sessionOwner` stays `worktreeRoot` and the link check is skipped. Correct.
- **`reviveLine`**: n/a returns `revivalUntented` before `look()` runs, so `required` cannot fire there. Correct.
- **`createGoCachesAhead`**: with the `tentingNow` read failing, it falls back to `cfg.Tenting`, then gates on the state. Correct.
- **`launchWithTenter`**:
  - n/a returns the launch unchanged with no warning, and `RequireTenter` is never reached.
  - A failed read falls back to the loaded value. Correct.
- **`tentingTenter` and `TentingChanged`**:
  - In n/a, a record that says tented gives `want` false, so the session is restarted untented. That is the right direction.
  - A failed read returns the error. Correct.
- **`checkStart`, with the landlock leniency removed**:
  - `writable` now shares its array with `report.Writable`. `gitWritable` is built from `slices.Clone` and nothing mutates `writable` afterwards (`tenter.go:211-217`).
  - A prime with a successful check is refused; a prime with a failed check is refused with the prime's way forward. Correct.
- **`hubLogins`, `hubTenterPolicy`, `hubTenterBudget` and `ensureCreelWhileTenting`**: in n/a each returns nil or "", nil. An unreadable config still returns `TentingUnreadable`. Correct.
- **`operatorLaunchInTenter`**: in n/a it returns the launch with no stderr output; a config that fails to load is still refused. Correct.
- **`hubTenting.HubTenting`**: in n/a it reports false, nil. An unreadable config still errors, and the daemon then counts strands as tented. Correct.
- **Strand broker `facts()` and `requireTenting`**: in n/a `Tenting` is false, so start and relaunch are refused with `RuleTenting`. The broker's git verb is not gated on tenting, but no untented session has the git shim. Correct.
- **`viewcli.readHeader` and the header template**:
  - In n/a, `Tenting` is false and `TentingNotApplicable` is true. The template renders `tenting n/a` with no form, because the `{{-` trims leave "tenting n/a".
  - In on or off it renders the form as before. Correct.
- **`machinesetup.kernelItems`**:
  - ABI 8 makes both items n/a and skips the TIOCSTI read.
  - ABI 9 with TIOCSTI set to 1 makes TIOCSTI refused, as before.
  - A `LandlockABI` error other than `EOPNOTSUPP` also reads n/a, which matches `KernelEnforces`.
- **`Result.Complete`**: n/a items count as complete. `needsInstall` and the install recheck never act on n/a. Correct.
- **`barStatePushes`**:
  - With `pushed` nil, all three global options are set, joined by `;`.
  - With only Tenting changed, `@lym_tenting_state` alone is set.
  - With nothing changed, there is no global push. Correct.
- **`PushBarState` held state**: Tenting is carried over and set like Sync and Farm. Correct.
- **`composeBarState` and `sameBarState`**: the only `barSources` construction outside production is in `barpush_test.go:83`, which sets `tenting`, so there is no nil function call. Correct.
- **`tentingStateLine`**: if the Bolt or prime does not resolve, or the config fails to load, it returns "" and logs at Debug, and the bar draws nothing. In n/a it returns the `tenting-n/a` word. Correct.
- **`tentingFormat` and `tentingButtonCondition`**:
  - The on and off words draw the buttons; the n/a word draws plain text with no range; an empty state draws nothing.
  - The click matches only `tenting-on` and `tenting-off`, and no other branch's pattern overlaps them. Correct.
- **`composeTentingClickCommand`**: it mirrors the farm line. An executable that does not resolve returns false, so no click line is pinned. Correct apart from F1.
- **`setTentingFromClick`**:
  - An unknown word is an error.
  - A failed `Getwd` returns hubPath "", so no refresh is requested.
  - A directory outside any worktree is an error.
  - A prime that does not resolve returns its bare error (wording is outside this lens).
  - n/a returns an error and writes nothing.
  - Clicking the value already set returns "already", with no write.
  - A different value calls `SetTenting`, which writes and then returns "now".
  - Correct, except the n/a branch is logged as a failure (F2).
- **`tentingSetCmd` `RunE`**: the refresh is requested once a hub resolves; an error replaces the message, the outcome is shown, and it returns nil. Correct.
- **`hubgeom.SetTenting`**: `lymBinary` failing returns that error. A failing child returns an error carrying the child's first output line and the way forward. On success it waits for the child, logs, and returns nil. Correct.

**Findings**

- **F1 — LOW, design**, `internal/reedengine/bar.go:274` (`tentingFormat`).
  - The tenting switch is drawn in every session because it is server-global, and nothing ties it to the session carrying `@lym_button_dir`.
  - The click line runs `cd #{@lym_button_dir}` (`internal/reedengine/panebin.go`, `composeTentingClickCommand`), and the POSIX `ChangeDirToWord` is `"cd " + word` (`internal/shell/posix.go:113-114`). With the option empty this becomes `cd`, which goes to `$HOME` and succeeds.
  - The verb then fails with "… is no lym worktree", so in such a session a click gives an error instead of writing the switch.
  - The RC button avoids this with `remoteControlShownCondition`, which includes `buttonDirOption` (`bar.go:289`).
  - Caveat: I did not establish whether any reed session lacks `@lym_button_dir`; `buttonrow.go:197` sets it per session. The farm field already uses the same pattern.
- **F2 — NIT, design**, `internal/shuttlecli/tentingset.go:102-103` together with the `RunE` `logger.Warn`.
  - A click in state n/a is the documented no-op, yet it comes back as an error and is logged at Warn as "a click on the tenting switch failed".
  - That misreports a designed outcome as a failure. It is reachable only from a stale bar, because the n/a word has no click range.

No throwaway repositories were created.

Tool calls:
1. Read the rest of `checkStart` (`tenter.go` 196-240), `buttonDirOption`'s setters and `ChangeDirToWord`, to check slice aliasing and the click's `cd` with an empty option; my context had only the hunks.
2. Searched every `barSources{` construction and `composeBarState` caller, to rule out a nil `tenting` source.
