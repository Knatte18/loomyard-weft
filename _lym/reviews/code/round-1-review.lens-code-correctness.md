```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. Trace each function and branch the diff adds or changes, step by step on concrete inputs.

**Function and branch list**

| Site | Case run | Result |
|---|---|---|
| `loadFile`, absent file | `os.ReadFile` returns `ErrNotExist` → `Store{}, false, nil` | correct as a value, but see F2: a normal state counts as not whole |
| `loadFile`, read error | EACCES → `Store{}, false, wrapped err` | correct |
| `loadFile`, blank file | `""` or `"\n"` → `decodeBytes` gives the empty store, and `TrimSpace` empty → whole is false | correct |
| `loadFile`, truncated JSON | `{"entries":[{"slug":"a"` → decode error → `false`, error naming the way forward | correct, since a prefix of an object never decodes |
| `loadFile`, good file | `{"entries":[]}` → whole is true | correct |
| `Load` and `LoadOverrides` | return value and error the same as at base | correct, no behaviour change |
| `ReadLayers` | override decode error → `loadFile` returns `Store{}` → `Overrides` empty, warning set, nil error, same as at base | correct |
| `readLayers`, `lym_override` off | whole comes from `heddle.json` alone | correct, but see F3 |
| `readLayers`, `lym_override` on, override absent | `overridesWhole` false → whole false → locked read | see F2 |
| `readLayers`, inner `err` | the `:=` inside the `if` shadows `err`; the expression uses the inner one; `overridesWhole` is already false on error | correct |
| `readLayers`, `LoadConfig` error | returns an error → `read` falls to the locked path → same config error after the lock | correct |
| `Renderer.read`, whole and no error | returns the unlocked layers | the doc's "old store or the new" claim fails, see F1 |
| `Renderer.read`, not whole and lock held | waits the full time, then returns the "stayed locked" error | the issue's failure stays for those states, see F2 |
| `Renderer.read`, persistently undecodable file | the unlocked read errors, and the locked read times out or returns the same decode error | no regression |
| Test `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole` | phase 1 is a whole store with the lock held → renders; phase 2 writes nil bytes → blank → locked → timeout error naming `lym heddle render` | correct |
| CLI test `RenderRefusesWhileTheBoltLockIsHeldOverAnAbsentStore` | removes `heddle.json` → absent → locked → refusal | correct |

**Findings**

F1. MEDIUM, design. `internal/heddleengine/render.go:179-188` (`read`), with `shipped.go` `readLayers`.
An unlocked read can keep a whole `heddle.json` that is neither the old store nor the new.
A Bolt records replay resets the checkout onto upstream, then cherry-picks the local commits on top.
On a conflict it restores the starting tip.
This all runs under the board write lock, which the unlocked read no longer waits on.
Between the reset and the pick, `heddle.json` is origin's file: present, not blank and decoding, so whole is true.
It lacks the entries of the local commits, or still holds ones they removed.
A session launched in that window gets that intermediate store, and no warning is raised.
The doc comment's claim (a store save replaces each file whole by rename, so such a read saw the old store or the new) ignores every non-heddle writer that replaces the file whole.
A failed replay with its restore makes a whole-file state that never becomes the store.
Evidence:
- `internal/fabriccore/replay.go:36` says, word for word: "ActionReplayPick resets the checkout at Path onto SHA, the upstream, and cherry-picks Commits, oldest first".
- `replay.go:47`: `ActionReplayRestore` puts the checkout back on its starting tip.
- `internal/fabricengine/replay.go:554`: "Its caller holds the locks of the checkout".
- `bolt.go:496-504`: the pull takes the push lock and the write lock.

F2. MEDIUM, design. `internal/heddleengine/store.go:204-216` (`loadFile`'s whole) and `shipped.go` `readLayers`.
whole treats two normal, lasting hub states as signs of a file caught mid-move:
- `heddle.json` absent, in a hub with no repository entry yet;
- `heddle.lym_override` on with no override file yet.

In each state every read still takes the locked path.
A launch there still fails as issue #526 reports when a board writer holds the lock past 30s.
`Passages` fails first, so the session gets neither passages nor file entries.
The change therefore closes the reported failure only for hubs that hold every file it checks.
An undecodable override file has the same effect: the locked path then fails while the lock is held.
That contradicts `ReadLayers`' own contract that the overrides "may not stop the repository's entries from reading".
Evidence:
- `store.go:206-207` returns `Store{}, false, nil` on `ErrNotExist`.
- `shipped.go` `readLayers` sets `whole = whole && overridesWhole && err == nil`.
- `render.go:186` falls through to `AcquireWriteLockWithin`.
- `cmd/lym/passagereader.go:17-19`: a `Passages` error fails the reader.
- The landing summary concedes it: "A hub with no `heddle.json` still reads under the lock, as before."

F3. LOW, design. `internal/heddleengine/shipped.go` `readLayers`, the `LoadConfig` call.
`heddle.yaml` is read inside the unlocked read but takes no part in whole.
`LoadOrTemplate` falls back to the template when the base file is absent, and the template sets `lym_override: false` (`template.yaml:1`).
A truncated `lym_override: ` also unmarshals to false.
Suppose a git operation in the Bolt checkout, a replay reset or a pick, is caught rewriting `heddle.yaml` while overrides are on.
The read then skips the override layer, keeps whole true from `heddle.json` alone, and launches with the shipped texts in place of the hub's overrides, with no warning.
Under the lock this window was closed.
It is transient and needs a commit that changes `heddle.yaml`, hence LOW.
Evidence:
- `internal/configengine/config.go:184-212`: the template fallback on absence.
- `internal/heddleengine/template.yaml:1`.

Tool calls:
1. `internal/fabricengine/replay.go:543-612` and `template.yaml`'s `lym_override` line: the replay flow body and the template default were not in context.
2. grep for `ActionReplay` definitions in fabriccore and fabricengine: no output, the pattern was wrong.
3. grep for `ActionReplay` uses: to learn what the replay action does to the Bolt working tree (reset onto upstream, then cherry-pick).

I created no throwaway repository.
