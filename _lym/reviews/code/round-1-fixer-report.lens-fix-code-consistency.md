```yaml
lens: fix-code-consistency
outcome: reported
```

fix-code-consistency check of the change set.

Sets left unchecked: none. I reran the searches for F5 (Go-composed `--host local` messages), F1 (shipped texts that rule on the `--host` value of timed calls) and the read-only verb and gate-verb descriptions. F2, F3 and F4 are not set findings.

- F5: the four messages the finding names are the only Go-composed ones that tell an agent to use `--host local`, and all four carry the caveat.
- F1: no shipped contract or plugin text still restates the host rule. The darn lists, the answerer and the orch role name the verb.

Findings:

- **LOW**, `docs/overview.md:338`: the `internal/gatecli/` tree entry lists the gate module's verbs and omits `timed-host-rule`. The fix added the verb to the prose section of the same file and to `internal/gatecli/doc.go`, but not to this list: "`lym gate status`…; `lym gate farm`…; `lym gate report`…; `lym gate red-first`…; `lym gate baseline raise`…".

Tool calls:
1. grep for Go `--host local` and `GateHostLocal` uses: my context held only the four named sites and one test search.
2. grep of contracts, plugins, board policy and patterns for host and timed-call wording: the earlier search predates the fix and did not cover timed-call wording.
3. grep for read-only and verb-set descriptions: my context did not show `shellguard/doc.go` or the `gatecli` tree line in `docs/overview.md`.

I created no throwaway repositories.
