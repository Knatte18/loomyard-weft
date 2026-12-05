```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the proposals the fixer carried out for F16, F17 and F18.

1. **MEDIUM. D3's farm paragraph, "the hub renders the gate's word as `--junit-xml="$LYM_JUNIT_FILE"`" (F16).**
   As D3 places it, the word never expands on the farm.
   - D3 says the gate puts `--junit-xml` "at the front of the `{args}` words".
   - `renderTierCommand` passes every `{args}` word through `quoteAll` (`internal/gatecli/tiers.go:451`, `:464`), which calls `verifyrun.QuoteArg` on each word (`tiers.go:542-551`).
   - So bash gets the `$` as a quoted literal. pytest then writes a file literally named `$LYM_JUNIT_FILE`, relative to the tier's dir, inside the tree.
   - The farm's temp file is never written, so every farm attempt has no verdict. The stray-file check that D3 means to avoid also fires.

   The carrier needs one of two things: the word goes in unquoted, outside `quoteAll`, or the hub writes a literal path that the farm can derive.

2. **MEDIUM. D4's red bullet, "A failed named test, or an error test case for a named test's file, counts as red" (F17).**
   This widens the old "collection or import error" to any error test case.
   - pytest writes a fixture setup error as an `<error>` test case for the named test itself.
   - Example: a fixture that cannot reach a service on this machine, or a missing data file in the checkout.
   - Under the new rule that run counts red, which breaks the bullet beside it: "so a broken environment never counts red".

   The proposal's wording, "count an error test case for a named test's file in the XML as red", carries this over. The rule should name only the `collection failure` error for the file.

3. **LOW. D6's new rule, "For every language, an attempt whose worktree toolchain is none of those falls back to this machine" (F18).**
   - The listener records the farm's held toolchains from its hello when it connects, plus what it provisions.
   - A farm that reconnects after an update starts with a new hello. Until the record is rewritten, an attempt can read a stale list and run locally when it didn't need to.
   - The fix doesn't say when the record's held list is refreshed.

   This is minor, and the cost is only a local run.

Tool calls:
- Grepped `renderTierCommand` in `internal/gatecli/tiers.go`, to see whether `{args}` words are shell-quoted. My context lacked the renderer.
- Read `quoteAll` in `internal/gatecli/tiers.go`, to confirm that each word is quoted for the shell. My context lacked that helper.

I created no throwaway repository.
