```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches. Nothing in the affected set is left wrong, so this lens has no findings.

Per change, the set found:

1. **`kindNamed` signature: a kind list replaces a name list, matched by `String`.**
   - Callers are only `parseRow` (`internal/langtable/langtable.go:492-507`) and `parseFarm` (`:533-540`). The diff updates all six. — covered
   - No doc, stencil or rule file names `kindNamed` (grep of `.md`/`.go`/`.yaml` outside the file). — covered

2. **Refusal text `its <key> kind %q is no kind lym declares; want one of …`.**
   - The test assertion `internal/langtable/langtable_test.go:195` checks a substring that is still emitted unchanged. — covered
   - `kindsOf` (`langtable.go:171-177`) builds `K(i)` in name order, and `String` (`:153-168`) indexes the same slice. So the `want one of` list has the same names in the same order for all six concerns. — covered

3. **The six `*Kinds` functions are now reached from a main through `Parse`.**
   - Production loaders that reach `Parse`: `internal/gateslot/config.go`, `internal/farmserve/language.go`, `internal/shellguard/sourcefiles.go`, `internal/landingshed/finalize.go` and `parentalign.go`. — reachable
   - Test callers keep the signature unchanged: `internal/gatecli/scopekind_test.go:19,24`, `internal/gateslot/config_test.go:160`, `internal/buildcache/gotrim_test.go:24`, `internal/farmlisten/language_test.go:15,20`, `internal/farmserve/language_test.go:57,62`, `internal/farmwire/dependency_test.go:19`. — covered

4. **Allowlist entries removed from `cmd/lym/testonlycode_linux_test.go`.**
   - `scankit.Allowlist.RequireNoStale` (`internal/testkit/scankit/scankit.go:258-272`) fails on an entry that matches nothing. Once production reaches the five removed functions, their entries would go stale, so removing them is forced and done.
   - No `internal/langtable` entry is left in the file (grep of `langtable\.` in that file found nothing). — covered

5. **The six doc comments are reworded.**
   - No doc or pattern file quotes the old "so a registry can check that it covers each" wording. — covered
   - `pattern/PATTERN-language-table.md`'s "Kinds and registries" text, and the `docs/languages.md:86` registry table, are still accurate under the change. — covered

6. **Repository rules.**
   - `PATTERN-test-only-code` is now met for both farm lists.
   - `PATTERN-language-table` imports are unchanged: `slices` is still used at `:308,313,483,541,560`.
   - No PATTERN change is declared, so none was needed.
   - The commit carries no `Pattern-Departure:` trailer, and none is needed.
   - No stencil is touched. — covered

Findings: none.

Tool calls:
- grep of `.md`/`.go`/`.yaml` for `kindNamed`, `kindsOf` and the six `*Kinds` names outside `langtable.go` and the tests. My context held only Go callers, not doc or pattern mentions.

I created no throwaway repositories.
