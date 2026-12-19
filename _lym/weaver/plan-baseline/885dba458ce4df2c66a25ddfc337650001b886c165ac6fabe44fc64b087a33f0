# Card 15 — creelengine-mail-rules

**Create:**
- `internal/creelengine/mailrules.go`
- `plan:internal/creelengine#checkHoldRequest` -> `func checkHoldRequest(sender Sender, target string) error`
- `plan:internal/creelengine#refuseUnhookedInterrupt` -> `func refuseUnhookedInterrupt(target string, creelHooks bool) error`
- `plan:internal/creelengine#interruptRefusalError` -> `func interruptRefusalError(target string, refusal *interruptRefusal, cause error) error`
- `plan:internal/creelengine#TestMailRules` -> `func TestMailRules(t *testing.T)`

**Move:**
- `internal/creelengine#validateBody`
- `internal/creelengine#LineFits`
- `internal/creelengine#widestLine`
- `internal/creelengine#validateBodyPresent`
- `internal/creelengine#lineOverBudget`
- `internal/creelengine#validateLine`

**Edit:**
- `internal/creelengine#Store.Hold`
- `internal/creelengine#Store.interruptBeforePost`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/creelengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move the validation inside the mail verb bodies of `internal/creelengine/verbs.go` into pure functions in a new file, per D1 to D3, and shrink the ratcheted `verbs.go`.

`internal/creelengine/mailrules.go` opens with a comment naming what it holds: the mail verbs' pure checks.

- Fold: the body and line checks `validateBody`, `LineFits`, `widestLine`, `validateBodyPresent`, `lineOverBudget` and `validateLine` are already pure, so they move there whole and unchanged, with their doc comments; their rows join `TestMailRules`.
  `LineFits` stays exported with its signature, so `internal/slackcli` and other importers need no edit.
- Move: `checkHoldRequest` is `Store.Hold`'s judgement after its target read (`verbs.go:1257-1262`):
  a sender that is not privileged and is not the target refuses with the text `creel: %s may not hold another strand; send it mail with ` followed by the backticked `lym creel post`;
  an orch target held by a sender that is no program refuses with `creel: only a program may hold an orch strand, and %s is not one; send %s mail with ` followed by the backticked `lym creel post`, `, or cycle the orch with `, the backticked `lym orch distill`, ` or ` and the backticked `lym orch refresh`, as `Store.Hold` returns them today.
  `Store.Hold` keeps its other-hub check and its duration check (`verbs.go:1250-1252`) ahead of the target read, as today, since a bad duration aimed at an unknown receiver answers the duration refusal; it then reads the target and calls `checkHoldRequest` (D2).
- Move: `refuseUnhookedInterrupt` is `interruptBeforePost`'s refusal of a target with no creel hook delivery, with today's words `creel: %s runs no creel hook delivery, so post --interrupt cannot hand it the post; way forward: lym creel inject --interrupt %s <text>, which stops the turn and types the text, or a post without --interrupt, which the receiver gets by its typed notice or reminder`, and nil for a hooked target.
  `interruptRefusalError` is its wording of an interrupt refusal by kind (`verbs.go:160-166`): a hold, a lifted pause and any other kind each get today's words and way forward, the hold and the default wrapping the cause.
  `interruptBeforePost` keeps its target read, its may-act check and its interrupt in the same order and calls the two rules where it decides today.
- `Store.post`'s routing among the machine, the other hub and this hub is a dispatch with no refusal of its own; it stays inline, and `TestStore_Mail` keeps one case per route.

`cmd/lym/filelength_test.go`'s `fileLengthRatchet` entry for `internal/creelengine/verbs.go` is lowered to the file's new `wc -l`, or removed once the file is at or under the 1000-line cap, in this card (PATTERN-file-length).
The new file holds no wait, so it joins no `unboundedWaitFiles` list.

`TestMailRules` is a tier0 table test in the new internal test file `internal/creelengine/mailrules_test.go`, with literal bodies, senders and targets and each refusal's whole text:
an empty and a blank body, a body over `maxBodyBytes`, a line over the hook budget, a fitting line;
a task session holding another strand, a task session holding itself, a privileged sender holding another strand, an orch strand and an EXTERNAL sender each holding an orch and refused with the orch refusal's text, a program holding an orch;
an unhooked and a hooked interrupt target; and an interrupt refusal of each kind.
It adds about 0.1 seconds to one tier0 run.
It holds the wording cases of `TestStore_Mail` and `TestStore_InjectAndHold` that card 17 cuts.

**ImpactSummary:** Pure helpers move between two files of one package, and `Store.Hold` and `Store.interruptBeforePost` call new checks with today's words; exported `LineFits` keeps its name and signature, and one ratchet entry follows `verbs.go`'s new count.
