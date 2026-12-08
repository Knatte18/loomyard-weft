```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on one concrete case.

**Case list**

- `areaengine.Ruleset`, with the TestArea geometry, including `HubCreelDir`. **Not correct.** Tenter maps `write` to every handled right except connect and execute (`grants.go:22`), so the creel directory now takes regular files, directories and symlinks. The restored TestArea still expects EACCES for a regular file there (`area_test.go:868-871`). That subtest will fail on the only kernels where TestArea runs (finding 1).
- `Ruleset` with `SSHAgentSocket` empty: no rule is added. Correct.
- `Ruleset`, exec rows: `exec` maps to `AccessReadExec`, the same as the old ruleset. Correct.
- `Ruleset`, `/dev/pts`: the rule gains make and remove rights, but devpts refuses them anyway. Correct in effect.
- `AttachRuleset` with nil `hubRules`: it clones and appends, and leaves the input unchanged. Correct.
- `ServeLauncher` when the supervisor sends `null` rules: `Restrict(nil)` applies a ruleset that grants nothing, so it fails closed. Correct.
- `ServeLauncher` with a malformed rules message: decode error, return. Correct.
- `ServeLauncher` when `Restrict` fails: it returns the error with the way forward. Correct.
- `startLauncher` when the first `Encode` fails: `errors.Join` still runs the second `Encode` on the broken connection, then kills the launcher. Harmless. Correct.
- `logRules` with `abi_err` nil: logs fine. Correct.
- `enterAttachScope`, then `becomeAttachClient` with an Answer from an older supervisor that carries no rules: `Restrict(nil)` denies everything, and tmux then fails. Fails closed. Correct.
- `ConfigAreaFromHost` with `--set grants.x.kind=path --set enabled=true`: `namesGrants` is true and `grantPairs` refuses. Correct.
- `ConfigAreaFromHost` with `--unset enabled` over an area hub: `switchValue` gets `otherFlags` true and refuses. Correct.
- `ConfigAreaFromHost` with `--unset enabled` over no area hub: `ran` is false and the layered config handles it. Correct.
- `ConfigAreaFromHost` with `--set grants` and no `=`: `namesGrants` is true, `grantPairs` gets `found` false and refuses. Correct.
- `configGrants` when `selfArea` errors: returns 1 with the error. Inside an area it refuses. Correct.
- `hubOfWorkingDir` from a subdirectory of a non-area hub's worktree: `lymcwd.Resolve` applies the anchor gate and refuses. The way forward says "run it from a worktree of the hub", which is approximately right. Over an area hub, `FindAreaHub` works from any depth. Correct, with a minor wording gap.
- `writeGrants` with only `--unset grants.a` on an absent file: `RemoveKeys(nil, …)` errors "no key grants.a in the file" and nothing is written. Correct.
- `writeGrants` with `--set grants.dev-tty.access=[read]`: the sparse write holds no kind, the file's grant replaces the default whole, and `ParseGrants` refuses with an unknown-kind error, so nothing is written. It is consistent with the documented replace-whole rule, but the operator must restate every field.
- `writeGrants` when `ParseGrants` fails: it returns before `MkdirAll` and before the write. The file is left as it was. Correct.
- `writeAtomically` when the rename fails: the temp file is removed. Correct.
- `ParseGrants`/`decodeGrantList` with nil data: the decoder returns EOF, giving an empty map and the defaults. Correct.
- `decodeGrantList` with `grants:` holding null: nil becomes an empty map. Correct.
- `decodeGrantList` with two documents: refused. Correct.
- `LoadGrants` on an unreadable file: error with the way forward. Correct.
- `writeSwitch` with `perNameMaps` nil over a hub `area.yaml` that still holds `grants:`: TestAreaCLI exercises this at `cli_test.go:256-257` and the gate passed. Correct.
- `LoadConfig` with the retired `grants` in the base file: the unmarshal ignores it. Correct.
- `start` on a kernel without ABI 9: `CheckKernel` refuses after `checkStartInputs` and writes nothing. Correct.
- `describeArea` on a kernel that refuses: `kernel_refusal` is set and the contract is still printed. Correct.
- `hubgeom.RefuseSpawnOutsideArea` when the read in `outsideAreaCause` fails: the error is wrapped with `%w`. Correct.
- `refuseBootWithoutAreaFile`: names `lym area init`. Correct.

**Findings**

1. **BLOCKING, design.** Location: `internal/areaengine/ruleset.go:70`. The derived rule on `HubCreelDir` grants tenter's `write`, which is every right except connect and execute: write and create regular files, make directories, make symlinks. The removed ruleset granted only make-socket and remove-file, and the restored TestArea subtest `APaneWritesOnlyTheGrantedDirectories` still asserts EACCES for a regular file there. On every kernel where TestArea runs, that assertion fails. The area can also plant symlinks or files in its creel directory, which sits in the host's lym temp root. Evidence: `internal/areaengine/ruleset.go:70` (`builder.add(geom.HubCreelDir, []string{grantWrite}, …)`); tenter `internal/grants/grants.go:22` (`"write": HandledAccess &^ AccessResolveUnix &^ AccessExecute`); `internal/areacli/area_test.go:868-871`; `internal/areaengine/ruleset_test.go:67` pins `writeDir`.

2. **LOW, design.** Location: `internal/areacli/configarea.go:180-183`. Over a non-area hub, `hubOfWorkingDir` goes through `lymcwd.Resolve`, whose anchor gate refuses any directory except the anchored one. The way forward "run it from a worktree of the hub" does not name that directory, so a caller in a subdirectory gets a refusal whose stated fix they have already done. Evidence: `internal/lymcwd/lymcwd.go:80-86` (the `Resolve` gate doc); `configarea.go:180-183`.

Tool calls:
1. `lymcwd.Resolve` and `yamlengine.RemoveKeys` (grep and sed): checked hub path canonicalisation and how a removal on an absent file behaves; neither was in context.
2. `internal/lymcwd/lymcwd.go:80-120`: read the anchor gate of `Resolve`, which `hubOfWorkingDir` calls; it was not in context.

I created no throwaway repositories.
