---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shuttleengine/tenter.go#revivalLine
    summary: A stored cmd or resumeCmd holding a terminal control character, such as C-u or C-c, still runs code outside tenter at revival once the session makes the launch script write fail, because launchStrandLocked then types the composed line into the pane.
    fix: "In revivalLine, before tenting.Unwrap, refuse a line holding any control character (strings.IndexFunc(line, unicode.IsControl) >= 0) with an error that names the strand line as unsafe to replay and its way forward, such as `; way forward: remove the strand with lym reed remove and start it again`, so nothing is replayed. Add a TestRevivalLine row with a stored line holding \"\\x15\" that wants that error and no line. Unverified: that no engine writes a tab or newline into a pane line legitimately (claudeengine's buildLaunchCmd and buildResumeCmd write none); if one does, allow that rune alone and refuse the rest."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#RevivalWrap
    summary: The orch revival filter still runs on the stored line while it is wrapped, so its --remote-control regex eats the closing quote of sh -c; Unwrap then fails and the broken line is wrapped again, and a tented orch with orch.remote_control off never revives.
    fix: "Give RevivalWrap a `filter func(line string) string` parameter and apply it in revivalLine to the line tenting.Unwrap answers, before the switch check, so it runs in every branch; a nil filter keeps the line. In internal/reedcli/cli.go, internal/areacli/inside.go and internal/battencli/wire.go, pass orchengine.RevivalFilter(dirs) to RevivalWrap and nil as SetRevival's filter, keeping wire.go's line count since that file is at its length cap. Add a TestRevivalLine row whose stored line is a wrap of `claude --resume 's1' --remote-control 'orch-x'` and whose filter strips the argument, wanting `'/opt/bin/tenter' run -- 'sh' -c 'claude --resume '\\''s1'\\'''`."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/tenter.go#revivalLine
    summary: Every revived line now runs inside tenter, including the status strand, the runs strand, plain shells and an opened session's end steps, which their fresh launch ran outside; owners keep a live, current strand, so they stay tented until the lym build changes, not until their owners replace them as the change description claims.
    fix: Leave the code in place and defer to the run's parent, who either accepts that lym-program strands and end steps run inside tenter after a revival, in which case the change description's sentence about owners replacing them is corrected to say they stay tented until the build changes, or asks for a source outside reed.json that tells which strands a fresh launch confines.
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go#revivalLine
    summary: A line that starts nothing, empty or a lone exit, still resolves ForAgent and makes a check start, so a refused start fails a revival that would run no tenter.
    fix: In revivalLine, right after tenting.Unwrap, return the unwrapped line with no error when it is empty or equals sh.Exit(), before the switch check. Add a TestRevivalLine row with line `exit`, the switch on and a refusing check, wanting `exit` and no check made.
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/reedengine/lock_test.go#TestRevivalCmd
    summary: No test fails if a caller stops installing RevivalWrap or a replay path stops going through launchRevivedLocked; TestRevivalCmd calls revivalCmd directly, and the wiring in the three callers is untested.
    fix: "Add to an existing broad reed resume test that drives Resume through a public verb (unverified: which tmux-tier test in internal/reedengine or internal/reedcli does so; find it and run it with lym gate test naming that package and test) an assertion that the replayed pane line is the wrap's output, using an engine whose SetRevival wrap marks the line. If no such test exists, leave this gap and say so in the fixer report."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/lock.go:74
    summary: The reviveFilter field comment says nil replays the stored line as stored, though the wrap now rewrites it after the filter step.
    fix: "Change the comment to: reviveFilter rewrites a stored command line before a resume or a relaunch replays it; nil keeps the line at this step."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-sole-parsers.md:32
    summary: The new bullet joins two clauses with a comma.
    fix: "Rewrite the bullet as: A pane line that starts a program inside tenter, as a stored strand line holds it: `internal/tenting`, through `Unwrap`; `Confinement.Line` writes the shape it reads."
---

### [BLOCKING] A control character in a stored line still escapes tenter at revival

**Location:** `internal/shuttleengine/tenter.go#revivalLine`

**Issue:** `launchStrandLocked` (`internal/reedengine/spawn.go:82`) composes the prelude, the exports and the rebuilt line, and `stageLaunchScript` (`internal/reedengine/panebin.go:357`) writes them to `<anchor>/.lym/reed/launch/<guid>.sh`.
Only `. '<script>'` is typed into the pane.
When that write fails, `stageLaunchScript` returns the composed line itself, and `send-keys -l` types it byte for byte (`sendKeysLiteralArg` only guards a leading `-`).
The script directory sits in the same `.lym` as `reed.json`, which the goal says the session can edit, so the session can make the write fail, for example by making `.lym/reed/launch` unwritable.
A stored `cmd` such as `\x15evil #` is quoted by `Confinement.Line` inside `sh -c '…'`, but the typed C-u wipes the pane's line editor buffer before the closing quote arrives.
`evil` then runs in the pane shell outside every tent, so the guarantee in `shuttleengine/doc.go` that "the whole replayed line runs inside tenter" does not hold.
The new code is the right site for the fix: it is the one step every replayed line passes through, and a fresh launch never carries a session-written line.

### [MEDIUM] The revival filter breaks a tented orch's line before Unwrap reads it

**Location:** `internal/shuttleengine/tenter.go#RevivalWrap`

**Issue:** `revivalCmd` (`internal/reedengine/lock.go:99-107`) runs `orchengine.RevivalFilter` on the stored line and only then the wrap.
The orch launches through shuttle (`internal/orchcli/start.go:225-247`), so its stored line is a tenter wrap whose inner line ends with ` --remote-control 'name'` (`claudeengine/command.go:382`, `:692`).
The `remoteControlArgument` regex (`internal/orchengine/revival.go:14`) matches the quoted `'\''orch-x'\'''` through the closing quote of `sh -c`.
A run of the pattern turned `… -c 'claude --resume '\''s1'\'' --remote-control '\''orch-x'\'''` into `… -c 'claude --resume '\''s1'\''`.
`Unwrap` then finds an unclosed quote and answers the line unchanged, and `lineInTenter` nests the old wrap inside a new one, so the inner shell fails and the orch does not come back.
The line it once broke never escaped the tent, but the diff introduced the order filter-then-wrap while holding the unwrapped line, so the defect is in its design.
All three lenses' reads and the handler's agree on this one.

### [MEDIUM] Strands a fresh launch ran outside tenter run inside it after a revival

**Location:** `internal/shuttleengine/tenter.go#revivalLine`

**Issue:** The goal asks reed to rebuild the tenter wrap, not to confine lines that never had one.
The diff wraps every revived line, which is defensible since no stored field can be trusted, but it is a call the goal leaves open.
`statuspane.StrandCurrent` (`internal/statuspane/build.go:81`) keeps a live strand whose GUID and build match its sidecar, and `Resume` keeps the GUID.
The status strand and the runs strand therefore stay tented until the build changes, contrary to the change description's "until their owners replace them".
An opened session's marker write and `lym reed remove --detach` (`internal/shuttleengine/open.go:61-66`) also move inside tenter.

### [LOW] A line that starts nothing still needs an accepted tenter start

**Location:** `internal/shuttleengine/tenter.go#revivalLine`

**Issue:** `revivalLine` resolves `ForAgent` and calls `checkStart` before `lineInTenter`, which returns an empty line or a lone `exit` unchanged.
With an unapproved `_tenter/` config, a strand whose line starts nothing fails its revival, and so does every strand `Resume` would launch after it.

### [LOW] Nothing pins that the replay paths and callers use the wrap

**Location:** `internal/reedengine/lock_test.go#TestRevivalCmd`

**Issue:** `TestRevivalCmd` calls `revivalCmd` directly, and `TestRevivalLine` calls `revivalLine` directly.
If `Resume` or the `AddStrandUnless` relaunch went back to `launchStrandLocked` with the raw line, or one of the three callers stopped calling `SetRevival`, no test would fail.
This is the security fix the task exists for, so its break lets a session escape tenter.
Under the rubric's test-economy bullet such a finding is MEDIUM at most; it is LOW here because a tier-zero test cannot reach the wiring.

### [NIT] The reviveFilter field comment is stale

**Location:** `internal/reedengine/lock.go:74`

**Issue:** "nil replays it as stored" no longer holds once a wrap is installed after the filter.

### [NIT] Comma splice in the sole-parsers bullet

**Location:** `pattern/PATTERN-sole-parsers.md:32`

**Issue:** "through `Unwrap`, `Confinement.Line` writes the shape it reads" joins two clauses with a comma.

## Rejected

- Resume aborting every later strand on a wrap error (code-correctness finding 2, second half): `SetRevival` documents that a wrap error launches nothing, a launch error aborted the loop before this change, and a refused start is the operator's to approve; only the no-op line case is kept, as F4.
- `areacli`'s `bootSession` installing a wrap that never runs, since `EnsureSession` relaunches no strand: it replaces the filter that was installed there before, it is harmless, and it keeps the three revival wirings alike.
- `updateStrandLocked` launching a hidden strand's stored `Cmd` with no wrap: a hidden strand is registered only through `lym reed add`, which already runs any `--cmd` its caller gives, so the stored line adds no reach beyond that verb, and it is no revival or relaunch.
- Merge danger `two-way` and blast radius `reed`: the diff changes no record format or config meaning and pushes nothing; reverting it restores the old replay.

## Focus departures

- "Steps after the session in an opened session's line … now run inside tenter: check them against the tenter policy and layers (file writes, tmux socket, process visibility, environment such as LYM_STRAND_NAME) and settle whether they still take effect."
  The hub's `_tenter/` policy is not in this checkout or under the hub's `_bolt`, so I could not read its grants.
  My verdict rests on the fresh launch instead: its inner line already expands `"${LYM_STRAND_NAME}"` inside tenter, and sessions call `lym` inside tenter, so the variable and `lym` reach the end steps too.
  Whether the marker path under the anchor's `.lym` is writable inside tenter is unverified; F3 defers the whole trade-off to the parent.
