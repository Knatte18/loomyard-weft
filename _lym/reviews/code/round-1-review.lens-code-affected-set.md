```yaml
lens: code-affected-set
outcome: reported
```

The task: the code-affected-set lens on commit f6eab64e3, checking what the diff's changes force outside the lines it touches.

**Set per change**

1. **`apiErrorRetryPrompt` const becomes the `apiErrorRetryPrompts` slice, adding "Send a message to try again".**
   - Readers: only `holdsOnlyAPIErrorPrompt` (session.go:417). Covered.
   - Docs: the `IdleSession` doc (session.go:96) and the `InputBoxText` doc (session.go:125-127) say "the prompt Claude Code leaves/puts there after an API error". That reads as one prompt in either wording, so it is still correct. Covered.
   - Package doc: claudeengine/doc.go mentions only `isApiErrorMessage` (doc.go:482) and states no wording. Not affected.
   - Stencils, docs/ and other Go code: a repository-wide search outside `_lym`, `.lym`, `.scratch` and `.git` for either wording, "retry prompt" and "prompt Claude Code leaves/puts" found nothing beyond the two diff files. Covered.
   - PATTERN-code-conventions (named constants): the literal is declared once as a named package var, since Go has no const slice, and is referenced from one place. No violation.
   - PATTERN-shuttle-provider-seam: the provider wording stays under `internal/shuttleengine/claudeengine`. Covered.

2. **`holdsOnlyAPIErrorPrompt` behaviour widens to either wording; its signature is unchanged.**
   - Direct callers: `IdleSession` (session.go:109) and `InputBoxText` (session.go:135). Both take the widened behaviour with no edit needed.
   - `StrayInput` (session.go:156) goes through `InputBoxText`: a box holding the newer wording now reads empty, so it is no candidate, the same as the older wording.
   - Callers in `shuttleengine`, all through the interface with no wording dependency, so both wordings behave the same:
     - `readBox` → `judgeReadiness`, the "input box holds a draft" refusal (readiness.go:116, 164-165).
     - `boxCapture` (readiness.go:88, 95).
     - `readInputBox` → `clearUnlandedText` (send.go:964, 929-947).
     - `boxHoldsSentText` (run.go:1832).
     - The `IdleSession` users at send.go:293 and 1030, session.go:398 and 412, replyhold.go:67 and readiness.go:204.
   - Revive path: `tenderengine.reviveSession` → `SendConditioned` (resume.go:573) reaches the same readiness and send code. Covered.
   - Tests: the new rows in `TestIdleSession` (session_test.go:66-70) and `TestInputBoxText` (session_test.go:247) cover the wording. Covered.

3. **Doc comment edits on `apiErrorRetryPrompts` and `holdsOnlyAPIErrorPrompt`.** They match the code, and no other doc restates them. Covered.

**Rubric items**
- Stencil wording: no stencil is changed or affected.
- The repository's own rules: no violation found.
- Declared PATTERN changes landed: the directive declares none, and the diff touches no `PATTERN.md`.
- Commit messages and departures: there is no `Pattern-Departure:` trailer. The `Root-Cause:` trailer names the matcher defect the diff removes (session.go:417), which agrees with the decision record's Cause.

**Findings**

None.

**Tool calls**
1. A repository-wide grep for the two wordings and phrases describing the prompt, plus the API-error lines of claudeengine/doc.go. My context held only the in-package callers and the focus file's claim, not my own search of docs, stencils and the package doc.

I created no throwaway repositories.
