```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I ran the changed branches with concrete inputs from the context.

No findings.

- **`NarrowsToPair(strand, roles)`:** `lym:feat:webster` and `lym:feat:weaver` match a listed role and keep the hub. `lym:feat:drivers` still narrows, because `MatchesRole` accepts only an exact role or a `-N` suffix.
- **`SessionRuleset`:**
  - The area-root rule is dropped and the temp-directory rule is added.
  - With an empty `AreaRoot`, as in `restrict_linux_test.go`, no rule is dropped and `builder.add` skips the empty `TempDir`.
  - Removing the `AreaRoot` skip failed `RulesetGrantsThePairInPlaceOfTheHub` in the fixer's red-check, so that test pins it.
- **`sessionPlaces`:** `TMPDIR` is the run directory, set by `Join` in `env.go:96` with no trailing slash, so `filepath.Dir` gives the area root.
- **`runSession`:** `narrowed` is true only when `narrowSession` narrowed. The env key reaches the provider and its hooks through `cmd.Env`, and a hub-wide session never carries it.
- **`inAreaSession`:**
  - The four callers each handle the new `error` return. `run.go` removes `runDir` as its `Prepare` failure path does.
  - Outside an area `LymBinary` is never called, so existing shuttle tests are unaffected.
  - If `Self` fails and `LymBinary` fails, it returns an error and no wrapped launch.
- **`exitCodeOf` message change:** no test or document asserts the old text. The two remaining "wait for the attach client" strings are the attach code's own, not this one.
- **Role names:** the new constants exist, and `gatefixer.RoleVerifyFixer` is a real strand role (`websterengine/verifyfixer.go:243`). I did not confirm that the strand names carry `verify-fixer` and `gate-fixer` literally.
- **Test gaps, not findings under the rubric:**
  - The production `hubWideRoles` list in `areacli` is not pinned. The tests pass their own literal list, so dropping a role from it breaks no test.
  - The creel refusal is untested, since `spawnDaemon` returns under `testing.Testing()` before it.
  - Neither break lands wrong code, loses data or corrupts a record.

Throwaway repositories created: none.

Tool calls:
1. One Bash call that ran three greps:
   - The old wait-error text, to check that no test asserted it.
   - Where `RoleVerifyFixer` and `RoleGateFixer` are used as strand roles. My context lacked this.
   - Every use of `SessionNarrowedEnv`, to confirm the consumers.
