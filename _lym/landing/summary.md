# Remove the tent around LLM sessions and retire shuttle.tenting

Loomyard drops all tenting, and a new tenter is designed in a separate repository that knows nothing of Loomyard.
This change removes the tent around LLM sessions and builds nothing in its place.
No session lym starts, resumes or revives runs inside tenter.
Sessions start and log in as they did with `shuttle.tenting` `false`.

## What goes

- The wrap around each session, the account and login placeholders of a tented session,
  and the tent's use in the beam wiring.
- `shuttle.tenting`, now a retired key: a config that still sets it, to any value, loads.
- The tenting switch on reed's status bar and in the hub view.
- The restart of running sessions when the switch changes.
- The prime dobby's login renewal, tenter policy watch and tenter budget alerts.
  It still tells the orch of an account whose login runs out soon.
- The shipped agent policy, the language table's `tent` group,
  and the parts of `internal/tenting` this leaves unused.
- The tests, docs, `pattern/` entries, contracts and stencil passages that describe these.

The removed code stays readable at the tag `before-tenting-removal`.

## What stays

- `lym tenter`, and the refusals and routes a process inside a tent gets.
- A stored launch line that an older build wrapped in `lym tenter run` is revived without the wrap.
  `shuttleengine.Revival` unwraps it before the line is filtered.
- lym still reads the transcripts in an older build's tented config directories, and writes nothing there.

One limit applies to older state.
A tented Claude strand of an older build, revived from its stored pane line, keeps the old `claude-tent` config directory.
The provider refuses the stand-in login there, as it did with `shuttle.tenting` `false`.
Start such a strand anew; no repair is built.

## Decisions to know

- creel judges every receiving strand as untented.
  Of the strands, a tented sender's mail now reaches only an orch of its own hub;
  mail to a hub's program still passes, and so does a strand's remote-control command into its own session.
  Any other inject from a tented sender into a strand is refused.
  A sender is judged tented when its network namespace differs from the daemon's or cannot be read,
  or when which pane it runs in cannot be told.
  A launch record no longer counts.

## To check by hand

- The limit above, where a tented Claude strand of an older build is revived:
  confirm that accepting it without a repair is right.
- The test of the unwrap-then-filter order in `internal/shuttleengine/revival.go`:
  confirm that the wrapped-line row of `revival_test.go` would fail if the filter ran first.

## Merge danger

**Door:** one-way
**Blast radius:** shuttle

A config reconcile drops the retired `shuttle.tenting` key from a hub's config,
so a revert does not bring back a value of `true`.
