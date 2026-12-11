---
round: 2
focus:
  - "internal/dobbyengine/reflect.go prepareReflection, failReflection and reflectionBackoff, with the Config seam in internal/beamcli/dobbyagents.go: settle whether a loom.friction.timeout_min of 0 (which defers to shuttle.run_timeout_min) can still give a record a deadline equal to now or a backoff wait of 0, so that an agent is started and then stopped as timed out on consecutive ticks."
  - "internal/dobbyengine/reflect.go failReflection: settle whether the strand stop and the record clear still happen when the loom config does not load, and whether a failed retry-state write can leave an attempt uncounted while the record is already cleared."
  - "internal/dobbyengine/reflect.go readReflection and the retry-state read in prepareReflection: settle what a malformed reflection.json or retry.json does on each tick, compared with how readKeptAgents in internal/dobbyengine/loop.go treats an undecodable record."
  - "internal/frictionengine/spec_test.go TestReflectionPromptAndSpec, rewritten from TestBuildReflectionSpec_SkillsAndParentDirective: settle whether any test still asserts that ReflectionSpec carries no inline Skills and no Requires, and that the no-parent prompt lacks the text \"Your parent is\"."
  - "Doc comments touched or made stale by the reflection agent: AgentShuttle in internal/dobbyengine/tidy.go, Deps.NearestOrch in internal/dobbyengine/loop.go and the list in internal/lymdirs/doc.go. Settle whether each states who uses it correctly and names the constant it describes."
---

Round 1 findings drive these entries. Each entry is a question to settle against the current diff.
