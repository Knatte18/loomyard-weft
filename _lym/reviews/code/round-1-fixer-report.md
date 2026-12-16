---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed removal is made, but it rested on orchClient refusing a process outside the orch's pane, which it does not: it checks the strand name's form, and the removed log call was the prompt path's only daemon call, where creel places the caller. promptHook now also refuses a process whose pane is not the claimed strand's."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## What changed

- **F1, F4, F7** (`40432a8a9`):
  `isBareSlashCommand` accepts only a name of ASCII letters, digits, `-`, `_` and `:`.
  `injectLine` trims before that check.
  A blank text inject is refused.
  Both text checks are now `checkInjectText` in `reminder.go`, since the added lines put `verbs.go` past its length ratchet, and the ratchet entry is lowered to 1397.
  `doc.go` and `_lym/landing/summary.md` state the bound.
- **F2** (`c6e593ad8`): `CreelTrustSentence` says how to weigh an inject line and that `EXTERNAL` is no lym program.
- **F3, F6, F8** (`7c41dfa1e`):
  the hook's inject match, its log read and `TypesInject` are removed, the journal test is renamed for what remains, and the overview names the exception.
- **F5** (`e6b860117`): the smoke test awaits the whole echoed line.
- **Self-check** (`1a192b076`, `4106dde5f`):
  the hook's own pane check, and the command-name characters in the inject help and the overview.

### Unverified facts the findings named

- F1: whether a provider hands an unknown slash word to the model is still unverified.
  Nothing in the code read establishes it, and `doc.go` states that a made-up name is typed unprefixed.
- F3: `internal/creelengine/doc.go` says an older daemon exits at its binary check.
  Until then it types raw text, which the hook would now read as the operator's and set the presence to `terminal`.
- F5: the pane shows the line unwrapped, and the test failed with the sender dropped.

### Red checks

- `TestScheduler_Injects/TextIsTypedUnderItsSenderAndABareSlashCommandAsItIs`: with the name check permissive and the trim removed, the typed lines differed from the wanted ones.
- `TestStore_InjectAndHold/Inject_RefusesControlCharactersAndBadTTL`: with the blank check disabled, `got no error; want one containing ["inject text is empty"]`.
- `TestSmokeCreelFakeProviderPane`, tier 2: with the sender dropped from `injectLine`, it failed; the pane showed `inject #2 from : creel-injected-line`.
- `TestHook/PromptFromOutsideTheOrchsPaneIsRefused`: with the pane check disabled, `run = exit 0, ok true` and `presence = "terminal"; want "slack"`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM (the prompt hook lost its pane check): fixed.
  `callerPane` is used rather than `paneRefusal`, which lets another orch's pane and a process in no pane pass.
- fix-proposal, LOW (help and overview say every argument-less slash command is typed bare): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
