## Goal

```markdown
## What was seen (2026-12-07)

The survey `docs/research/area-outside-needs-survey.md` walked a hub's life inside its closed area and lists every denial and outside need.
Among them: a pane's bash reads the host `~/.bashrc` and is denied; `/dev/tty` is denied, so a passphrase prompt fails;
on a machine with no machine id, lym inside cannot create `~/.config/lym/machine.lock`, so no run starts;
Claude Code cannot create its state under `~/.local/state/claude`; ssh cannot read its config.

## Operator decision (2026-12-07)

What lym under Landlock may reach outside its area is a configured list, never a list in code.
lym ships a default list for every hub, and each hub can extend it with grants of its own.
For example, every orch may send creel mail to every approved hub.

The defaults the design round agreed on, each an entry of the shipped list rather than code:

1. The area's shell starts with an rc file the area owns: a prompt that says the shell is inside,
   `HISTFILE` under the hub's area directory, and `PATH`. It never reads the host's dot files.
2. Read, write and ioctl on `/dev/tty`, so a passphrase prompt works.
3. `lym area start` writes the machine id on the host before the area starts; lym inside only reads it.
4. An area session gets a Claude Code state home under the hub's area directory; the operator updates Claude on the host.
5. Read on `~/.ssh/config` and the `.pub` files; private keys stay denied.
6. The area builds `PATH` from its execute rows and keeps `LYM_*` variables by a list of names.

## Work

- Move the area's grants into a list in the `area` config: lym's template holds the default list,
  and a hub's own layer adds grants to it without restating the defaults.
- Ship entries 1 to 6 as defaults, and a grant that lets an orch post creel mail to every approved hub.
- One broad tmux-tier test: an area pane opens with no denied read, and a grant a hub adds takes effect.
- Document the list and how a hub extends it in the area docs.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-07): Default 4, the Claude Code state home, leaves this run

Decision: Ship defaults 1-3, 5, 6 and the orch creel grant as list entries. Default 4 is not shipped in this run and gets no placeholder entry; the orch files it as a board note.

Rationale: Setting XDG_STATE_HOME on a Claude session also moves lym's own state dir for every lym call Claude's tools run, so it breaks the session; how Claude gets its own state home is a design choice the record does not make, and under full autonomy the narrower reading wins.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
