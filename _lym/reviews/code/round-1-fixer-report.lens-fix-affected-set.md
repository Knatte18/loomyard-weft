```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-shaped finding.

Findings left unchecked: none. F6, F5, and F3/F7/F8 were re-searched. F1, F2 and F4 were checked against code already in context, with no separate search.

1. **MEDIUM**: the F6 wording, "closes the open stop after the step unless the step refused the attempt".
   - **Where:** `internal/sheddriver/drive.go` comment above `if attempt == ""` in `run`, `internal/sheddriver/doc.go` § Stops and halts, and `_lym/landing/summary.md` line 13.
   - **Problem:** a refused attempt is not the only case that leaves the stop open. A step that fails to run, or whose envelope does not decode, also leaves it open.
   - **Evidence:** both paths `return d.handBackFailure(...)` before `if attempt != "" && !attemptRefused { d.closeStop() }`. The new row "a step that fails to run" asserts that the hand-back keeps the judged identity, which holds only because the stop was never closed.
   - **Possible wording:** "closes the open stop only after a step that returned an envelope and did not refuse the attempt".

2. **LOW**: the F3 reword reached only one of the two places that describe the fallback.
   - **Where:** `internal/sheddriver/doc.go` § Stops and halts, "and a new one only when no settle record names it."
   - **Problem:** `openFoundStop`'s doc now says that with the settle records unreadable too, a new identity is taken when the stop is tracked or handed back. That can happen even though a record names the stop, and the `doc.go` "only when" leaves this case out.
   - **Evidence:** `stopidentity.go` lines 161-165, and the new `TestGoDriver_BrokenHaltStores` row with both stores unreadable.

Outside the change set, so not a finding: if a step handed an attempt fails to run and the status is also unreadable, `handBackFailure` still hands back an empty stop. That is the symptom F1 fixed on the refusal path only.

Tool calls (all searches, because my context held no repository-wide results):
1. grep for the attempt-closing and refusal wording in `internal/sheddriver`, `pattern`, `contracts` and `summary.md`, to find F6 twins.
2. grep for the unreadable-record wording, which failed with exit 2 because a listed directory does not exist.
3. grep for the "identity and class" and "judged stop" wording, to find F5 twins.
4. The second grep again without the missing directory, to find F3, F7 and F8 twins.
