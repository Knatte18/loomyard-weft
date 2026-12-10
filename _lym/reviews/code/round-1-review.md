---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/claudecli/machine.go#operatorLaunchInTenter
    summary: Under tenter run the operator's session loses the account lym claude picked, since CLAUDE_CONFIG_DIR reaches tenter's environment and tenter passes on only the names its policy keeps.
    fix: "Carry launch.Env inside the confined argument list. In internal/tenting/tenting.go change Confinement.Argv to take the environment too, as Argv(program string, args []string, env map[string]string), and for a non-zero Confinement return c.Tenter with [run, --, env], then `-u NAME` for each empty value and NAME=VALUE for each other value in sorted name order, then program and args. The zero Confinement still returns program and args unchanged. In operatorLaunchInTenter pass launch.Env, and keep launch.Env set so startOperatorSession behaves as before. Add a row to TestConfinement_Argv with a literal expected list, such as env {CLAUDE_CONFIG_DIR: /a, X: \"\"} giving [run -- env -u X CLAUDE_CONFIG_DIR=/a /usr/bin/claude --continue]. Unverified: that `env` is on the PATH a hub's _tenter policy grants; name it in the claudecli doc line next to the tenting sentence if the fixer cannot confirm it."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/shuttleengine/config.go#ConfigSpec
    summary: shuttle.tenting is CategoryNone, so a worktree's local layer can turn it off where the hub turned it on, and an agent's gate run and relaunches then run unconfined, against the record's rule that code an agent wrote never runs unconfined.
    fix: "Defer to the run's parent, who chooses one of two. (a) Accept it: the record asks for a local layer that turns the switch on, and the change description already says the same openness lets a worktree turn it off; leave the code. (b) Let a worktree only turn the switch on: classify tenting as configengine.CategoryGuard so the local layer refuses it, and add a separate local-only key that can only add confinement, or read the hub layers and the local layer apart and take their OR in shuttleengine, gatecli.gateConfinement and claudecli.operatorLaunchInTenter."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/tenting.go#gateConfinement
    summary: The record says a gate's test run runs in a confinement with no network, and the diff neither enforces that nor states that the operator's _tenter-gate policy must deny the network.
    fix: "Defer to the run's parent, who chooses one of two. (a) The policy is the operator's: state in internal/gatecli/doc.go's Confinement section, the shuttle template.yaml tenting comment and the docs/overview.md gate paragraph that _tenter-gate/grants.yaml must allow no network access. (b) lym checks it: gateConfinement reads the policy's network section through the tenter module and refuses a policy that grants network access. Unverified for (b): which exported tenter v0.2.0 function reads a grants file's network section; the tenter README names ContractOf, which was not read."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:712
    summary: The gate package doc still says every shell's LYM_GATE_CHILD_ entry is inherited by what it starts and that the verb kills every process carrying it, which a tenter-wrapped call no longer does.
    fix: "In the paragraph at internal/gatecli/doc.go:712, after the Bound sentence, add: a shell run inside tenter passes the entry on to nothing it starts, so neither the process cap nor that kill sees its processes, and tenter ends its PID namespace when the shell ends."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The change description's Open risks name the hub's _tenter/grants.yaml as a session's policy, while tenter reads _tenter in its start root, the worktree the pane runs in, as the diff's shuttle doc says.
    fix: "In _lym/landing/summary.md's first Open risks bullet, replace \"if the hub's `_tenter/grants.yaml` keeps them\" with \"if the `_tenter/grants.yaml` at the root of the session's worktree keeps them\"."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/run.go:28
    summary: The diff drops the Runner doc comment's two lines on the caller's duty to pass absolute paths, which no decision asks for.
    fix: "Restore above `type Runner struct` in internal/shuttleengine/run.go the two lines the base holds: \"// Runner is told its anchor path, worktree root, and pane cwd as plain strings and derives none of them;\" and \"// populating all three with usable absolute paths is the caller's obligation.\""
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#Look
    summary: Off Linux, Look answers no tenter, so with the switch on all three callers warn that no tenter is on PATH even when one is installed.
    fix: "In internal/tenting add an exported func Absence() string answering \"tenter runs on Linux alone\" when runtime.GOOS is not hostOS and \"no tenter is on PATH\" otherwise. In gatecli.gateConfinement, claudecli.operatorLaunchInTenter and shuttleengine.launchWithTenter, build the warning's cause from the switch name, \" is on but \" and tenting.Absence(), instead of the fixed no-tenter-on-PATH text."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger blast radius says shuttle, while a wrong change also breaks gate runs and the operator's lym claude session.
    fix: "In _lym/landing/summary.md's Merge danger section, change the Blast radius line's value from shuttle to hub."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/tenting.go#warnUnconfined
    summary: "A lym gate red-first call warns under the prefix \"gate test:\", since warnUnconfined hard-codes it and red-first calls gateConfinement too."
    fix: "Give gateConfinement and warnUnconfined a verb parameter and print it as the prefix; pass redFirstVerb from runRedFirst in redfirst.go and \"gate test\" from runTest in run.go."
---

### [BLOCKING] lym claude under tenter starts on the wrong account

**Location:** `internal/claudecli/machine.go#operatorLaunchInTenter`

**Issue:** `startOperatorSession` sets the account's `CLAUDE_CONFIG_DIR` from `launch.Env` in the environment of the process it starts (`machine.go:348-359`).
With the switch on, that process is tenter.
tenter's README (§env) says the program's environment holds each name under `keep`, "It holds nothing else."
Unless the worktree's `_tenter/grants.yaml` keeps `CLAUDE_CONFIG_DIR`, `lym claude run` or `login` on account N silently starts Claude on its default config directory.
The shuttle path is safe, because claudeengine puts the variable inside the pane line, which runs inside the confinement.

### [MEDIUM] A worktree can switch confinement off

**Location:** `internal/shuttleengine/config.go#ConfigSpec`

**Issue:** `"tenting": configengine.CategoryNone` opens the key to the local layer in both directions.
The record's entry "A tenting switch chooses tenter, not PATH" asks for a local layer that turns it on.
The entries "Every LLM and every gate test run under tenter" and "The gate under tenter" rest on agent code never running unconfined, and on keeping the gate policy out of the agent's reach.
A task worktree's local layer setting `tenting: false` undoes both for that task's gate runs and relaunches.
`gatecli/gateload.go:configDirs` and `fabricengine.ConfigDirs` both include the anchor's local layer.
The change description names this openness but no ruling accepts it, so the parent decides.

### [MEDIUM] "No network" for gate runs is neither enforced nor documented

**Location:** `internal/gatecli/tenting.go#gateConfinement`

**Issue:** `gateConfinement` checks only that `_tenter-gate` is a directory.
tenter always gives the program a network namespace holding `lo` alone, but its README's `network` section lets a policy grant `access: proxy`.
Nothing in the diff's docs tells the operator that the gate's policy must deny network access.

### [LOW] gatecli's doc still promises the process-tag kill

**Location:** `internal/gatecli/doc.go:712`

**Issue:** The paragraph says the `LYM_GATE_CHILD_` entry is "inherited by what it starts" and that the verb kills every process carrying it.
`gaterun/doc.go` gained the caveat for a tenter-wrapped shell; this paragraph did not.

### [LOW] The change description misplaces the sessions' policy

**Location:** `_lym/landing/summary.md`

**Issue:** tenter's `cli/doc.go` reads `_tenter` in the start root, the first directory up from the working directory that holds `.git`.
For a session, that is the worktree its pane runs in, as the diff's `shuttleengine/doc.go` says.
The summary's "the hub's `_tenter/grants.yaml`" contradicts that.

### [LOW] Runner doc comment lines dropped with no cause

**Location:** `internal/shuttleengine/run.go:28`

**Issue:** The removed lines state a caller obligation that `NewRunner` still has; no decision or traced change asks for removing them.

### [LOW] The off-Linux warning names the wrong cause

**Location:** `internal/tenting/tenting.go#Look`

**Issue:** `Look` returns `""` when `runtime.GOOS` is not `linux`.
Each caller's warning then says no tenter is on PATH, which misleads an operator who installed tenter on a macOS host.

### [LOW] Blast radius narrower than the diff

**Location:** `_lym/landing/summary.md`

**Issue:** The diff changes `gatecli`, `gaterun` and `claudecli` as well as shuttle, so a defect breaks gate calls and the operator's own session too.
The line holds one word, and `hub` covers those parts.

### [NIT] Red-first warns as gate test

**Location:** `internal/gatecli/tenting.go#warnUnconfined`

**Issue:** `runRedFirst` calls `gateConfinement`, whose warning opens with the fixed `gate test:` prefix, so a red-first caller reads a warning named after the other verb.

## Rejected

- code-affected-set F3, `_tenter-gate` outside `_lym` and `.lym`: the record's entry "The gate under tenter" names `_tenter-gate/` in the Bolt checkout, and lym only reads it, never placing a file there, so PATTERN-lym-files' placement rule does not govern it. A finding against that location would be against the answer key.
- code-affected-set F4, `shuttleengine/doc.go:61` provider-key sentence: `shuttle.tenting` is no provider key, so the sentence stays true.
- code-correctness F3, tenter's own refusal read as a failed tier: tenter writes its refusal line to the shell's output, which the tier's failure report prints, so the caller sees the cause; nothing is swallowed.
- Test economy, no tests of `gateConfinement` and `operatorLaunchInTenter` (focus item): each untested branch is a single case. The rubric makes a missing single-case test no finding, and the change description names the gap.
- Every LLM session under tenter (focus item): every `NewRunner` site reaches `Runner.launch`, `Open` or a relaunch, and each of those is wrapped. The other `AddStrand` sites start lym's own status and runs panes, and the area's boot-session starts reed, so there is no gap.
- Every gate shell wrapped (focus item): the tier commands and both build steps pass the confinement. The `go list`, prebuild and source-key `go` runs, the farm and ssh execs, and the detach re-exec of lym run no tier command or build step, which is the record's scope.
- `lineInTenter`'s exit tail (focus item): a Claude Cmd ends in an env assignment's command and its ResumeCmd in `||`, so only Codex's `; exit` matches, and the pwsh dialect is never reached because `Look` answers nothing off Linux.
- Lost `LYM_GATE_CHILD_` tag in the change description (focus item): the summary's Open risks records it, as point 4 of "The gate under tenter" asks.
