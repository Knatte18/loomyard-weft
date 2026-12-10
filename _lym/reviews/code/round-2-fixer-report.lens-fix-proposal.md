```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals the fixer applied as proposed (fix-proposal lens).

**[LOW] "reach the subtree" is too broad for tenter's hidden roles**
- **Changed text:** `pattern/PATTERN-cli-cobra.md`, `### Mounted tenter command`: "lym's root persistent flags `-v`/`--verbose`, `--envelope`, `--json` and `-h`/`--help` reach the subtree". The `_lym/landing/summary.md` Design decisions bullet says the same.
- **Summary:** The hidden role commands don't parse flags, so these four root flags never reach them. In `lym tenter <role> --json`, `--json` goes to the role unparsed as an argument, and no help is printed. The new line implies the flags act on every command under the mount.
- **Evidence:**
  - tenter v0.2.0 `cli/command.go:166-167`, `:178-179` and `:189-190` set `Hidden: true, DisableFlagParsing: true`.
  - `cli/doc.go` says "a role takes the arguments after its name unparsed".
  - `cmd/lym/tentermount.go` already says "tenter's hidden roles … take their arguments unparsed".
- **Possible fix:** qualify it as "reach the subtree's visible commands", or add "the hidden roles take them unparsed".

I checked these parts and found nothing wrong:
- **All four are root persistent flags.** `-h`/`--help` is one too: `internal/clihelp/jsonhelp.go:155`.
- **`-v` does nothing in the subtree.** The only place it is read is behind the root hook's early return for the mount (`cmd/lym/main.go`, around lines 316-328).
- **`--envelope` does nothing in the subtree.** It is read only in `internal/clihelp/readable.go:44`, and that code runs only on the RunRoot path.
- **"as tenter's `cli` package doc lets a host accept"** matches `cli/doc.go`: "declare root persistent flags that act on their own, such as lym's --json, on its own commands instead of its root, or accept what they do in the tenter subtree".
- **The F2 line on package initialisers** states a fact that tenter's doc lists as a host "must" (keep initialisers out of the subtree). The text only states that the initialisers run there and claims no compliance, which matches the ruling the review cites, so there is no finding.

I created no throwaway repositories.

Tool calls:
1. grep for the root persistent flag definitions: my context didn't show where `-v`, `--envelope`, `--json` and `-h` are declared.
2. grep for where `verbosity` and `EnvelopeFlag` are read: needed to check the "do nothing there" claim.
3. `cmd/lym/main.go` lines 300-335: the root hook body was not in my context.
4. grep of tenter's `cli` package for `DisableFlagParsing`, `Hidden` and the host contract: the vendored module was not in my context.
5. tenter's `cli/doc.go` lines 40-60: needed the exact host-contract text that the "lets a host accept" clause cites.
