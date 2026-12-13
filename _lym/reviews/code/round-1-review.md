---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/gitexec.go#runAttempt
    summary: While a start is registered, a git start refused for EAGAIN inside the freeze verb is no longer retried and is misreported as git exiting 126 or as a *FreezeRefusedError
    fix: "In runAttempt, when frozen is set and the verb exits 126 (no matching start, tenter's runDirectly) or 125 (matched start, tenter's freezeCgroupRefusal on child.Start), and errBuf holds the EAGAIN text \"resource temporarily unavailable\", return an error that wraps syscall.EAGAIN (fmt.Errorf with %w) instead of the exit code or the *FreezeRefusedError, so proc.NoteSpawnAgain in runSpawning retries it as it retries a direct git start. If that text match is judged too brittle, instead state the bound in doc.go's # Start retry section: under tenter freeze only the lym binary's start is retried, and a git start the verb cannot make returns exit 126 or a *FreezeRefusedError. Unverified: the exact wording Go's fork/exec error gives for EAGAIN as tenter prints it on this kernel."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/gitexec.go#runAttempt
    summary: On the remote path the stall timer starts with the freeze verb, so the verb's holds, up to holdTimeout plus requestWait per matched start, count against stallBound and can kill a healthy fetch or push as stalled and start a machine-wide host wait
    fix: "When frozen is set on the remote path, measure stallBound from git's own start rather than the verb's. Add GIT_TRACE=<second lymtemp file> to the child environment beside GIT_TRACE_PACKET. git writes that file's first line as it starts. Have the stall check arm its stallBound countdown only once that file is non-empty, and keep the unfrozen path as it is. Update the comment at the stall timer ('an empty trace at the bound means the remote never answered') to say the bound runs from git's start. Unverified: that git writes its first GIT_TRACE line before any network I/O for fetch, push and ls-remote. If it does not, the fallback is to name the bound in runAttempt's doc comment and doc.go: under the verb, the hold time counts against stallBound."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/planglyph/delta.go
    summary: quarry's delta read spawns its own git in a task worktree, outside gitexec, so it runs unfrozen; the Aim asks for every host git child in a worktree with a tented start, and only the writer's own doc and summary accept the gap
    fix: "Two choices for the run's parent. Either build what is missing: route planglyph.Delta's git through gitexec (and so through the freeze verb), for example by computing the diff with gitexec.Run and handing quarry the text, if quarry offers an entry point that takes diff text. Or accept the gap as a ruling, keeping the Bound line in internal/gitexec/doc.go. Unverified: whether quarry v0.6.0 exposes such an entry point; quarry's gitsrc runs exec.Command(\"git\", ...) itself, per the comment at internal/planglyph/delta.go:21."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger blast radius names gitexec, but the diff can break every lym verb that runs git, in every hub of the user on the machine: the registration directory is per user, and the tenter pin also changes every tented start"
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to `**Blast radius:** machine`. Keep `**Door:** two-way`: the diff changes no record format, config meaning or outward push."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitexec/freeze.go#FreezeRefusedError
    summary: The refusal causes listed in the FreezeRefusedError doc, doc.go's Tented starts, the pattern background and the summary omit the refusal for a matching start that is orphaned or unsettled, or whose registration lock stays held, which is the refusal the new test drives and the one that refuses every git in that tree until the operator cleans up
    fix: "Add that cause to the FreezeRefusedError doc comment (internal/gitexec/freeze.go), to the refusal sentence of doc.go's # Tented starts, and to the summary's Refusal bullet: the verb also refuses while a matching start is orphaned or unsettled, or its registration lock stays held, and its line names the cleanup. Optionally also add the unreadable registration directory or repository. Keep each list as the doc's own sentence, not a quote of tenter's."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger prose says each frozen call stops the matching agent for the length of tenter's full check, but the start stays frozen until git ends and the hold is released: for a remote call, up to remoteDeadline"
    fix: "In _lym/landing/summary.md's ## Merge danger prose, replace the sentence with one saying that each frozen call stops the matching agent from the freeze until git has ended and the start is re-recorded and thawed, which for a fetch or push can last up to the remote deadline."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/gitexec.go#runAttempt
    summary: Under the verb, a git ended by a signal reports 128 plus the signal number where it reported -1 before, so fabricengine/destroy.go's Killed classification (ExitCode == -1) differs by whether a start is registered
    fix: "In runAttempt's doc comment, state that under the freeze verb a git ended by a signal returns 128 plus the signal's number, as tenter's verb reports it, and not -1. That status cannot be told apart from git's own exits above 128, so no remap is safe. Leave destroy.go's -1 reading as it is: a deadline kill still sets -1."
  - id: F8
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gitexec/doc.go
    summary: The config listing, the --version probe and remote get-url still spawn git unfrozen against an Aim that names every host git child, and doc.go justifies the exception by 'write nothing', not by the property the freeze guards, that they run no repository program
    fix: "In doc.go's # Tented starts section, replace 'which write nothing' with the reason the exception holds: none of them runs a hook or a program a repository's config names, and a key planted after the listing is still met by the frozen git's check. Do the same in pattern/PATTERN-gitrepo-client-boundary.md's exception sentence. Otherwise wrap the three spawns too."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md
    summary: The Repository programs Rule says a child runs under lym tenter freeze outside a tent while a start is registered, but omits the off-Linux and go-test-binary direct runs that doc.go and gitCommandLine have
    fix: "In the Rule line of ## Repository programs in pattern/PATTERN-gitrepo-client-boundary.md, extend 'outside a tent' to 'outside a tent, on Linux and outside a go test binary'. Leave the PATTERN.md line as it is."
---

The diff does what the Aim asks for at its centre.
`gitexec` runs every git child it starts under `lym tenter freeze` while a registration stands.
The verb's exit 125 maps to a `*FreezeRefusedError`.
The pin moves to tenter main 6fcfd55, past 8d88a7b, f8f7dfc and 2342cfe.
The verb carries both operator conditions:
- the hold timeout, through `holdTimeout` and the watcher's `notInTime` refusal;
- the git-lock refusal, through `lockFileRefusal`.

Checked against tenter at the pin:
- the registration directory rule and the `.json` suffix match `registrationDirectoryPath` and `registerStart`;
- the environment and stdin reach git through `commandIn` and `runFreezeCommand`;
- a group kill reaches git, since the verb sets no new process group;
- a killed verb's closed connection makes the watcher kill the command cgroup and thaw the start;
- a nested hold joins the live episode, without deadlock.

lym's only shipped hook, `post-checkout`, runs plain `git rev-parse` and no `lym`.
`lym`'s main dispatches `tenter` before any root wiring, so starting the verb runs no git.
The agent policy's comments match tenter's `cli/testdata/lym-agent/grants.yaml` at the pin.

### [MEDIUM] EAGAIN start retry lost under the verb

**Location:** internal/gitexec/gitexec.go#runAttempt

**Issue:** `runSpawning` retries only an error that `proc.IsSpawnAgain` accepts.
Under the verb, git's own start happens in tenter.
`runDirectly` answers 126 through `programFailureStatus`, and a matched start answers 125 through `freezeCgroupRefusal`.
So the `# Start retry` promise in doc.go no longer holds while any registration stands.

### [MEDIUM] Freeze hold time counts against the stall bound

**Location:** internal/gitexec/gitexec.go#runAttempt

**Issue:** The stall timer arms at the verb's start.
The packet trace stays empty until git, started after every hold, hears from the remote.
Holds run one matched start at a time, each up to `holdTimeout` plus `requestWait`, plus up to 2 s of paths request or registration judging.
A second stall returns a `*GitError` with `Timeout` set, and `noteHostOutcome` reads that as a network failure of the host.

### [MEDIUM] quarry's delta read runs git unfrozen

**Location:** internal/planglyph/delta.go

**Issue:** The Aim covers every host git child in a worktree with a tented start.
`planglyph.Delta` reaches quarry's own git spawn, with no freeze and no lym overrides.
The writer names this as a bound, but no ruling or added entry accepts it.

### [MEDIUM] Blast radius understated

**Location:** _lym/landing/summary.md

**Issue:** `gitexec` names the changed package, not what breaks.
The summary's own prose says every git call can be refused while a start is registered.
The registration directory is per user, so that reaches every hub on the machine.

### [LOW] Orphaned-start refusal missing from the refusal causes

**Location:** internal/gitexec/freeze.go#FreezeRefusedError

**Issue:** tenter's `judgeByRegistration` refuses a matching start that died unsettled.
The new test's refused row drives exactly that case, or the cgroup refusal where the gate's cgroup is not writable.
None of the four texts that list the causes names it.

### [LOW] Freeze length misdescribed in Merge danger

**Location:** _lym/landing/summary.md

**Issue:** The watcher keeps the start frozen from the first hold until the last release, after git has ended (`hold_linux.go` `hold` and `release`), not only for the check.

### [LOW] Signal exit status differs under the verb

**Location:** internal/gitexec/gitexec.go#runAttempt

**Issue:** tenter's `exitStatusOf` maps a signal to 128+n.
A direct git ended by a signal surfaced as -1 through `exec.ExitError.ExitCode()`.

### [LOW] Unfrozen exceptions justified by the wrong property

**Location:** internal/gitexec/doc.go

**Issue:** The freeze guards against running a planted program, and doc.go gives 'write nothing' as the exceptions' reason.
The summary states the right reason, that none of them writes or runs a program, and the doc does not.

### [NIT] Rule omits two direct-run cases

**Location:** pattern/PATTERN-gitrepo-client-boundary.md

**Issue:** `gitCommandLine` also runs git directly off Linux and in a go test binary, and the Rule names neither case.

## Rejected

- Correctness lens, git exiting 125 under the verb is misread as a refusal: accepted by the lens itself, since no git subcommand lym runs exits 125. Not raised.
- Correctness lens, `FreezeRefusedError.Error` with nil `Args` renders `git :`: cosmetic, and every caller passes args. Not raised.
- Affected-set F2 and F3 and correctness findings 2 and 3 describe the same defects, so each pair is merged into F2 and F7.
  The stall finding is kept at MEDIUM, because a false stall feeds the machine-wide host wait.
