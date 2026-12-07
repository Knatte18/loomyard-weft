```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**List (per change: the affected set found, covered or not)**

1. `Store.InjectCommand` widened: a program may now send the remote-control command to any strand, and a strand to itself.
   - `internal/creelengine/doc.go:236-242`: updated. Covered.
   - `verbs_test.go` refusal table and the new queue case: covered.
   - Server handler `server.go:469` (no wait or interrupt with a command): unchanged and still true. Covered.
   - Delivery `creelcli/delivery.go:193-221` already handles remote-control for any guid. Covered.
   - Go client doc `GoClient.InjectCommand` at `internal/creelcli/goclient.go:194` still reads "queues command to be run in the orch strand receiver". **Not covered**: finding 1.
   - `orchcli/creelseam.go:75` (the watcher's command inject to the orch) is unaffected. Covered.
2. `GoClient.WaitInject` added: listed in `internal/creelcli/doc.go:75`. Its server path `VerbWaitInject` → `Store.WaitInject` already exists. Covered.
3. `creelcli.HubPathOf` added: listed in `creelcli/doc.go:76`. It wraps `hubregistry.Records.Lookup`, whose refusals name a way forward. Covered.
4. `reedengine.Engine.StrandRemoteControl` added: the file header (`reedengine/remotecontrol.go:4`) is updated and `TestStrandRemoteControlVia` pins it. The package doc lists no RC ops to keep current. Covered.
5. The `rc-on` verb is now operator-audience and no longer hidden; the click flags are hidden and now required together; `--strand` and `--timeout` are new.
   - Click line `reedengine/panebin.go:288-307` and `panebin_test.go` pass all three click flags. They satisfy required-together, one-required and mutually-exclusive. Covered.
   - `RemoteControlOnVerb` doc (`bar.go:57`) and `orchcli/remotecontrol.go` header and constants: "hidden" is dropped. Covered.
   - `orchcli/doc.go` "# Remote control" section: added. Covered.
   - PATTERN-cli-cobra: the audience annotation is present, `Short` is lower-case with no period, `Long` uses `orchKeyName` for config keys (PATTERN-config-key-names), and `RunE` checks `ShouldAbort` first. `Use` carries `--strand <name>`, which cobra does not mark required, only one-required. The clitree walk is a mechanical gate that ran green, so I raise nothing. Covered.
   - No shell guard or agent settings deny `lym orch rc-on` (searched `internal/shellguard`, `contracts`, `internal/shuttleengine`). So the orch-role naming the verb breaks no "no stencil names a denied step" rule. Covered.
   - No golden, fixture or doc elsewhere names `rc-on` (a whole-tree search found only the files above). Covered.
6. `orchCLI.injectRemoteControl` signature changed to `(signer, receiver, name) (int64, error)`.
   - Callers: `turnOnRemoteControl` (click path, signs as the program) and `queueRemoteControl`.
   - Test fakes in `remotecontrol_test.go:437-443` and `:450-456` are updated. Covered.
7. Orch role (`contracts/orchrole/orch-role.md:378-380`): it adds the rc-on instruction and a never-inject rule. No existing rule of the role is dropped or contradicted: the adjacent "Never type into a pane" rule stays. It names no config key and no tooling-forbidden term; lym is this repository's subject. Covered.
8. Commit messages: there are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. No existing test assertion is loosened, since the refusal table only gains rows and the queued check widens to two receivers. No PATTERN changes are declared. Covered.

**Findings**

1. LOW, consistency, `internal/creelcli/goclient.go:194`: the `GoClient.InjectCommand` doc still says the command is run "in the orch strand receiver". The diff now uses it, through `injectRemoteControlCommand` (`internal/orchcli/remotecontrol.go:270`), to queue the remote-control command into any strand, and `Store.InjectCommand` (`internal/creelengine/verbs.go:1127-1132`) accepts that. Evidence: `goclient.go:194-195`, `verbs.go:1130-1131`. Fix: reword the doc to "queues command to be run in the strand receiver", as the store's doc now reads.

**Tool calls**

- Grepped the repo for `rc-on`, `RemoteControlOnVerb`, "remote-control command" and "command inject" in .md/.go/.yaml, to find docs and callers of the changed verb and command inject that the context lacked.
- Grepped .md files for RC/Remote Control mentions, and `internal/shellguard` and `contracts` for `lym orch` guards or denies, to check docs and denied steps.
- Grepped deny/allow settings and the reed docs and `docs/` for `rc-on`, to confirm no settings deny or stale doc.
- Read package-doc lines mentioning hidden/rc-on/remote in orchcli, reedengine and creelcli, plus `goclient.go:190-200`, to check the package docs and the `InjectCommand` doc text.
- Searched the whole tree for `rc-on` in any file type, and `clitree_test.go` for operator handling, to find goldens or fixtures that assert the verb.

No throwaway repositories created.
