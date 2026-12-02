```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on a concrete input, including boundary values and failures.

**Per function or branch: the case run, and whether it is correct**

- `beamsetting.ReadAccount`: ran `auto`, `default`, `A`, `Z`, `1`, `26`, `27`, `0`, `-1`, `02`, `+1` (the round trip through `strconv.Itoa` rejects it), `a`, `AB` and `""`. Correct.
- `AccountLetter`, `AccountLetterPosition`, `AccountLetters`: ran positions 0, 1, 26 and 27, and the letters `A`, `Z`, `""` and `ab`. Correct.
- `dobbyengine.checkTaskSetting` (account branch):
  - The YAML int `2` becomes the text `"2"`, which comes back as `"B"`. The legacy form is lost here; see F1.
  - `0`, `bool`, `"03"` and `27` are refused. Correct.
- `boardengine.CheckAccount`: ran `""`, `auto`, `default`, `B`, `26`, `27`, `b` and `02`. Correct.
- `boardcli.accountText` and `checkAccountValue`:
  - `""` passes.
  - `2.0` becomes `"2"`.
  - On another machine, `requireRegistered` is false and the listed check still runs.
  - An error from `EntryOwnedElsewhere` propagates.
  - Correct.
- `letterMap.readChoice`:
  - `auto` and `default` read as auto.
  - `"2"` with the list `[A]` gives B on number 2, with no listed check. Correct here, but the form is lost once it is stored; see F1.
  - `"B"` with the list `[A]` is refused.
  - `"27"` and `"x"` are refused.
- `newLetterMap`, `number`, `isListed`, `hubLetters`, `lettersOf`, `hubCandidates`:
  - With no list, accounts 1 and 2, and the map `{A:2}`: the hub letters are A and B, letter A goes to number 2, and number 1 has no letter. Correct.
  - With the list `[C, A]`, the letters sort to A, C. Correct.
- `checkAccountLetterKeys`: ran `[A, A]`, `[a]`, `{B: 0}` and `{b: 1}`. All refused. Correct.
- `refuseWorktreeAccountLetters`:
  - A worktree file with `account_letters: [A]` is refused.
  - A worktree file with `account_letters: []` passes, and it wipes out the hub's list; see F2.
  - With no Board directory it passes.
- `accountRow.usable` and `number`: ran a legacy `default` row, a row with no letter, `{B, B, 2}`, and `{auto, A, 1}`. Correct.
- `decideRow`, held task row at launch: a row `{B, B, 2}` written from the legacy setting `2`, with the hub list `[A]`, is refused at the next launch; see F1.
- `resolveSetting`:
  - auto with a held auto row whose letter is listed, maps to the held number, and is registered: keeps the row. Correct.
  - auto whose held letter has been re-mapped: takes a new pick. Correct.
  - A letter on an unregistered number: refused. Correct.
- `pickRow`:
  - With the list `[B]` and accounts 1 and 2, the candidate is 2 under letter B. Correct.
  - With no candidate, it refuses naming the way forward. Correct.
- `checkLogin`, `unregisteredRefusal`, `CheckAccountValue`: format verbs and arguments counted; they match. Correct.
- `ResolveAccount`:
  - A letter on an unregistered number resolves with no error, as its doc says.
  - auto with no logged-in candidate is refused.
  - Correct.
- `HubLetters`: listed returns sorted with no registry read; with no list, the registered letters. Correct.
- `resolveLaunchAccount` and `unboundAccount`:
  - No worktree, accounts 1 and 2, only 2 logged in: launches on 2. Correct.
  - Empty registry: refused, naming register and login. Correct.
- `accountLaunch`: a number linked to `~/.claude` unsets the variable and records the default directory with the number. Correct.
- `rowConfigDir` and `launchConfigDir`:
  - No usable row: `~/.claude`.
  - No worktree and `unboundAccount` fails: falls back to `~/.claude`.
  - Correct.
- `SwitchAccount`: the auto row takes the best other candidate, and its letter is written from `letterOf`. Correct.
- `RegisteredAccounts`, `ShowAccounts`, `AccountOverview`: letters per number and the auto pick among hub candidates. Correct.
- `claudecli.accountNumberOf` and `chosenAccount`:
  - `"3"` names number 3 and `"B"` resolves through the keeper. Correct.
  - `"auto"` and `"default"` are accepted as a pick; see F3.
- `hubgeom.checkAccountLetterList`, `checkNamedLetters`, `namedAccountLetters`:
  - The list `[A]` with an entry naming `B` is refused, naming the entry.
  - A YAML int `2` in a beam.yaml is skipped, being legacy.
  - With no list, it passes.
  - Correct.
- `configcli.checkHubModule`: the loader, then the hub check, then the command dirs. The before and after errors differ when the list changes, so a write that still lacks a named letter is refused. Correct.

**Findings**

**F1 — BLOCKING, design**
- Location: `internal/dobbyengine/config.go` (`checkTaskSetting`, account branch) and `internal/shuttleengine/claudeengine/accountrow.go` (`resolveSetting`, `decideRow`).
- Summary: a legacy number from 1 to 26 loses its "counts as listed" status before any launch reads it. Once the hub sets a list that lacks the letter, a worktree whose setting is a legacy number is refused at launch. D1 and the acceptance criterion ("`2` as `B` while the hub's list holds only `A`") say it must resolve.
- How it happens:
  - `checkTaskSetting` returns `letter` for `AccountFormLegacyNumber`, so `LookupAccount`, which every launch reads through `hubgeom.worktreeAccount` (`internal/hubgeom/engineworktree.go:57`), hands claudeengine `"B"` for a stored `2`.
  - `readChoice("B")` then takes it as written as a letter, and `unlistedRefusal` fires (`accountletters.go` diff, `readChoice`, `case beamsetting.AccountFormLetter`).
  - Independently, `resolveSetting` stores `Value: choice.letter`. A task row written from `SetAccount("2")` or `PickAccount` holds `Value "B"`, and `decideRow` re-resolves a held task row from `held.Value` at every launch (`accountrow.go` diff, around lines 277 and 355). So that row is refused at the next launch too.
- Why the tests miss it: they pass only because `ResolveAccount` and `CheckAccountValue` call `readChoice` on the raw value (`accountletters_test.go`, `ALegacyNumberReadsAsItsLetterEvenWhenTheListLacksIt`).

**F2 — MEDIUM, design**
- Location: `internal/shuttleengine/claudeengine/accountletters.go`, `refuseWorktreeAccountLetters`.
- Summary: a hub worktree's own `claude.yaml` holding `account_letters: []` is not refused. Because a higher layer's list replaces the lower one whole, it silently drops the hub's list for that worktree, and every letter then counts as listed. D3 refuses a worktree layer that sets the key.
- Evidence: the check requires `keys.AccountLetters.Kind == yaml.SequenceNode && len(keys.AccountLetters.Content) > 0`. `internal/configengine/doc.go:46` says: "A higher layer's list, scalar or open map replaces the lower one whole."
- Fix: refuse any `account_letters` key present in the worktree layer, whatever its value.

**F3 — LOW, design**
- Location: `internal/claudecli/machine.go`, `accountNumberOf`.
- Summary: `lym claude login auto` and `lym claude run default` are accepted. Through `ResolveAccount` they start the session on whichever account the auto pick takes now. Neither verb's help or doc offers that form.
- Evidence: any non-numeric text goes to `keeper.ResolveAccount(text)`, and `readChoice` maps `auto` and `default` to `AccountFormAuto`.
- Fix: refuse `choice.auto` here, naming the letter or number forms.

**Tool calls**
1. grep in `internal/configengine` for sequence or merge handling, to learn how layers stack a list; my context lacked the stacking rule. No match.
2. grep for the `StackLayers` and overlay functions, same reason. Found the files but not the rule.
3. grep of `internal/configengine/doc.go` for list and replace wording. Found the line-46 rule that F2 relies on.

No throwaway repository was created.
