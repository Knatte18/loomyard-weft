---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-lym-files.md:72
    summary: The Machine-wide state paragraph says no grant reaches the per-user lym state directory, but a confinement policy can grant it; only a write grant reaching a guarded path refuses the session's start.
    fix: "In pattern/PATTERN-lym-files.md line 72, replace the clause after the colon, now reading \"a confined session is granted its worktree's `.lym`, and no grant reaches the per-user lym state directory.\", with \"a confined session is granted its worktree's `.lym`, and its start is refused when a write grant reaches such a directory.\" Leave line 71 as it stands."
    origin: handler
  - id: F2
    severity: LOW
    class: consistency
    location: pattern/PATTERN-lym-files.md:84
    summary: The general bullet reads as a description of one unnamed directory and does not name the code a new such directory must join, while the guard and the teardown exist in the code for the reed launch directory alone.
    fix: "In pattern/PATTERN-lym-files.md, rewrite the bullet at lines 84-87 to read as an obligation on each such directory and name where it is met. Line 84: \"- Each directory of a worktree's state a confined session must not reach holds one directory per anchor.\" Keep line 85. Lines 86-87: \"Its path is added to `shuttleengine`'s guarded paths, which a confined session's start refuses a write grant to,\" then \"and the worktree's teardown in `pairteardown` and reed's `Down` delete its anchor's directory.\" Verify each name against internal/shuttleengine/tenter.go#guardedPaths, internal/pairteardown/reedsession.go#removeGoneLaunchScripts and internal/reedengine/lifecycle.go:973 before writing it."
    origin: handler
  - id: F3
    severity: LOW
    class: consistency
    location: pattern/PATTERN-lym-files.md:12
    summary: "The new sentence \"The last two bullets below name the exceptions.\" points at the exceptions by position and count, so a bullet appended to the section makes it wrong with nothing to catch it."
    fix: "In pattern/PATTERN-lym-files.md, delete line 12 and end line 11 with \", bar the exceptions the Rule names, each in a bullet below.\" in place of its final period, so line 11 reads \"Every never-tracked file lives under `.lym`, at the mirrored subpath of the `_lym` content it relates to, bar the exceptions the Rule names, each in a bullet below.\""
    origin: handler
---

The diff changes docs only: the `PATTERN-lym-files` entry line in `PATTERN.md` and the background file `pattern/PATTERN-lym-files.md`, in commit 244b85d20.
It answers the Goal: the entry line, the Durable and ephemeral state rule and the Machine-wide state rule now admit a worktree's state a confined session must not reach, and the reed launch bullet no longer frames its placement as a departure.
The entry line and the background's summary line are identical word for word.

### [MEDIUM] The Machine-wide state paragraph overstates what confinement grants

**Location:** pattern/PATTERN-lym-files.md:72

**Issue:** The new sentence says no grant reaches the per-user lym state directory.
The code does not hold that: `internal/shuttleengine/tenter.go` `guardedPaths` adds only `filepath.Join(userStateDir, lymdirs.ReedLaunchDirName)` (line 295), and `checkSessionStart` refuses the start only when the check reports that path writable.
A policy may grant the per-user state directory; commit 282bc4fe3's own check-by-hand step names such a machine and expects the start to be refused naming `reed-launch`.
The paragraph therefore gives the wrong reason the placement is safe, and it disagrees with the general bullet at line 86, which states the guard correctly.

### [LOW] The general bullet does not read as an obligation on each such directory

**Location:** pattern/PATTERN-lym-files.md:84

**Issue:** "A directory of a worktree's state holds one directory per anchor" describes one unnamed directory, and its guard and teardown claims are worded as facts.
In the code each holds only for reed's directory: `guardedPaths` names `lymdirs.ReedLaunchDirName` by constant, and teardown deletes through `reedengine.RemoveLaunchScriptDir`, called from `pairteardown`'s `removeGoneLaunchScripts` and reed's `Down`.
A second directory of this kind gets none of it unless its writer adds it, and the bullet names neither place to add it.
This settles the round's first focus question: the bullet describes what the code does for reed's directory only, so it holds as a rule only when written as one.

### [LOW] The exceptions sentence points by position and count

**Location:** pattern/PATTERN-lym-files.md:12

**Issue:** The sentence is correct today: the last two bullets of the section are the heddle and `.heddle` bullet and the new confined-out bullet, matching the Rule line's two exceptions.
It pins a count and a position, so any bullet appended below them falsifies it silently.
Referring to the Rule line instead names the exceptions where they are stated once.

## Rejected

- lens:code-scope F1 (LOW, scope, the general bullet's layout obligations are unrequested): admitting the state needs the conditions that make it safe, the guard above all, and the Goal asks to amend the rule so it covers the reed placement, whose layout this is; the bullet's wording is taken up in F2 instead.

## Focus departures

None. The focus entries were settled as follows.
The general bullet describes reed's directory only (F2).
The Rule line, the exceptions sentence and the new bullet agree, and "only `lymdirs` names either" still refers to `_lym` and `.lym` and reads right; the sentence's positional form is F3.
The entry line and the summary line are identical, and the Machine-wide Rule line agrees with both.
The departure is dropped in the docs only: the trailer stays in commit 282bc4fe3's history, the change description records that, and `internal/lymdirs/doc.go` and `dirs.go` call the placement neither an exception nor a departure.
The new sentences carry no em-dash asides; "user state dir" in the entry and Rule lines and "per-user lym state directory" in the body follow the file's existing usage.
