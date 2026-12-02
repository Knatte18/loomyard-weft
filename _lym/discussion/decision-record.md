## Goal

````markdown
# The arbiter and the orch both settle one Code-Review stop (`arbiter-orch-in-scope-race`)

### Seen (2026-12-01)

On 2026-11-30 a Code-Review stop got an in-scope finding (F4) recorded that the orch's own `--in-scope` call was refused for.
`RecordInScopeContinue` writes nothing on a refusal, so the most likely writer is the arbiter:
its stencil lets it run `lym loom circling continue --in-scope` with its own ids,
and it judged the same stop while the orch was settling it.

### Idea

Let only one of the arbiter and the orch settle a stop:
`circling continue` from the orch, or from the arbiter, is refused while the other holds the stop,
naming who holds it.

# Gate and gate-fixer start while the writer still awaits a recorded decision; the writer commits the fixer's edit (`gate-fixer-overlaps-writer`)

Imported from [issue #323](https://github.com/Knatte18/loomyard/issues/323).

### What happened

A Darn-Write writer posted `lym creel post --parent --expect-reply`, asking the parent to record a decision.
The parent first answered with an acknowledgement: it was recording the decision, and the writer should go on once it landed.
The writer ended its turn to keep waiting.
lym took that turn end as the writer's completion: the Darn-Write gate ran, found a comment finding and spawned a gate-fixer in the same worktree.
The `LOOM` mail announcing the recorded decision then woke the writer while the gate-fixer was working.
The writer saw the gate-fixer's uncommitted edit, judged it harmless and committed it with `git commit -am` under its own subject.
The gate-fixer then found a clean tree, and the commit lacks the `fix:` prefix its own commit would have carried.

Timeline (2026-11-30, local time; mail and commit times from the writer's session transcript):

- 10:50:25 turn end held, the writer awaits a reply
- 10:50:26 the parent's acknowledgement (message 4038) wakes the writer
- 10:50:30 the writer ends its turn, still waiting for the decision to land
- 10:50:31 gate runs, gate-fixer spawned
- 10:51:34 `LOOM` mail (message 4039) wakes the writer
- 10:51:42 the writer commits the gate-fixer's edit

Trace lines:

```
10:50:25.183 INFO shuttle: turn end held, the agent awaits a reply  strand=ly:githubclient-flaky-test:darn
10:50:26.195 INFO shuttle: session state  state=busy cause=turn loop=running
10:50:31.636 WARN loomshed: verify gate found comment line findings  gate="Darn-Write gate" attempt=1 count=1
10:50:31.858 INFO shuttle: run started  role=gate-fixer
11:07:05.164 WARN shuttle: stopping a strand   (the gate-fixer)
11:09:28.612 INFO shuttle: run finished   (the writer)
```

### Why it is abnormal

Two agent sessions were active in one worktree, and one committed the other's unfinished work.
The same overlap could commit a half-made edit.

### What to do

- Keep the expect-reply hold when the reply is only an acknowledgement that promises a later message, or have the parent's instructions forbid such an interim reply when `lym loom decision add` will send its own mail.
- Once the gate has started on a writer's output, hold that writer's mail until the gate and its fixer have finished, or stop the writer session first.

Provenance: task `githubclient-flaky-test`, note `gate-fixer-darn-write.md`.

````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - arbiter-hold-refusal-assumes-driver (class consistency, severity MEDIUM, open in rounds 1)
  - gate-hold-check-then-act (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
