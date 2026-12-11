```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F1–F4) for cases where the proposed change is wrong or breaks something else.

no findings

Checks I ran against each proposal:
- **F1 (empty kind).** Every other reader of a stop's kind outside the changed code handles an empty kind safely:
  - `sheddriver/driverules.go:291` hands it back.
  - `binaryEligible` (`driverules.go:252-257`) is false for an empty kind with no transient class, unless the state is blocked.
  - `arbiterstop.Eligibility` (`arbiterstop.go:106-145`) falls through to its state switch. A stop over a status file reading `running`, or one it could not decode (empty state), gets refused by the default branch, "a %s run is not a halted stop". Before the fix, an `interrupted` stop under `reinvoke` was eligible there (`arbiterstop.go:110`). The fix closes that path too. Its refusal wording is imprecise for this case, but the fix did not make that wording worse.
  - `battencli/childspawnerror.go:97` reads only bootstrap child output, not loop envelopes.
  - Unverified: `battenEligibility` (`arbiterstop.go:149`) ignores kind entirely. I did not establish whether a batten stop can carry a shed loop's unrecorded stop.
- **F2 (way forward last).** The new order makes the parent-bound clause the trailing one even when the unrecorded stop's own text carries a `; way forward:`. That holds for the interrupted text and for a producer error text that carries one. No other caller builds or parses this message.
- **F3 (detail prefix).** `AfterInterrupt` still gets the original detail, as proposed. The busy branch overwrites `obj.Detail`, but a write that returned an error does not reach it as busy. The `error: ` line matches `stopDetail`'s form.
- **F4 (wording).** The reworded comments and the change description match the new format string's order.

Tool calls beyond context:
1. grep for readers of the envelope's `kind` across `internal`, which my context lacked, to find consumers the empty kind reaches.
2. Read `arbiterstop.go:90-135`, `childspawnerror.go:85-110` and `driverules.go:245-260`, to see how those consumers treat an empty kind.
3. Read `arbiterstop.go:135-175` and the callers of `Eligibility`, to see the state-switch fallthrough an empty kind lands in.

I created no throwaway repositories.
