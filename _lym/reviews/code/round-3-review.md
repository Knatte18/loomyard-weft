---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Commit 75d7d0e5fe64a8baa21680e8f267af06d5d68b1d is a new, empty commit in 2d556205..HEAD whose message ends with the trailer line the ruling arbiter-r1-c11ede words, character for character."
---

No new findings. This round is incremental, and the one prior finding is resolved.

## Focus 1: the Pattern-Departure trailer

`git log --format=%H%n%B 2d556205b43667c0de6490fe2092e41adc889d51..HEAD` lists commit `75d7d0e5fe64a8baa21680e8f267af06d5d68b1d`, "pattern: fix F1 — record the accepted departure for the launch script placement".
`git show --stat` of that commit lists no files, so it is an empty commit and amends nothing.
Its message ends with this trailer and then only the closing newline:

`Pattern-Departure: PATTERN-lym-files — launch scripts are a worktree's never-tracked state placed under the per-user lym state directory, not under .lym, because the pane shell sources them outside every tent and a confined session can write its worktree's .lym`

That text matches the trailer quoted in the ruling arbiter-r1-c11ede in `_lym/discussion/decision-record.md` word for word.
The trailer names an entry that exists and forbids the way the code takes: its Durable and ephemeral state rule puts never-tracked worktree state under `.lym`.
The ruling accepts the departure on the reason the trailer gives.

## Focus 2: PATTERN.md and pattern/PATTERN-lym-files.md

The diff leaves `PATTERN.md` untouched.
Its `PATTERN-lym-files` entry line, line 16, is unchanged.
In `pattern/PATTERN-lym-files.md`, the diff adds only the five-line bullet at lines 76–80 under Machine-wide state.
The `Rule:` lines of Durable and ephemeral state (line 7) and Machine-wide state (line 60) are unchanged.

The bullet matches the code:

- It says the scripts sit under `lymdirs.ReedLaunchDirName`, one directory per anchor hash.
  `launchScriptDirFor` in `internal/reedengine/panebin.go` builds `filepath.Join(standalonestate.UserStateDir(), lymdirs.ReedLaunchDirName, standalonestate.Hash8(anchorPath))`, which matches.
- It says a script is replaced atomically by rename.
  `writeLaunchScript` writes to a `CreateTemp` file in the same directory and then calls `os.Rename` onto the script path, which matches.
- It gives the reason for the placement: the pane shell sources the scripts outside any confinement, and a confined session can write its worktree's `.lym`.
  That is the reason the ruling and the trailer give.
