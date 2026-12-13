```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**Finding 1, LOW.** `internal/sandboxhub/sandboxhub.go`, `RunMayWrite`'s new path comparison, as it reaches the refusal in `internal/configcli/hubwide.go`: a refused second clone is given a way forward that changes nothing.

- **Case:** the owner lists `lyt`, the machine record holds `lyt` at path A, and a run of the owner writes hub-wide config in an unrecorded clone at path B that also reads `lyt`.
- **Trace:** `Permits` returns true, `recordedHub("lyt")` returns A, the comparison with B fails, and `RunMayWrite` returns `(false, nil)`.
- **Result:** `hubWriteRefusal` takes its `!permitted` branch and says "or lists this hub in creel.sandbox_hubs of the session's own hub so its runs may write it". The shortname is already listed, so doing that changes nothing, and the message never says this clone is not the recorded one.
- **Scope:** the write is refused, which is correct. Only the message is wrong. The board refusal offers filing a note, so it is unaffected.

The rest of the changed code held up:

- **`RunMayWrite` paths:** a `Permits` error or false, a `Lookup` error, a path match and a mismatch all return correctly. The only writer of the record I traced is `creelcli/hubdirectory.go`'s `Record`, which stores the daemon's own hub path. I did not trace how the daemon derives that path, so I rely on it being symlink-resolved like the `Location.HubPath` the callers pass.
- **Unrecorded listed sandbox:** it now errors where it was permitted before. The cause carries `Lookup`'s own way forward, which is what F5 asked for.
- **`refuseTaskCreation`:** the nil-check, error, permitted and refused branches are correct, and `%w` is kept.
- **`outsideRunStepsWarning`:** the signature is unchanged, and both exact-text tests were updated.
- **New tests:** `SecondCloneOfAListedSandbox` and `ListedSandboxTheRecordLacks` both fail against the code before the fix, which returned true with no error for each.

Tool calls (1):
- I read `internal/machinecli/start.go` around line 185 to check whether it writes hub paths into the record in another form. It does not write the record. My context had only the one grep line.
