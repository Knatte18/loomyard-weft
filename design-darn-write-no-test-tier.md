# Writer prompt allows one gate test run, but a hub with no declared test tier runs nothing and the prompt gives no fallback

`darn-write-no-test-tier` · Task · bug, gate, stencil · running · Code-Burler-Review

Imported from [issue #411](https://github.com/Knatte18/loomyard/issues/411).

The darn-write agent's prompt permits one test run to learn how an external tool behaves, through `lym gate test --gate darn-write`.
On a hub that declares no test tier, that call ran nothing and only reported that it ran no tier.
The writer then shipped fixture-test expectations (spans and kinds for a new tree-sitter grammar) that were never run, derived only from reading the grammar's `grammar.json`, `node-types.json` and test corpus.

This is abnormal: the prompt promises a sanctioned test run, and on a tier-less hub the promise cannot be kept.
The instructions say nothing about what the writer does then, so it has no sanctioned way to run even one test.

What to do: either have the writer prompt omit or reword the one-run allowance when the hub declares no test tier, or tell the writer what to do in that case (for example, name a fallback tier or state that the run is unavailable).
Optionally, have `lym gate test --gate darn-write` refuse with a message naming the missing tier declaration instead of reporting a successful empty run.

Provenance: task slug `ts-extract`; note file Darn-Write.md.