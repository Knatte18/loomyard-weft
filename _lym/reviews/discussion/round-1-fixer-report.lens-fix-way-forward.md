```yaml
lens: fix-way-forward
outcome: reported
```

Task: check, through the fix-way-forward lens, that every refusal, next step, row and test the fix introduced can be reached and makes progress.

1. **MEDIUM**: two new rows in the D5 acceptance criterion cannot be run on the infrastructure the criterion names.
   - Changed text: "that it takes no session from the peer after a revoke on the sender, and that a session asking for a pty or a forward is denied it."
   - Both rows test sshd itself. The first needs sshd to refuse a key whose `authorized_keys` line was removed, and the second needs `restrict` to deny the pty and the forward.
   - The criterion names "a tier1 farmkit test". `internal/testkit/farmkit/` holds only `farmkit.go` and `probes.go`, and nothing under `internal/testkit/` or in the `internal/gatecli` tests mentions sshd.
   - F12's fix offered the alternative "or state that the citation alone holds it". The fix kept the test rows and named no sshd fixture to build.

2. **MEDIUM**: the own-user start probe's refusal leaves out a likely cause and may name steps the operator cannot take.
   - Changed text: D6, "naming `kernel.unprivileged_userns_clone`, `kernel.apparmor_restrict_unprivileged_userns` and the operator's `/etc/subuid` and `/etc/subgid` entries as what to check".
   - The new design depends on `newuidmap` and `newgidmap`, which are setuid helpers from a package that may not be installed. The refusal never names them, so a start that fails because they are missing points the operator at settings that are fine.
   - Adding a subordinate range or installing the helpers needs root. D5's Rationale says OSL46 "can add no farm user", and D6 promises "no root step runs". On the machine own-user mode exists for, the way forward can therefore need a root step the record rules out, and the record never states that this gap is accepted.

3. **LOW**: D1's new refusal for granting verbs inside a lym strand states no way forward.
   - Changed text: "`approve`, `serve on` and `keep-off` grant, and refuse … in a process whose environment names a lym strand (`LYM_STRAND_NAME`)".
   - The constraint `PATTERN-refusal-way-forward` requires every refusal to name one, for example that the operator runs the verb from a shell outside any agent session. D1 gives none, while D5's new refusals each do.

4. **LOW**: the way forward after a later `serve on --own-user` assumes `approve` can be rerun for a peer the sender already approves.
   - Changed text: D5, "each sender needs a new offer and approve".
   - The record does not say that `lym peer approve &lt;machine&gt; --offer &lt;token&gt;` replaces an existing peer's entry, including its key and mode, rather than refusing it as a duplicate. If approve refuses, this way forward has no exit short of revoke and then approve, which the text does not say.

No throwaway repositories created.

Calls:
- Grepped `internal/testkit/farmkit` for sshd and the repository for a shell-guard table, to see whether the new D5 test rows can run; my context lacked farmkit's contents.
- Grepped `internal/testkit/` and the `internal/gatecli` tests for an sshd fixture, and listed farmkit's files, to confirm no sshd test infrastructure exists; my context lacked that listing.
