```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the reviewer's proposals that the fixer carried out as proposed. F3 and F4 are the two fixed as proposed; F1 and F2 were fixed with the fixer's own change.

**F3 (`_lym/landing/summary.md` cost sentence):** no finding. The new sentence is true against `writeprobe.go`: `beneath` now runs on every existing directory, so a passing start walks its writable private guarded directories too. The "To check by hand" end-to-end check no longer meets F1's refusal, because the prune is in place. The change description validator returned `ok`.

**F4 (`checkStart` doc, `tenter.go`):** no finding. The added clause matches the git-write refusal message at `tenter.go:228`, which names `lym selfreport create` for the case where the approved policy already is the shipped one. The `lint-comments` check passed.

I also read the fixer's own F1 and F2 changes for breakage, though they fall outside this lens. They hold up:
- An empty `skip` gives `-path ""`, which matches nothing, so the walk behaves as before.
- A missing account directory makes the `cd ... && pwd -P` subshell leave `skip` empty, which is harmless.
- The `set -- "$@" "$e"` rotation drops the tested entry on each pass, because the `for` list is expanded once before the loop.

I made no tool calls and created no throwaway repository.
