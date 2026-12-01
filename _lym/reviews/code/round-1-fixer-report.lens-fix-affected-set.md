```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for the set-premise findings (F1, F2, F4, F6, F7) cover every member.

**Findings**

- LOW — `docs/research/orch-unattended-rules.md:38-39`. The doc still says the dobby chases "a `settle: orch` halt, a driver dead past its respawn cap and an agent's open question in creel after `beam.halt_chase_min`". It is the same three-stall list that F4 widened in `contracts/orchrole/role-autonomy.md`. It omits the arbiter stall, the unsettled-halt stall and the batten-row halts. I did not read the file's status or how it relates to the contract (a research doc may be a snapshot), so this finding rests on the grep match alone.

**Covered, no finding**

- **F1:** the only production caller of `LiveStrandsOf` is `ArbiterStrandLive` at `internal/battencli/dobbynotice.go:210`, and it now passes the empty slug for batten runs.
- **F7:** the key format `unsettled-<row>-<history length>-<repeats>` is built only at `stopstall.go:116`. The doc comment in `severe.go:145` agrees, and no other non-test site pins the old two-part key.
- **F2:** `readStopStall` has one caller, `severe.go:359`. Its `ok` doc comment was updated at `stopstall.go:85`.
- **F6:** `internal/dobbyengine/doc.go:240-253` already describes the arbiter and unsettled-halt waits, and `config.go`'s `HaltChaseMin` comment lists no stalls.
- **F4:** `contracts/orchrole/orch-role.md:103-104` only points to `role-autonomy.md`'s Chases section, so it needs no change.

**Left unchecked:** F3 and F8. Their sets are test rows, and I have no search for them beyond what the fixer's own gate run covers. I did not check F5, which is a decision-class finding.

**Throwaway repositories created:** none.

**Tool calls**
1. `Bash` grep for `LiveStrandsOf` callers, `unsettled-` keys and docs naming `halt_chase_min` or `dobby chase`. My context held only the files I had read, not the repository-wide hits.
2. `Bash` grep in the docs and `doc.go` for the `halt_chase_min` or `dobby chase` text, plus `readStopStall` callers. I needed the exact lines and the caller set.
3. `Read` of `contracts/orchrole/orch-role.md` lines 100-111. I needed to see whether the chase paragraph there lists the stalls.
