# Move the board policy and intake rules into specs that readers print

The `board-policy` skill held the board rules itself, so a stencil or role text that needed one had to restate it.
The board policy is now split by topic into shipped specs, and the intake rules and the build ban each stand once:

- `lym board policy <topic>` prints one topic: `notes`, `tasks`, `benches`, `operator-word` or `session`.
  The `board-policy` skill is now a short index naming the topic to print before each kind of step.
- `lym board intake rules` prints the intake rules: which issues come in, who runs intake,
  and how an issue from an untrusted account is vetted.
  The orch role, the intake stencils and the `ly:board` skill point at it, and the skill keeps the verbs' payloads.
- The ban on building under `.scratch`, `.lym` or `_lym` moves from the two engines' edit directives and the orch role
  to the shipped heddle entry `lym-build-places`, which every agent's instruction file carries.

## Design decisions

- The whole board policy is split by topic, so a topic is printed only at the step that needs it.
  That includes topics such as `benches` and `session`, which only the `board-policy` skill points at.
- There is no general rule that a skill is never a source:
  content that only a skill's own readers need may stay in it.
- The board policy no longer says that a started run's task is frozen or that a `user` note never runs:
  the board's commands already refuse both.
- The autonomy table's rows for board and intake steps now name the specs as the texts that enforce them,
  and `docs/overview.md` is updated to match.
- The research report `one-instruction-per-job` is marked acted on: these were its remaining jobs.

## To check by hand

- The branch adds no test that runs the `policy` or `intake rules` verbs.
  In a hub with this build deployed, run `lym board intake rules` and each `lym board policy` topic,
  and check that the rendered `board-policy` skill names them.

## Merge danger

**Door:** two-way
**Blast radius:** board
