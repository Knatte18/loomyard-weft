```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

**MEDIUM: the two new permission-based rows in `TestGoDriver_Settle` (`internal/sheddriver/drive_test.go`; F2/F3, `onJudge` with `permkit.Chmod`) have no platform or root skip.**
- The review proposed `permkit.Chmod` and left unverified whether a tier0 file admits it. The fix adopted it without the guard that tier0 users of it carry. `internal/battencli/cleanup_test.go:308,313,642,647` skips on `runtime.GOOS == "windows"` and `os.Geteuid() == 0`, and `permkit_test.go:17` skips on Windows.
- As root, both chmods are ineffective. The hand-over record appends and the records read, so both rows hand over (`release`, `spawn:`) and fail their `wantCalls`.
- On Windows, mode `0` only sets read-only, so the "settle records cannot be read" row reads fine. It then fails at the append, and report 2 says "recording the hand-over" instead of "the arbiter refused the stop".

**LOW: the `handOverOnNewerBoardCopy` doc comment (F1) overstates when it holds.**
- "On such a refusal it holds any pause before it reads the on-disk build" is not true with an unwired seam: the code returns at `seam == nil` before `holdPause`.
- The sentence saying the unwired case is false comes later and does not retract the hold.

No breaking case found for the other proposals:
- **F1 move:** a refusal that will hand back anyway (running build, unreadable or already-recorded settle records) now waits out a pause first. `handOver` likewise holds before it reads and may then hand back.
- **F4 and F5:** both texts match the code.
- **F6:** the row now also depends on the worktree snapshot being read before the render. Its comment says so, and the red check showed it fails when the read moves into `NewCall`.
- **F7:** `shed` satisfies the one-word rule (`internal/summaryparser/description.go:61`).

Tool calls:
1. Grep for "Blast radius": my context lacked the definition of the line's allowed value.
2. Grep for `permkit.Chmod` users and their platform and root guards: my context held only `permkit.go`, not how callers guard it.
