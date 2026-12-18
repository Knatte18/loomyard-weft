# Send timed test calls to the farm when one serves the package

The writer's instructions told an agent to pass `--host local` on every timed test call.
So every call whose times a measurement compares ran on the hub machine, whatever the hub's host setting said:
the hub machine took that load on top of its own, and its timings came out noisy under it.

## What changes

- A new shared stencil, `contracts/stencils/loom/loom-fragment-timed-host.md`, states the host rule once.
  Every timed call whose times are compared passes one `--host` value.
  That value is `--host farm` when a farm peer serves the package's language,
  and `--host local` only when no farm serves the package or the record names local times.
  A `--host farm` call whose summary line names `host local` shows that no farm serves the package,
  so the comparison's other calls pass `--host local`.
- Both Step 4 lists of the writer, `darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md`,
  include the fragment in place of their `--host local` line.
- The question answerer's stencil, `autonomy-answerer.md`, includes the fragment too:
  an answer that allows timed calls names the host they pass.
  `AnswererPrompt` in `internal/autonomyengine/answerer.go` now reads its stencil with `stencilstore.ReadForEngine`,
  so the include is written in place before the markers are filled.
- `contracts/orchrole/role-run-calls.md` gives the coordinator role the same rule for its own answers.
  That role text is rendered from embedded bytes with no include support, so it states the rule in its own words.
- The fragment is registered in `contracts/stencils/stencils.go` and its marker test,
  and the shared-line allowance of the two Step 4 lists drops from 36 to 35, the one line the fragment now carries.

## Design decisions

- The rule lives in one fragment rather than in each text, so the Step 4 lists and the answerer cannot drift apart.
- An agent learns whether a farm serves the package from the summary line of its first `--host farm` call,
  which names the host each run took, instead of from a lookup it cannot make from inside a run.
- The way-forward messages that suggest `--host local` when the farm lacks a package stay as they are:
  they are the case the rule already allows, where no farm serves the package.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
