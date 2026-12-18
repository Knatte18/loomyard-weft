```yaml
lens: fix-proposal
outcome: reported
```

One finding. Task: challenge the F1 proposal (the "in interactive mode, where the operator approves" wording) through the fix-proposal lens.

**[LOW] "In interactive mode" narrows the notice to one mode, but the code posts it in every mode except parent.**
- Changed text:
  - `internal/loomcli/raddleverbs.go:285`: "In interactive mode, where the operator approves, it also posts the parent orch…"
  - `internal/loomcli/raddleverbs.go:301`: "posted its waiting notice in interactive mode, where the operator approves".
  - `docs/overview.md:1530`: "posts its waiting notice only in interactive mode, where the operator approves".
- Evidence:
  - `raddleverbs.go:135` sets `needsNotice` when `stored.Mode != loomengine.RaddleModeParent && stored.NoticeSession < stored.Session`.
  - `internal/loomengine/raddletable.go:33-38` defines three modes: `auto`, `interactive` and `parent`.
  - Under that condition, auto mode also posts the notice. The verb's own doc comment at `raddleverbs.go:108-109` says "In parent mode it posts nothing", and line 164 says "outside parent mode, which posts none".
  - The proposed wording is therefore wrong for auto mode. A reader would take "only in interactive mode" to mean auto mode posts nothing.
- Why it matters: the review's own Issue text said "when the session's mode is not parent mode", but its `fix` narrowed that to interactive.
- Narrower reading: if auto mode can never reach `raddle-propose` with a notice owed, the wording holds. I did not establish that. `raddletable.go:56` shows a default to auto, and the auto-mode agent does run the verb to pass its gate.
- Better phrasing: "Outside parent mode, where the operator approves, it also posts…", or name the condition as "when the parent does not approve".

Tool calls made (3 of 6):
1. `grep` for mode names in `raddleverbs.go` and `internal/loomengine`: my context did not show the code's mode vocabulary.
2. `Read` of `raddleverbs.go:56-135`: my context held only lines 270-320, so I needed the notice condition.
3. `grep` for the `RaddleMode` constants: to confirm that an auto mode exists.

I created no throwaway repositories.
