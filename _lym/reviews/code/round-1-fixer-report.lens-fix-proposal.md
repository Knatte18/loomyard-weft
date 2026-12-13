```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as written (F4, F5, F9's "queued returns nil" part).

**Findings**

1. **MEDIUM**: `case queued:` in `confirmPasted` (`internal/shuttleengine/send.go`, F9).
   - **Summary:** the new case goes further than F9's proposal. It also withholds the Enter from a box holding exactly the sent text, and the doc comment still says that Enter is sent.
   - **Evidence:** `case queued:` sits above `case box == normalized || paster.OwnPastePlaceholder(...)`. The unchanged doc says "A box holding exactly the sent text, or the provider's placeholder for it, means the Enter did not take: an Enter is sent". The proposal skipped only the `ErrSentTextInDraft` and `ErrForeignBoxText` cases.
   - **Concrete case:** an earlier or operator-queued `/compact` shows its hint, since only the command name is matched. The new paste's Enter does not take, and a turn start with no instruction appears, so `queued` is true. No Enter is sent, the window closes and the send returns nil. The text stays in the box and no pending record is written.
   - **Counterpoint:** withholding the Enter is defensible when the operator recalls the queued message with up-arrow. Either way the doc and the F9 disposition should say the Enter is skipped, or the Enter case should move above `case queued:`.

2. **LOW**: F9 as proposed, `if submitted || queued { return nil }` and the skipped foreign-text error.
   - **Summary:** an operator can recall a queued command and then edit or delete it. The send now reports success for a command that never runs, where it used to fail with `ErrForeignBoxText`.
   - **Evidence:** the incident capture's box reads "Press up to edit queued messages", and `queued` is never re-read once set.
   - **Weight:** this needs operator action within the submit window, and it sits inside the trade-off the F2 decision already covers (confirming before the command runs). I would not change code for it.

**F4 and F5:** no findings. The F4 bullet matches the save condition in `pasteVerified` (`ErrSentTextInDraft`, `ErrSubmissionNotLanded`, `ErrCommandTakenAsPrompt`, and not recordless) and the two readings in `retryLanded`. The F5 wording holds against the same code.

**Tool calls:** one `grep` of `savePendingSend` with its surrounding lines, because my context did not show where `pasteVerified` saves the record. I created no throwaway repositories.
