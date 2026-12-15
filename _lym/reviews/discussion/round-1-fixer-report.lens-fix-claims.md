```yaml
lens: fix-claims
outcome: reported
```

Fix-claims lens: checking that each bound, behaviour or code fact the fix added or rewrote holds against HEAD.

**[MEDIUM] D5 Bound: "a farm-user login gets back only the port forwarding its transport uses"**
- The claim is false. The farm user's line is `restrict,port-forwarding %s lymfarm`, written by `renderFarmSetupScript` (`internal/gatecli/farmssh.go:298`), and it has no `permitopen` or `permitlisten`.
- Under sshd(8), `port-forwarding` turns all local and remote forwarding back on. It does not limit forwarding to what the transport uses.
- A peer's login can still open forwards to any loopback port on the serving machine, beside its forced command. The fix only claims the narrowing; nothing in the record states the narrowing as a design step.

**[LOW] D7: "within its first-dial or redial grace (`FirstDialGrace` in `internal/farmlisten`)"**
- The identifier covers only half of what the sentence names.
- `FirstDialGrace` is the first-dial window (`internal/farmlisten/state.go:175-180`).
- The redial window is a separate constant, `RedialGrace` (`state.go:166-168`), which `Redialing` checks.

**[LOW] Notes for the plan writer: "rendered on the sender today from the farm-machine record's single key"**
- `machineSetupKeys` authorizes `Key` and also each legacy per-hub key in `Keys` (`internal/gatecli/farmmachine.go:39-41, 91-97`).
- So the setup script carries more than a single key today.

These claims hold:
- `Hello.Releases` exists, and the listener sends no update to a farm that sets it (`internal/farmwire/messages.go:101-102`).
- `lymrelease.Install` takes the machine-wide `lymdirs.ReleaseInstallLockName` file lock (`internal/lymrelease/install.go:53`), and the listener installs through it (`internal/farmlisten/release.go:202`).
- `lym machine release trust` refuses inside a tent (`internal/machinecli/doc.go:84`).
- A strand-name refusal keyed on `LYM_STRAND_NAME` has a precedent (`internal/configcli/doc.go:39`).
- The Windows-drive and interop start probes exist (`internal/farmserve/doc.go:14-17`).
- The calling machine already holds the hub's farm token in its own files (`internal/lymdirs/dirs.go:414-416`), so the `lym peer link` local-caller claim holds.

I created no throwaway repositories.

Tool calls:
- Bash: read the `Hello` fields, the listener doc's grace lines and `RedialGrace`, and grepped lymdirs for pairing paths. My context lacked the wire and listener-state facts behind the D6 and D7 claims.
- Bash: grepped lymdirs for the pairings directory constant. My context lacked where a pairing is stored.
- Bash: grepped lymdirs for the token file and found the writers of `farmwire.Pairing`. My context lacked the sender's token storage behind the D5 local-caller claim.
