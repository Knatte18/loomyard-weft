---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/dobbyengine/piecer.go#startPiecer
    summary: The nudge verb makes the piecer block in the foreground for half of beam.piecer_timeout_min (5m0s at the default), a cap not taken from the keep-warm resolver for the piecer's role, against PATTERN-daemon-wakeups' keep-warm cap rule.
    fix: "In startPiecer, bound nudgeWait by the piecer role's keep-warm cap as well as by half the piecer's timeout: nudgeWait = min(timeout/2, cap), where cap is shuttleengines.KeepWarm(<config dirs>, <the piecer's strand name>).Cap, and a zero Cap (an engine that keeps nothing warm, as Codex answers) leaves timeout/2 alone. The established callers resolve it that way (internal/loomcli/parentreview.go:325, internal/boardcli/serveopen.go:184). dobbyengine does not call shuttleengines today, so resolve the cap behind a new seam on the dobby's Piecer deps, wired in internal/beamcli/dobbydeps.go, and give the test harness's fake a fixed cap. Unverified: whether dobbyengine may import shuttleengines directly, and the exact strand name to pass for a piecer before its launch; KeepWarm needs only a name whose role segment is agentname.RolePiecer, since it resolves the cap by base role. Keep the doc.go bullet and the commit-facing wording in step: the wait becomes half the piecer's time, capped at its keep-warm cap. Update TestPiecer_RunNotice's expected --timeout literal to the capped value the fake gives."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/piecer.go#startPiecer
    summary: With beam.piecer_timeout_min above 120 the nudge wait passes the one-hour foreground ceiling the stencil names, so the tool kills creel post before it prints a reply or that none came.
    fix: "In startPiecer, also cap nudgeWait below the one-hour foreground ceiling, so it holds on an engine whose keep-warm Cap is zero (Codex) as well, for example nudgeWait = min(nudgeWait, 55*time.Minute) through a named constant beside piecerContextCap stating why: the foreground-timeout engine block gives the command one hour (contracts/stencils/engine/claude/foreground-timeout.md, contracts/stencils/engine/codex/foreground-timeout.md), and BASH_MAX_TIMEOUT_MS is one hour (internal/shuttleengine/claudeengine/doc.go:306). internal/dobbyengine/config.go bounds beam.piecer_timeout_min only from below, so the cap belongs on the wait, not on the key."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/beam/beam-template-piecer.md:47
    summary: "The line \"Run `nudge` in the foreground ...\" renders even when the settlement table withholds the nudge verb, telling a piecer how to run a verb it may not run, beside \"Run only these verbs\"."
    fix: "Make the line conditional as the reading bullet above it is: \"When `nudge` is among your verbs, run it in the foreground {{template \"engine-foreground-timeout\"}}, since it waits for the reply.\" Keep the engine-block include as the bare action so ReadForEngine resolves it."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/dobbyengine/piecer_test.go:313
    summary: "The new want string \"Run `nudge` in the foreground with the Bash tool's `timeout` at 3600000\" asserts the static prose of the piecer stencil and the Claude engine block, which the rubric's test economy counts as a finding."
    fix: "Drop that string from the want list in TestPiecer_RunNotice and keep only the \"lym creel post --wait-reply --timeout 5m0s <agent>\" assertion, which checks Go-filled text. The block's resolution stays pinned by the row's started count and by the per-engine parity producer buildPiecer (internal/shuttleparity/producers_test.go:388). Unverified: that the test still fails once the code it covers is broken, beyond the started count; a broken include fails the fill, so no piecer starts and the started count catches it."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2283
    summary: The overview's piecer paragraph and the beam.piecer_timeout_min comment in internal/dobbyengine/template.yaml describe the setting only as the piecer's run bound, and the overview names only a creel nudge, though the nudge now waits for the reply for half that setting.
    fix: "In docs/overview.md, after the sentence that names beam.piecer_timeout_min as the bound of the piecer's run, add one sentence: the piecer's creel nudge waits for the agent's reply and prints it, for half of beam.piecer_timeout_min (capped as F1 and F2 settle). In internal/dobbyengine/template.yaml line 23, extend the comment to say the nudge verb waits half of it for a reply."
---

### [BLOCKING] The nudge wait is not capped by the piecer's keep-warm cap

**Location:** `internal/dobbyengine/piecer.go#startPiecer`

**Issue:** The changed nudge verb has the piecer block in the foreground on `lym creel post --wait-reply` for `timeout/2`.
`PATTERN-daemon-wakeups`' keep-warm rule reads: "Bounding a wait an agent blocks on: the cap from `shuttleengines`' one keep-warm resolver for the caller's role, never a constant bar its fallback".
On Claude the piecer role has no `claude.keep_warm_cap_roles` entry, so its cap is `claude.keep_warm_cap`, 250s, under a `claude.prompt_cache_ttl` of 5m (`internal/shuttleengine/claudeengine/template.yaml:3,8-9`).
At the default `beam.piecer_timeout_min` of 10 the wait is 5m0s, which reaches the cache lifetime, so a nudge that waits its full time lets the piecer's prompt cache go cold.
A larger setting widens the gap.
No `Pattern-Departure:` trailer on de78306af names the rule.

### [MEDIUM] A long piecer timeout pushes the wait past the tool's one-hour ceiling

**Location:** `internal/dobbyengine/piecer.go#startPiecer`

**Issue:** `nudgeWait` is half of `beam.piecer_timeout_min`, and the key has only a lower bound (`internal/dobbyengine/config.go`).
At 180 the verb reads `--timeout 1h30m0s`, while both engines' foreground-timeout copies give the command one hour and Claude's `BASH_MAX_TIMEOUT_MS` is one hour.
The tool then kills the command, and the verb prints neither the reply nor that none came, against the wording the diff gives it.
F1's keep-warm cap removes this on Claude, but Codex answers a zero cap, so this needs a cap of its own.

### [LOW] The foreground line ignores whether the piecer holds the nudge verb

**Location:** `contracts/stencils/beam/beam-template-piecer.md:47`

**Issue:** The verbs list is filtered by `piecerVerbsAt(level)`, and the reading bullet at lines 32-33 is conditional on the verb being "among your verbs".
The new line after `{{.verbs}}` is unconditional, so a piecer without `nudge` is told to run it, beside "Run only these verbs, each as written".
The earlier rules on the creel log and on nudging again only for something new are kept.

### [LOW] A new assertion checks static stencil prose

**Location:** `internal/dobbyengine/piecer_test.go:313`

**Issue:** The second want string in `TestPiecer_RunNotice` is the stencil's own sentence and the Claude engine block's text.
It pins wording no code reads, and the include's resolution is already covered by the row's started count and the per-engine parity producer.

### [LOW] The overview and config comment do not say the nudge now waits

**Location:** `docs/overview.md:2283`

**Issue:** `beam.piecer_timeout_min` now also sets how long the piecer's nudge waits for a reply.
Only the package doc (`internal/dobbyengine/doc.go`) says so; the overview's piecer paragraph and the key's comment in `internal/dobbyengine/template.yaml:23` still describe it as the run's bound alone.

## Rejected

- code-correctness F2, the wait taking half a wall-clock deadline that also counts launch time, so a second full nudge reaches the deadline: the change description names the half-and-half split as its design, the stencil allows a second nudge only for something new, and F1's cap shortens the wait on Claude.
- code-correctness F3, `--wait-reply` implying `--expect-reply`, so creel chases a "carry on" nudge: the board entry asks for a bounded wait that reads the reply, which needs a post that expects one; the chase is the cost of the approach the entry licenses.
- code-scope: no findings; every change traces to the entry's second way or is forced by it.

Holistic checks that found nothing:
the decision record's goal is met by its second way, and the commit message and change description match the diff;
`--wait-reply` and `--timeout` exist on `creel post` and `5m0s` parses as a Go duration;
reply, timeout, unanswered and returned outcomes each print through `runVerb`;
`ReadForEngine` resolves the block for both registered engines and keeps the header comment;
the `## Merge danger` door `two-way` holds, since the diff changes no record or board format, deletes nothing and pushes nothing, and `piecer` covers what it can break.

## Focus departures

- "The waiting piecer: can anything cut the wait short or misread it while the piecer blocks, such as shuttle or watchdog idle and stall detection, the piecer's own time limit, a reply routed or delivered by hook elsewhere, or several nudges in one run that together outlast beam.piecer_timeout_min?"
  Driven for the piecer's time limit and for several nudges (rejected above), and the correctness fork searched shuttle for idle or stall kills of a blocked session and reported none.
  Whether creel's hooks also hand the reply to the piecer as mail at its next tool call was not traced to the delivery code; a duplicate there would be harmless, since the verb's output already holds the reply.
