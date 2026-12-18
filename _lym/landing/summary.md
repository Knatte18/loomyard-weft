# Send timed gate calls to the farm when one serves the package

The darn Step 4 stencils let an agent pass `--host local` on every timed gate call,
so measurement calls landed on the hub machine whatever `beam.gate_host` said.
That loads the hub, and a loaded hub gives noisy times.

Timed calls whose times are compared now share one `--host` value:
`--host farm` when the hub has a farm peer whose scoper serves the package's language.
They pass `--host local` when no farm serves it, when local times are explicitly called for,
or when the farm cannot run one side of the comparison.

- The rule is a new deployed spec, `contracts/specs/gate-timed-host-spec.md`, printed by the new verb
  `lym gate timed-host-rule`.
- Both darn Step 4 stencils, the autonomy answerer stencil and the orch role text name the verb and restate none of the rule.
- The gate's messages that advise `--host local` after a farm problem, such as a missing package or a skipped test,
  now add that a call compared with farm runs is not repeated that way alone.

## Design decisions

- A deployed spec rather than a stencil fragment, because the orch role text takes no includes and needs the same rule.
  A job-phrase row in `contracts/stencils/jobtexts_test.go` fails a shipped text that copies either of two phrases
  from the rule; a reworded restatement passes it.
- The read-only shell guard now allows `lym gate timed-host-rule`, so a read-only session can read the rule.
  Its refusal text names `lym gate test` as refused, no longer every `lym gate` verb.
- Times compare only between tier runs whose summary lines name the same host and the same `farm-throttled` mark.
  A differing run is repeated once, and reported if it still differs.
  A repeat counts among the calls the run is allowed; one that would pass that limit is reported instead of made.
- When the farm cannot run one side of a comparison, the whole comparison moves to `--host local`.

## To check by hand

- `contracts/specs/gate-timed-host-spec.md`: one `--host farm` value can span several machines and throttle states.
  Check that the same-host and same-`farm-throttled` requirement covers this.
- `contracts/specs/gate-timed-host-spec.md`: a `host local` summary line under `--host farm` can be misread
  as proof that no farm serves the package.
  Check that the text on repeating a fallen-back run, and on when the whole comparison moves to `--host local`,
  rules that reading out.

## Merge danger

**Door:** two-way
**Blast radius:** gate
