# Carry a tented sender's mail to an orch of its own hub

While `shuttle.tenting` is on, a hub's orch runs unconfined by design, so it counts as an untented strand.
creel refused all mail from a tented sender to an untented strand,
so a tented run agent could neither post a question to its own hub's orch nor reply to it.

creel now delivers a post, reply or forward from a tented sender to an orch of the same hub.
Everything else stays refused:
mail from a tented sender to any other untented strand of the hub,
and to an untented receiver of another hub or another machine.

## Changes

- `internal/creelengine/tenting.go`: the new `refuseTentedMail` lets mail through to an orch of this hub and otherwise applies the existing tented-receiver check.
  `checkLocalSend`, which posts and replies use, and `Forward` call it.
- `internal/creelengine/tenting_test.go`: new rows in `TestStore_TentedSenderMail` check that a tented strand's post, reply and forward to its hub's untented orch are delivered.
  Another new row checks that an inject into that orch is still refused.
- The package doc, `docs/overview.md`, `PATTERN.md`, `pattern/PATTERN-agent-addressing.md` and `pattern/PATTERN-tent-exits.md` now describe the exception.

## Design decisions

- The exception covers mail only.
  An inject into the orch stays refused, because an inject types text from the sender straight into the unconfined session's turn instead of handing over mail.
- The exception is checked on the sending side only, within the sender's own hub.
  The receive paths for other hubs and other machines still use the existing receiver check unchanged,
  so a tented sender elsewhere still can't reach this hub's untented orch.

## Merge danger

**Door:** two-way
**Blast radius:** creel
