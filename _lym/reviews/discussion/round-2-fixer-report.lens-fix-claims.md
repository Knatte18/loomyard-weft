```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checking that each sentence the fix added or rewrote, where it asserts a bound, behaviour or fact about the code, holds against HEAD.

**[MEDIUM]** decision-record.md D7, the added sentence "A server refuses every lease of a hub whose language row the serving machine keeps off, read from the language the listener's Provision names".
- **Summary:** the Provision does not always name a language, so the keep-off refusal, and the D7 acceptance row added for it, can miss a kept-off row.
- **Evidence:** in `internal/gatecli/farm.go:370-376`, when `farmlisten.CallerToolchain` fails, the listener logs "the farm's runs use the farm's own toolchain, since this machine's is unknown". It then sends `farmlisten.Provision{Toolchain: toolchain, …}` (`internal/gatecli/farm.go:415`) with `toolchain` left at its zero value. `farmwire.Toolchain.Language` (`internal/farmwire/dependency.go:25`) is then empty.
- **Consequence:** a hub whose anchor toolchain cannot be read sends no language, and a server that keeps Go off would still take its Go runs. The sentence needs a source that is always set, such as the listener's `Languages` or the hub's scoper row carried in the pairing, or it must say that a Provision naming no language is refused while any row is kept off.

Claims checked that hold:
- The pairing-drop sentence covers a `-swapped` start: `Run` calls `loadPairings` for a swapped start too (`internal/farmserve/serve.go:278`).
- `farmwire.Pairing` has no peer or origin field (`internal/farmwire/pairing.go:65-77`), so "an earlier build stored names no peer and no origin" holds.
- The sshd drop-in sets port, root login, gateway ports and keepalive, matching step 5 in `internal/gatecli/farmssh.go`.
- The forward session prints the ready line and holds while stdin stays open (`internal/gatecli/farmssh.go:358`).
- `internal/testkit/farmkit` holds no sshd: grepping it for "sshd" matched no file.

I created no throwaway repository.

Tool calls:
1. Lines 150-240 of `internal/farmserve/serve.go` and the non-test `Provision{` sites: my context lacked how a swapped start treats stored pairings and where the Provision is built.
2. `internal/farmserve/serve.go:225-275`, `internal/gatecli/farm.go:410-425` and `farmwire.Language`: my context lacked the start's pairing path and the Provision's fields at the listener.
3. `internal/gatecli/farm.go:370-409` and `internal/farmserve/serve.go:275-290`: my context lacked how `toolchain` is set when the caller's toolchain is unknown, and the `loadPairings` call.
