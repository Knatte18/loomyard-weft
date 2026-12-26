# Let a run session run one named tier3 test where tier3 is not billed

A hub can now set `gate.tiers.tier3.billed: false` to say that its `tier3` drives no billed LLM session.
On such a hub a run's agent runs one `tier3` test by itself, named in full, without asking its parent:

```
lym gate test --tier 3 -- --filter FullyQualifiedName=<Namespace.Class.Method>
```

A run agent's `--tier` or `--upto` call of that `tier3` that names no test, or several, is refused,
and the refusal gives the one-test form for the tier's test runner.
A hub that leaves the key out has a billed `tier3`, and its rules stay as they were.

The refusal in the issue came from the darn writer's prompt, not from the gate or the shell guard.
`darn-fragment-make-change-gated.md` told the writer to ask for the operator's leave before any `tier3` test,
whatever the hub's `tier3` held.
On a hub with the key set to false the prompt now names the one-test call instead.

Closes #561

## Design decisions

- **Per test runner.**
  Each counter kind says how a call names one test:
  an equality on `FullyQualifiedName` for `vstest`, one package and an anchored `-run` for `go-json`, a node id for `pytest`,
  a file and an anchored `-t` for `vitest`, and an exact crate and test for `nextest`.
  The check reads the words of the call and never looks the test up,
  so a parametrized test named without its parameters counts as one.
- **An ordinary tier otherwise.**
  A `tier3` that is not billed also carries a green run, may keep a test cache, may run under `--copies`,
  and may be the tier of the `harden-live` key.
- **Who is refused.**
  The operator and an orch may still run more of the tier, and a `--gate` key that lists it is not refused.
  An agent that reruns a failed `tier3` test through `--tier 3` must name it in full too: `FullyQualifiedName~<name>` is refused.
- **Refused before the call is detached.**
  The runner of a capped call does not know which agent called, so the calling process checks the call first.
- **Config checks.**
  The key is refused on any other tier, and `false` is refused on a command without `{args}`, which could select no test.

## To do by hand

The .NET hub of the issue gets the new behaviour only once its operator sets the key from the prime worktree:
`lym config gate --set tiers.tier3.billed=false`.

The tests of this change were compiled and vetted, but not run, when this was written.

## Merge danger

**Door:** two-way
**Blast radius:** gate
