```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over this round's fix change set, checking that siblings, cross-references and twins still agree with it.

1. **MEDIUM** — `internal/shellguard/computedrm.go`: the string-opening comment, the computed-rm row comment in `rows.go` and the rm guard section of `_lym/landing/summary.md`.
   - The comment says "A backslash escape of the shell is one unit, so an escaped quote leaves the string open". `rmDoubleQuotedScriptStringOpenPattern` does not do that.
   - Its units are `[^"\\]`, `\\[^"\\]` and `\\\\[^"\\]`. None consumes a literal quote escaped inside an inner string, which is 7 backslashes and a `"` in the JSON.
   - By reading the pattern (not run), `bash -c "rm \"a\\\"b\" $x"` passes: the body stops at the escaped quote, the closing `\\\\\\"` does not match there, and no outer unit consumes the inner opening quote. `$x` is rm's own argument.
   - The summary says "An expansion among rm's own arguments, quoted or not, is still denied" and covers "the quoted arguments of a double-quoted `-c` script". The row comment, which F3's fix asked to name any remaining miss, is unchanged and names none.
   - Either read that escape in the pattern, or name the miss in all three places.

2. **LOW** — `internal/creelengine/deliver.go`, the new drop branch in `typeInject`: the sibling docs are stale.
   - `probe` still says "It reports whether it typed something", and `typeInject`'s doc says it "types the inject once the receiver is idle, journaling a sending event first". The new branch returns `true` having typed nothing, without waiting for idle and with no sending event. `delivered` also resets the worker's probe backoff (`deliver.go:174-190`).
   - `internal/creelengine/doc.go:338` ("An inject expires when its TTL runs out") and the inject outcome paragraph at lines 216-232 do not mention that a command outside the closed set is journaled expired at its first probe.

I found no other stale twins. The `/color` search over `internal`, `cmd` and `docs/overview.md` turned up no remaining stub or probe that depends on it, and no non-test consumer of `PeekState` reads `ReloadStep`.

Tool calls:
- grep for `/color`, `read -r line`, colour-step and `reload_step` mentions, and `PeekState`/`ReloadStep` users: my context held no repository-wide search for these.
- grep of `delivered` in `deliver.go`, plus creel and shellguard doc mentions: my context held only a slice of `deliver.go`, without the backoff loop.
- grep of `creelengine/doc.go`, `fold.go` and `journal.go` for expiry and command wording: the package doc was not in my context.
- `git show --stat` and a print of `creelengine/doc.go` lines 214-232 and 336-342: needed the exact wording of those paragraphs.

I created no throwaway repositories.
