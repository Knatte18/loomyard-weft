# A landing runs tier0 whole when its change touches more than Go code

`main-whole-tier0-run` · Task · enhancement, gate, landing · running · Code-Burler-Review

## Seen

`4dc99a25d` (`finalize-tier0-merged-scope`) narrows `Finalize`'s tier0 to the packages the merged change reaches when the parent moved, and `d193c1ae0` narrows its gate on an unmoved parent.
The import graph is exact for Go code, but a narrowed landing misses a test that a change reaches outside imports,
such as one that reads testdata, templates, skills or config templates, or another package's files by path.
Such a miss lands faulty code on the parent.
The coverage maps (`077e1f48a`, `docs/research/testmap-worth-evaluation.md`) were removed for their upkeep cost, so the fix keeps no map.

## Operator decision (2026-12-02)

A landing runs tier0 whole, before it merges, when the narrowing cannot be trusted:

- A task landing whose change touches only `.go` files keeps the narrowed tier0.
- A task landing whose change touches any other file, outside `docs/`, runs tier0 whole (about 100 s).
- A beam landing on its parent always runs tier0 whole.

This hub lands most tasks on `main` with no beam between, so the first two rules carry the safety here.
A run after the merge, on a schedule, is rejected: it finds faulty code only once it has landed.

## Open for Discussion

- Whether the narrowed scope already takes in tests that build and run the `lym` binary, which depend on the whole module;
  if not, the narrowed scope adds them, or a change that reaches the binary runs tier0 whole.
- Whether the rules belong in `Finalize`'s scope choice alone or also in the landing queue's batch gate.
