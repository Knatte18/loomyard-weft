---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:89
    summary: The new transport key's template comment names a config key in short form as farm.ssh, where PATTERN-config-key-names requires the full gate.farm.ssh.
    fix: "In internal/gateslot/template.yaml line 89, in the comment on `transport: direct`, replace `an SSH session to farm.ssh whose reverse forward` with `an SSH session to gate.farm.ssh whose reverse forward`. Change no other word of the line."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/gate-farm.md:61
    summary: The doc says switching gate.farm.transport back to direct gives a listener the farm dials directly, but a listener first paired under ssh is on 127.0.0.1:<port>, so under direct the farm's one candidate is its own loopback and it never reaches the caller.
    fix: "In docs/gate-farm.md, after the line that opens 'Switching `gate.farm.transport` back to `direct` drains the listener', add the line: 'A listener that a first pairing under the SSH transport bound to the caller's loopback is reached by no farm that dials it: unset `gate.farm.listen` with `lym config gate --layer machine --unset farm.listen` and pair again, which serves every interface, or pair with `--listen` naming an address the farm reaches.' The behaviour this rests on is in internal/gatecli/farm.go farmCandidates (a host that is not the wildcard is the one candidate) and internal/gatecli/pair.go pickListenAddress (a written host is kept, the wildcard is the fallback under direct)."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:77
    summary: "Merge danger calls the door two-way, but the diff adds a machine-layer key that a build without this change refuses: configengine refuses a machine-layer unit its template lacks, so after a revert every gate config load on a machine that set gate.farm.transport fails until the key is removed."
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`, and leave `**Blast radius:** farm` as it is. The refusal this rests on is the warnUnknownKeys doc in internal/configengine/config.go: `The machine and local layers are skipped, since each refuses a unit the template lacks.`"
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/status.go:31
    summary: The lym gate status help lists the farm object's fields but not the forward object farmStatusOf now adds for a live listener that keeps an SSH forward.
    fix: "In internal/gatecli/status.go, in the Long help, after the line that opens `Its farm object holds the farm listener's address`, add the line `A live listener that keeps an SSH forward adds forward, with its destination, whether it is up, and the cause its last session ended with while it does not hold.` before the line that opens `It also holds up`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md#What counts
    summary: The new unbounded, process-spawning loop keepForward in internal/farmlisten/forward.go is missing from the background's list of unbounded waits, which names every other farm loop.
    fix: "In pattern/PATTERN-daemon-wakeups.md, in the `### What counts` list, after the entry for the farm listener's drain wait in `internal/farmlisten/drain.go`, add an entry of three lines in the list's form, with its two-space continuation indent. Line one: '- the farm listener's SSH forward in `internal/farmlisten/forward.go`:'. Line two: '  it starts the next SSH session a second after one whose forward held, and from one second doubling to 30 seconds while no session's forward holds,'. Line three: '  it gives up after a capped count of such sessions in a row, and it does not wake while a session holds,'."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/forward.go#runForward
    summary: runForward sets no cmd.WaitDelay, so a process ssh starts that inherits the stderr pipe, such as a ProxyCommand from the user's ssh config, holds cmd.Wait and with it Run's deferred serving.Wait after the context has killed ssh, delaying the listener's stop or drain.
    fix: "In internal/farmlisten/forward.go runForward, after `cmd := forward.Command(ctx)`, set `cmd.WaitDelay` to a named constant declared beside forwardStderrTail, such as `forwardWaitDelay = 5 * time.Second` with a doc comment saying it bounds the wait for the session's pipes once ssh has ended, so a process ssh started that holds them never holds up the listener's end. Unverified: that the gate's daemon-wakeups scan accepts the literal, which is not sub-second."
---

### [BLOCKING] Template comment names gate.farm.ssh in short form

**Location:** internal/gateslot/template.yaml:89

**Issue:** The comment on the new `transport: direct` line says the listener keeps an SSH session to `farm.ssh`.
PATTERN-config-key-names requires a config key named in a comment to be written in full as `<module>.<dotted path>`.
The template's own comments follow that rule elsewhere, as `gate.tiers.<tier>.diff_only` on line 18 and `gate.inert_paths` on line 27 show.
The `--set` arguments on lines 81 and 92 are command arguments, not key names, and are not part of this finding.
Under the rubric, a violation of a listed constraint is BLOCKING however small it is.

### [MEDIUM] Switching back to direct does not reach a listener first paired under ssh

**Location:** docs/gate-farm.md:61

**Issue:** Under the SSH transport, a first `lym gate farm pair` writes `gate.farm.listen` as `127.0.0.1:<port>`, through `pickListenAddress`'s loopback fallback.
Switching the transport back to `direct` drains that listener, and the next one serves the same written address.
`farmCandidates` then hands the farm `127.0.0.1:<port>` as its one candidate, because that host is not the wildcard.
That address is the farm machine's own loopback, which reaches no caller.
The doc says the next gate call starts a listener the farm dials directly, so an operator who follows it gets a farm that never connects and no way forward.

### [MEDIUM] Merge danger calls a one-way change two-way

**Location:** _lym/landing/summary.md:77

**Issue:** The diff adds `farm.transport` to gate's template, and the doc puts the key on the machine layer.
`configengine` refuses a machine-layer unit that its template lacks.
After a revert, a machine that set `gate.farm.transport` fails every gate config load until the key is removed from `gate.machine.yaml` by hand.
That is a change to a file format another build reads, which the rubric's Merge danger bullet rules out for a `two-way` door.

### [LOW] Gate status help omits the forward object

**Location:** internal/gatecli/status.go:31

**Issue:** `farmStatusOf` now adds `forward` for a live listener that keeps an SSH forward, and the farm section of `farmdoc.go` describes it.
The `lym gate status` help still lists only the farm object's earlier fields.

### [LOW] The new forward loop is not listed among the unbounded waits

**Location:** pattern/PATTERN-daemon-wakeups.md#What counts

**Issue:** `keepForward` runs for as long as the listener does and spawns ssh on each pass.
Its timing complies with the rule: a one-second base, doubling to `farmwire.RedialBackoffCeiling` while no session holds, and a capped attempt count.
Every other farm loop appears in the background's list, and this one does not.
The list is how review finds a loop the scan does not see.

### [LOW] runForward's wait has no pipe bound

**Location:** internal/farmlisten/forward.go#runForward

**Issue:** `cmd.Stderr` is a `tailWriter`, so `exec` copies stderr in a goroutine that `cmd.Wait` waits for until EOF.
A ProxyCommand or other child of ssh that inherits the pipe keeps it open after the context kills ssh.
`Wait` then blocks, and so does `Run`'s deferred `serving.Wait()`.

## Focus verdicts

- Setup script widening to `restrict,port-forwarding`: no defect.
  The authorized line carries no `command=`, so the key already gets a shell as `lymfarm`.
  Forwarding, local or remote, reaches nothing that shell cannot already reach.
  `GatewayPorts no` keeps remote binds on the loopback.
  A `permitlisten` grant per key would have to track every hub's port on the caller machine, and the Idea does not ask for it.
  The `grep -vF … || true; echo …; } > .new; mv` rewrite holds under `set -e` with the file absent and with the file holding only the key's line.
  `chown` and `chmod 600` run after the `mv`.
- Port collision on the farm's loopback: `ExitOnForwardFailure` ends a session whose bind fails, and its cause names the way forward.
  The way forward is to unset `gate.farm.listen` and pair again, which picks a new kernel-given port.
  A farm that dials another hub's forward fails the token proof.
  No defect.
- Transport default: `configengine` fills a template key that the stack lacks in memory, so an existing hub with no key loads as `direct`.
  An explicit empty or unknown value is refused, naming the key in full.
  The Machine category matches the per-machine opt-in.
- Retry, backoff and give-up: `keepForward` matches the farm dial loop's backoff, and the wait resets after a session that held.
  The capped count is the one departure, and PATTERN-child-processes requires it.
  `drainingWithForward` drains the listener, and the session ends with ctx.
  The one gap is F6.
- Switching transport: direct to ssh and a changed `gate.farm.ssh` each drain the listener and restart it, through `DrainForwardMoved` and `startFarmListener`'s forward comparison.
  The background start then hands the farm the loopback pairing.
  ssh to direct is F2.
  A kept wildcard listen under ssh is reached at the caller's loopback, and the docs say so.
- Tests: the new rows check what their names state.
  The give-up path has no test.
  Under the rubric, a missing test is a finding only for a behaviour that broke before or guards against data loss, and this one does neither.
  `TestFarmForwardCommand` is a cheap tier0 test of the command's arguments, which no other test covers.
- Docs and pattern: the SSH transport is described as an option beside the direct dial, and the keepalive figures match the constants: 15 seconds by 3, under a minute.
  The gaps are F1, F2, F4 and F5.

## Rejected

- The code-scope lens raised no finding. Its trace maps every change to a goal point, a forced edit or PATTERN-child-processes's count cap, and this review accepts that trace.
