```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checking every claim the fix added or rewrote against the code at HEAD.

**Finding 1: MEDIUM**
- **Changed text:** `decision-record.md` D9, the sentence "The callers that bound a shuttle run so are sheddriver's tackler, shedarbiter's arbiter, and dobby's describe and tidy strands (…)".
- **Summary:** The list is incomplete. The gate fixer's await also bounds a shuttle run by a deadline of its own and stops the strand once that deadline passes.
- **Evidence:** In `internal/gatefixer/await.go:79-80`, `classify` returns `StatusDead, DeadReasonTimeout` once `clock.Now().Sub(spawnedAt) > timeout`. Then `internal/gatefixer/await.go:104` calls `deps.Stopper.StopStrand(rec.StrandGUID)`. A gate fixer waiting on a fixed account's usage limit past its timeout is therefore stopped, which D9's purpose forbids.
- **Suggested change:** add the gate fixer to the list and to the D9 sheddriver/shedarbiter/dobbyengine criterion. Or state the rule for every such caller and drop the enumeration, which would also avoid pinning a list of consumers that can go stale.

**Claims checked and found to hold:**
- `ValidateMachine` admits a key that `RetiredKeys` covers as `CategoryMachine` and skips its shape check (`layers.go:357-361`). It covers the `account_pins.*` leaves through the dotted prefix in `retiredCovering` (`layers.go:216`).
- The layer stack carries a retired machine key into the resolved document. `stackLayers` merges each layer with `yamlengine.Merge` and prunes nothing (`layers.go:571-578`). `warnUnknownKeys` skips the machine layer, and `yaml.Unmarshal` into `Config` is non-strict.
- An older build refuses `registered_accounts` because its template lacks the key (`layers.go:363-365`).
- `--set` on the machine layer while the old keys remain passes, because `setEntries` validates through `ValidateMachine` (`set.go:163`), which admits retired keys.
- `--unset` is repeatable (`configcli/doc.go:62`), so the warning's "one `--unset` for each key" form is valid.
- The tackler extends its deadline by paused time only inside `concludeWait` (`tackler.go:303`). Its re-entry marker check (`tackler.go:167`) does not extend first, which matches the fix's call to extend "before every check".
- dobby's describe (`describe.go:279-285`) and tidy (`tidy.go:288-291`) both stop their strand once their own deadline passes, and so does shedarbiter (`call.go:167-168`). Their place in the list is correct.

Tool calls:
1. Read `stackLayers` and `describe.go`'s deadline branch, to see whether stacking drops retired keys and whether describe stops its strand. My context showed only the `load` body and `tidy.go`.
2. Grepped the other strand-stopping packages for a deadline of their own, to test the completeness of the caller list. My context held only the grep of `Deadline:` literals.
3. Read `gatefixer/await.go`'s timeout path, to confirm it stops the strand. The grep showed only its poll deadline.
