---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/stopclass/actions.go#ActionSetAutonomy
    summary: "The settlement row that keeps beam.autonomy for the operator says only \"set\", while removing the key is now one of the toggle's three values and can change the level in force."
    fix: "In internal/stopclass/actions.go, change the text of the ActionSetAutonomy row to open with \"set or unset %s in a worktree's beam.yaml\" and leave the rest of the text, its keys and its verdicts as they are; the ActionSetActionScript row already uses \"set or unset\". Change the comment on the ActionSetAutonomy constant to \"is setting or unsetting the autonomy key\". Change the set-autonomy row of the rendered table in docs/overview.md the same way, since TestOverviewAutonomyTable_MatchesTheRenderer in internal/beamcli compares the two."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/autonomyset.go#InheritAutonomy
    summary: "When the beam sets no level and the level above does not read, InheritAutonomy still runs the unset, which must fail, and its error advises running that same failing command instead of naming the cause."
    fix: "In InheritAutonomy, keep the refusal of the first ReadAutonomyState call: declare `var refusal error` inside the closure and assign `state, refusal = ReadAutonomyState(...)`, so the outer state is not shadowed. After OwnSettingFile returns with a nil error, add a branch for file == \"\" ahead of the write. It returns refusal when that is non-nil, since the refusal names the file at fault and its way forward. Otherwise it returns an error that the worktree sets no autonomyKeyName() of its own and the level above it does not read, with the way forward to fix the cause the lym log of location.AnchorPath() names, then click again. Add no test: the case is narrow and not critical."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/testkit/tmuxrec/testdata/session-not-started.json:867
    summary: "The new recording holds a failed cap-memory answer where the old one held the scope's cgroup, so replays of this scenario now take the uncapped-pane path, which the toggle change does not cause."
    fix: "Record this one scenario again: lym gate test --tier 2 --host local ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux/session-not-started -tmuxrec.write <dir>, with <dir> an absolute path to an existing directory under .scratch, and copy the written session-not-started.json over the one in testdata once its cap-memory call holds an \"out\" and no \"err\". If the cap keeps failing on this machine, replace the \"err\" line of that call with the answer the file held before: \"out\": \"/user.slice/user-{uid}.slice/user@{uid}.service/app.slice/lym-pane-{pid:4}.scope\". Unverified: whether the cap succeeds on a new run."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/cli.go:750
    summary: "The help of lym beam create says what a new beam starts with but leaves out that it now starts with no beam.autonomy of its own."
    fix: "In the Long text of createCmd in internal/beamcli/cli.go, after \"A new beam starts with beam.pull_request off, whatever its parent sets.\", add: \"It starts with no beam.autonomy of its own, so it inherits the level above it.\""
---

The diff makes every change the board entry asks for, and no finding blocks it.
I judged it by reading the code and its tests; I ran no test and did not click the toggle on a live tmux bar.

### [LOW] The operator's settlement row does not cover removing the level

**Location:** `internal/stopclass/actions.go`, the `ActionSetAutonomy` row, rendered at `docs/overview.md:3244`

**Issue:** The entry says only the operator sets the level.
No code guard refuses an agent either write: the row is enforced by the orch's role text alone.
Its text names only setting `beam.autonomy`, while `set-other-key` gives the orch every other per-worktree key.
An orch could read `lym config beam --unset autonomy` as its own step, and in a beam that now switches the level to the parent's.
The gap in the wording is older than this diff, but the diff makes the removal a value of the toggle.

### [LOW] Inherit gives a wrong way forward when the level above does not read

**Location:** `internal/hubgeom/autonomyset.go`, `InheritAutonomy`

**Issue:** With an invalid value above a beam that sets none, `From` is empty, so `Inherited()` is false, and `OwnSettingFile` returns an empty path.
The code goes on to `config beam --unset autonomy`.
`configengine.Unset` refuses that, because the file or the key is absent.
The bar then advises the command that just failed and never names the unreadable level.
The reach is narrow: the bar draws no toggle for an unread level, so it takes a click before the bar refreshes, or a hand-run verb.

### [LOW] A re-recorded scenario now holds a failed memory cap

**Location:** `internal/testkit/tmuxrec/testdata/session-not-started.json:867`

**Issue:** The commit records the scenarios again for the new format string.
In this one the `cap-memory` answer also went from a cgroup to "the scope lym-pane-{pid:4}.scope is inactive, so process {pid:4} never joined it".
The other two recordings kept the successful answer, and the commit message does not mention the difference.

### [NIT] The help of `lym beam create` leaves out the inherited level

**Location:** `internal/beamcli/cli.go:750`

**Issue:** The help names `beam.pull_request` as what a new beam starts with.
The package doc and the overview now also say that it starts with no `beam.autonomy`.

## Focus verdicts

- **Inherit and the state read back:** not a defect. A level in the local file is refused before the write, and a beam's board entry is never read for the key. After the unset, the read can only find a place above, or fail as an error.
- **`From` and `Inherited()`:** right for every source. An empty name and the template both answer the prime, and an unread level answers an empty `From`.
- **A removed level staying absent:** a hub's worktree files are sparse, so writes and reconciles fill in no template value.
- **New beams:** the one production path that marks a beam runs `writeNewBeamSettings` first. The local file is untracked, so it does not fork, and a level set in the tracked file before the first mark is dropped.
- **Callers of `SetAutonomy`:** the prime never reads as inherited, so the hub view's switch still writes nothing for the level it already has.
- **Only the operator:** the same absence of a code guard holds for setting and removing. F1 covers the rule text.
- **The bar:** the next value and the label are right in each state, an older binary's state line included. The click is dispatched on the named range, so the two brackets change nothing there. The line's expansion was read, not run.
- **Texts:** they match the code, apart from F1 and F4.
- **Tests:** they cover the refusals for the prime and the local file, and the source of the level. The wording of the message after a click has no test, and it needs none: it is output only people read.

## Rejected

- `writeNewBeamSettings` keeps a forked tracked level when the pair's local file also holds the key (lens code-correctness): the function's comment states that such a key is left, and it takes a hand write to the local file during the automatic steps before the first mark.
