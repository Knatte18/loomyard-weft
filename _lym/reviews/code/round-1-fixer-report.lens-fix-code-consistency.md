```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set.

Sets left unchecked: none. I reran the searches for F3, F12, F10 with F8, and F4.

- **LOW**: the `Run` doc comment in `lymnet/peerservice/discovery.go:224-225` still says what F3 found stale in `pattern/PATTERN-peer-join.md` and `docs/gate-farm.md`.
  - It reads: "A caller whose proven key the record does not hold is then learned by no connection it opens." ("then" means with `HiddenSource`).
  - A machine introduced by a relay does open a connection to this one, and is learned on the answering side behind the port proxy. The review's F3 cites `learnAndAgree` (`exchange.go:241`) for this, and the fixed WSL bound now says "A connection through a relay is learned on either side, on the relay's introduction."
  - The sentence needs the same "over the tailnet" limit.

Calls made (6):
- Grep for the "learns only by dialling" and "tailnet status lists" wording: my context did not show the whole tree (F3 set).
- Grep for `join --ssh` and "over the tailnet or SSH" wording: the same, for the F12 set.
- Grep for "not linked" and "no run it carries" wording: the other docs and help texts for F10 and F8.
- Grep for the verdict and relay frame descriptions in `farmwire/messages.go` and `peerservice`: these were not in context (F4 set). One named file did not exist.
- Read the lines around the `--ssh`-only refusals in `join.go`, `link.go` and `admit.go`: not in context. All three are SSH-specific, so no finding.
- Grep for "vouch" and "learned by" wording: found the `discovery.go` comment above, which my context showed but the first search's patterns missed.

I created no throwaway repository.
