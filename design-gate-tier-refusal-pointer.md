# gate test: --tier refusal for tier3 and for a package target gives no pointer

`gate-tier-refusal-pointer` · Task · enhancement, gate · starting · Worktree-Create

Imported from [issue #443](https://github.com/Knatte18/loomyard/issues/443).

An agent running the gate's tier 3 passed `--tier tier3` and a package target, and met two refusals.
`--tier` takes a number (`3`), not `tier3`, and a tier whose command takes no targets refuses a package target.
The agent had to find out by trial that the test filter goes after `--` and replaces the tier's own.

Why abnormal: each refusal should name the accepted form (a tier number; the filter after `--`) so one retry succeeds.
What to do: make the `lym gate test` refusals for a non-numeric `--tier` and for a target on a no-target tier name the accepted form.

Provenance: task evaluation-frosk-parity-wave-1, note Darn-Write.md.