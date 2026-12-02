---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Proposed expected row output named four template paths for the null `warp_exclude` row; a null list holds none, so all five template paths are appended, and the row says so."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

F4 is a `decision`-class finding held by the parent and is left out.

## Changes

- F1, F7, F10, F11 (commit `agentconfig: fix F1, F7, F10, F11`, then `fix F11` again after the self-check):
  - `agentconfig.ProjectSkillsDir` declares the folder once.
    `heddleengine.BoardPolicySkillFile`, `claudeengine`'s skill listing and `codexengine`'s resolver build their paths from it.
    Both `projectClaudeDirName` constants are deleted, and `usersetup_test.go` derives its fixture folder from the constant.
  - `codexengine.projectSkillPath` walks from the anchor up to and including the first directory holding a `.git` entry.
    `TestSkillPath_ProjectSkillAboveTheAnchor` pins a hit above the anchor and a miss above the repository root.
    Red-check: with the `.git` stop replaced by an unconditional return, it failed (`skillPath(inside) = ""`).
  - F10: the redundant `ly:board-policy` row of `TestSkillPath` is deleted.
  - F11: `RenameBoardPolicySkill` matches the retired name only as a whole name, with no word character before and none of a letter, a digit or `-` after.
    `TestRenameBoardPolicySkill` gains rows for `ly:board-policy-extra`, `xly:board-policy` and a name at end of file.
    Red-check: with the boundary pattern replaced by `(.?)`, the `LongerNameWithTheRetiredPrefix` row failed;
    with `\b` removed, the `LongerNameEndingWithTheRetiredName` row failed (`[xboard-policy]`).
- F2 (two commits): `resolveSessionScope` turns `board-policy` off when the session does not preload it.
  `TestSessionScope_WrittenSettingsPerRole` rows now preload `board-policy` for the orch and board session, and expect the override for the opened and darn sessions.
  The `claude` template comment and `docs/overview.md` name the override.
  Red-check: with the new branch disabled, the `DarnWriter` and `OpenedSessionWithoutSkills` rows failed.
  Unverified, as the review states: that Claude Code itself honours `skillOverrides` for a project skill; lym's own skill listing does honour it.
- F3, F5: `AddTemplateExcludePaths` sets the rewritten node's tag to `!!str` and its style to plain.
  `TestAddTemplateExcludePaths` gains the `OwnListIsNull` row, and the `OwnListLacksPaths` row now holds a header comment, other keys and a trailing comment, with the exact output bytes pinned.
  Red-check: with the tag line removed, `OwnListIsNull` failed (`warp_exclude: !!null ...`).
  The F5 row passed first time; it is a byte-for-byte pin of the keys and comments, and it was not red-checked separately.
- F6: `reedengine.RenameBoardPolicySkill` wraps the agentconfig rename for the base file, then flags each worktree's own `reed.yaml` that still names the retired skill.
  `configreg` registers it for reed with `RunsWithoutFile` set.
  New `reedengine/reinterpret_test.go` covers it.
  Red-check: with the flagging condition made unsatisfiable, `RetiredNameInWorktreeFile` failed (`flagged = []`).
- F8: `pattern/PATTERN-lym-files.md` names heddle's file targets as the source of the rendered files.
- F9: `_lym/landing/summary.md` blast radius is `hub`; `lym loom validate-description` answers `ok: true`.
  The file lies under `_lym`, so it is not in a repository commit of this worktree.

Gate repair: the comment gate found eight comments that wrapped mid-sentence or ran to 120 characters.
They sit in `agentconfig/reinterpret.go`, `reedengine/reinterpret_test.go`, `claudeengine/scope.go`, `codexengine/doc.go`, `codexengine/skillload.go` and `codexengine/skillload_test.go`.
Each is now one sentence per line and under 120 characters, with no change to code.

Gate: `lym gate test` over `agentconfig`, `fabricengine`, `reedengine`, `configreg`, `heddleengine`, `codexengine` and `claudeengine` ended with 0 failed.

## Disputed

None.

## Deferred

None.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: LOW, the scope docs did not name the `board-policy` override. Fixed as proposed (`template.yaml`, `docs/overview.md`).
  The `doc.go` note on `skillOverrides` is left as it is: lym's own listing honours the override, and the review's unverified point stays unverified.
- fix-proposal: LOW, a worktree created after the one-shot walk is not flagged for F6. No change: inherent to a one-shot reinterpretation.
- fix-proposal: LOW, F11 did not check the character before the name. Fixed with a `\b` guard.
- fix-proposal: LOW, F7's walk reaches the filesystem root when no `.git` exists above the anchor. No change: the Codex engine holds no repository root, and a worktree anchor carries `.git`.
- fix-affected-set: LOW, `internal/fabricengine/template.yaml:3` repeats the skill path as a literal. No change: YAML data cannot import a Go constant, and the `AddTemplateExcludePaths` rows pin the literal.

## Rulings

None reached me this round.
