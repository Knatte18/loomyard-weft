# creel: carry a tented sender's mail to its own hub's orch

With `shuttle.tenting` on, a tented run agent could not post a question to its own hub's orch, or reply to it.
creel refused all mail from a tented sender to an untented strand,
and the orch is untented because a tented launch or revival in the prime is refused.

A `post`, `reply` or `forward` from a tented sender to an orch of its own hub, numbered orchs included, now passes.
Mail from a tented sender to any other untented strand of the hub, or to an untented receiver on another hub or machine,
is still refused.

## Design decisions

- The exception is keyed on the receiver's name: an orch name whose shortname is this hub's (`takesTentedMail`).
- `inject` into the orch stays refused, since it types a text or command straight into the unconfined orch's turn.
  A refused text inject names `lym creel post <orch> "<text>"` as the way forward.
  A refused command inject keeps the relaunch wording, since a command has no form as mail.
- `post --interrupt` from a tented sender that is allowed to interrupt now reaches the orch too.
  The standalone interrupt verb has no tenting check, so this adds no ability to stop the orch's turn.

The `PATTERN-agent-addressing` and `PATTERN-tent-exits` rules, `docs/overview.md` and the creel package doc state
the exception.
Both `PATTERN.md` entries are reworded to stay within the rule text cap.

## To check by hand

- `inject` in `internal/creelengine/verbs.go`: the exception leaves out an inject into the own hub's orch,
  although creel counts an inject as mail.
  Check that this narrower exception is the wanted one.
- `pattern/PATTERN-agent-addressing.md`, `## Tented to untented`: check that the Rule line and the in-one-hub bullet
  agree on the exception for `post`, `reply` and `forward`.
- The store tests judge tenting through a fake.
  A `post` and a `reply` from a live tented agent to a running orch are worth one try.

## Merge danger

**Door:** two-way
**Blast radius:** creel
