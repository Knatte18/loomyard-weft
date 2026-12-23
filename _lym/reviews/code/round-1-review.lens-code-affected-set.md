```yaml
lens: code-affected-set
outcome: reported
```

I checked what the diff's changes force outside the lines it touches, and whether the diff covers each. There are 3 findings below the list.

**Affected set per change**

| Change | Members found | Covered? |
|---|---|---|
| `offer`, `approve`, `revoke`, `serve` verbs and pairing removed | `removedVerbs` table; guard row, its doc and `Forms`; settings golden; creel way-forwards (`slackbridge.go`, `creelengine`); `stopclass` row and overview table; glossary files; board user-type text and spec; autonomy stencil; relay tests; `gate-farm.md`, `overview.md`, `languages.md`, `rust-hub.md`; pattern files | Covered except F1 and F3. `docs/research` hits are historical. |
| `join` gets a role and flags (`--farm-for`, `--send`, ...) | refusals and way-forwards in `gatecli`, `peercli`, `farmserve`, creel | **Not covered: F1** |
| `start` refuses before a join | every message naming `lym peer start` | Covered. The farm-side ones are reached for linked, so joined, machines, and the refusal itself names `join`. |
| One slot pool replaces per-peer caps | `gateslot` warning, doc and comments; farm panel, template and doc; `viewcli`; `hub-view.md`; `gate-farm.md` | Covered |
| `MachineMail.TrustOrch` and the trust stamp | both carriers, stand-in, `cmd/lym` test, `StampMachineTrusted` comment, `PATTERN.md`, agent-addressing background, `overview.md` | Covered |
| Declared PATTERN changes (peer-join, agent-addressing) | `PATTERN.md` entries and both backgrounds | Both landed |
| Gate-farm background wording | `PATTERN.md` entry | **Not covered: F2** |
| Record, policy and file shapes (marked keys, link socket, host keys, status feed) | `PATTERN-lym-files`, `netdirs`, `viewcli` reader | Covered |
| New `peercli` imports | `PATTERN-cli-cobra` | Covered for the new packages I compared |

**Findings**

- **F1. MEDIUM, design.** `internal/gatecli/farmssh.go:377`: the way-forward tells the operator to run `lym peer join --farm` on the farm machine, but no `--farm` flag exists. The verb's flags are `--send`, `--farm-for`, `--slots`, `--trust-orch`, `--own-user` and `--ssh` (`internal/peercli/cli.go:366-371`), so following the message fails. Evidence: the grep hit at `farmssh.go:377`. I did not check whether this diff introduced the line, though card 7 lists `gatecli#sshRefusal` as edited.
- **F2. LOW, consistency.** `PATTERN.md:54`: the `PATTERN-gate-farm` entry still says "both machines approving the hub", while the diff changed the same Rule line in `pattern/PATTERN-gate-farm.md:8` to "both machines admitting the hub". The entry and its background now state the rule in different words, and the decision record says the entry keeps its text in this part.
- **F3. LOW, consistency.** `docs/gate-farm.md:60`: "sets the SSH port the machine's offers name" still uses the removed offer concept. The plan overview's "Names" decision says no doc calls what a machine says of itself an offer. The line is outside the diff's hunks.

**Seen outside my lens**
- `cmd/lym/sandbox_coverage_test.go`, in the `peer` exclusion reason: typo "rewritethe" (NIT).
- `cmd/lym/clitree_test.go:321`: the `//lym:only` annotation changed `webster webster-fix` to `weave` in commit `e53681712`, which looks unrelated to this task. It is for the scope lens.

I used all 6 tool calls and created no throwaway repository.
1. Grep for removed verbs and pairing or slot-cap wording across the repo: my context held only hunks, not repo-wide hits.
2. Diff of the pattern files and consumers (creel, shellguard, gateslot, viewcli, hubview, stopclass): these hunks were not in my context.
3. Read of call 1's saved output: it was too large to show inline.
4. Read of call 2's saved output: same reason.
5. Grep for `approv` and `revok` in live code and docs, and `git log -S` on the annotation: neither was in my context.
6. Grep for messages naming `lym peer start`: needed for the callers of the new refusal before a join.
