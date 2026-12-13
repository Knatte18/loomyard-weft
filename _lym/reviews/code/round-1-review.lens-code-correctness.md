```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function, branch and error path the diff changes, I ran one concrete case to see whether it gives the right result.

**Cases run**

- `triageAgentWrites`, the `ActionTriageAgentDarn` string (`internal/dobbyengine/triageagent.go:72-77`). This is the only Go value the diff changes. It is a string literal joined with `+`, has no branches, and `startTriageAgent` passes it to the prompt unchanged.
  - Case: a lone covered note with no priority and project `p`, written with the worded `lym board upsert` (kind `task`, recipe `darn`, profile `light`, priority `normal`, body, labels, project `p`, no status).
  - Result: correct.
    - `boardengine/task.go:374` stores `normal` as empty, so priority is not a changed field.
    - In `triageguard.go:116-121`, `created` holds the one slug and `removed` is empty.
    - `judgeTriageCreate` (`triageguard.go:196-233`): the note is not parked, since `covered()` already drops parked notes (`triage.go:85`), and it carries no `outsider_text`.
    - Recipe and profile are allowed (`triageguard.go:65,68`), and the task is a draft because no status is named.
    - The changed fields are kind, body, labels, recipe, profile and status, all of which may change. Project is unchanged.
    - The write passes.
- Same write, boundary case: the note carries priority `high`.
  - Result: correct. The write stores `""`, and `field == "priority" && task.Priority == ""` passes (`triageguard.go:226`).
- Same write, boundary case: the note carries `depends_on`.
  - Result: wrong outcome. See the finding below.
- Bundle branch of the same string: a `lym board merge` of two listed notes.
  - Result: correct, and unchanged from the base. `created` holds one slug, `judgeTriageRemove` passes the folded note, and the project may take the removed note's project (`triageguard.go:215-227`).
- Changed comments and YAML in `config.go`, `doc.go` and `template.yaml`: no executable behaviour, so there is nothing to run. Whether their claims are true is the other lenses' job.
- Changed lines in `role-triage.md` and `beam-template-triage-agent.md`: these are prompts, not code. I ran them only as far as the lone-note write path above.

**Findings**

1. MEDIUM, design. Location: `contracts/stencils/beam/beam-template-triage-agent.md:39-40`, against the unchanged escalate rule at line 65.
   - Summary: a lone covered note that carries `depends_on` now sends an escalation to the orch on every triage line that lists it, not once.
   - Evidence:
     - `postTriage` lists every covered note outside the held set on each line that goes (`internal/dobbyengine/triage.go:416-420, 431, 444`).
     - `covered()` does not drop a note with `depends_on` (`triage.go:84-96`), and step 1 of the stencil does not leave one out (`beam-template-triage-agent.md:33-34`).
     - The new step 3 makes the lone group a create write on every line. The guard refuses it with "carries depends_on" (`internal/boardengine/triageguard.go:203-204`), and the stencil says that refusal "is one to escalate" (`beam-template-triage-agent.md:65`).
     - Before the diff, a lone note that was not due waited without any write, so it escalated only on the one line that listed it due. It is recorded in `DueListed` once (`triage.go:424, 465`).
     - Now each line at `full` that lists the note hands it to the orch again.
   - Fix direction: have the agent leave out a note that carries `depends_on` and report it `waits`, in step 1 or among the refusals it settles itself, so that a lone note blocked by a dependency does not wake the orch on every line.

**Tool calls:** none. Everything this lens needed was already in the inherited context.

**Throwaway repositories:** none created.
