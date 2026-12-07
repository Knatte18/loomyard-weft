# Design round for the closed area: nine questions from the outside-needs survey

`area-design-round` · Note · enhancement, process, reed, claude

## What was seen (2026-12-07)

The research task `area-outside-needs-survey` walked a hub's life inside its closed area under `strace`.
Its report, `docs/research/area-outside-needs-survey.md`, lists every denial and outside need,
and ends with nine design questions for the operator.
The orch put them to the operator on 2026-12-07; the operator was on the phone and asked them kept here until a design round.

Corrections the report makes to earlier readings:

- The ssh denials of `~/.ssh` were a rig effect: ssh took its home from the password database, the grant follows `$HOME`.
- `lym claude login`'s print-mode error is not the area's: it fails the same with the area off.
  lym hands Claude a pipe as standard output on any terminal (`UseReadableOutput` in `internal/clihelp/readable.go`,
  `startOperatorSession`), so Claude takes print mode.
- The severe one: on a machine with no machine id, lym inside cannot create `~/.config/lym/machine.lock`,
  so the prime is never claimed, the dobby does not start and no run starts.

## Questions and the orch's recommendations

1. **The area shell's rc.** Recommended: an rc file of the area's own, with a prompt that says the shell is inside,
   `HISTFILE` under the hub's area directory, and `PATH`. A read grant on the host's dot files would run host setup inside.
2. **`/dev/tty`.** Recommended: grant read, write and ioctl on that one file, so a passphrase prompt works.
3. **The machine id on a machine that has none.** Recommended: `lym area start` writes it on the host before it starts the area;
   lym inside only reads the record.
4. **Claude Code's own files.** Recommended, pending a trial: an area session gets a state home under the hub's area directory;
   the operator updates Claude on the host.
5. **ssh's own files.** Recommended: grant read on `~/.ssh/config` and the `.pub` files; private keys stay denied.
6. **The environment.** Recommended: the area builds `PATH` from its execute rows and keeps `LYM_*` by a list of names.
7. **The login verb.** Recommended: re-scope `area-claude-login-print` to the operator verbs' output wrapper, outside the area.
8. **lym's `/proc` reads.** lym inside read `/proc/<n>/cgroup` 3.3 million times in one walk, the creel daemon over half.
   Recommended: a bug note of its own.
9. **Name service daemons.** Recommended: wait; Neve runs none and lookups fall back to files.

## The operator's question on the design (2026-12-07)

The operator asked whether a standalone Landlock program that runs lym inside would be simpler.
The orch's answer: `lym area exec` already is that launcher, only inside the lym binary.
A separate program would not remove any of the nine questions, since each is about what lym and its tools need outside,
and the host-side supervisor stays for the bus scopes, windows, the Slack relay and the machine id.

## Next

After the operator's answers: rewrite `area-shell-bashrc` into one area fix for questions 1 to 6,
rewrite `area-claude-login-print` into the login verb's fix, file the note for question 8,
and ask the operator to lift the parks on both tasks.
