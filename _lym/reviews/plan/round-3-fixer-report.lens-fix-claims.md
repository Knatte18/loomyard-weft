```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the fix added or rewrote (card 3, the card 8 rewording, the restored references) holds against the code.

One finding:

- **LOW**, card 8 (`08-repin-from-start.md`, Intent): "With no farm held or a machine that is not linked it sends nothing, and the next connection's report sends it."
  The second half is false for an unlinked machine, which the fix added to this sentence.
  `hub.report` calls `hub.repin` only `if linked` (`internal/farmlisten/update.go:136-137`), so an unlinked machine's next connection sends nothing either.
  It would send only if the machine had been linked by then.

The other claims checked out against the code and plan text in context:

- The `hub.update` paths that return true each record a cause, except the failed `ReleaseHeld` send, which closes the connection.
- The farm grants no lease before a Provision.
- `causeRefusal`'s order and wording match `newRelay` and `DownReason`.
- `hub.repin` with an empty pinned key sends the `Repin` and keeps the mark.
- The restored card references and the "one higher" note are correct.
- The tier0 sum of about 5 seconds is correct.

No tool calls made, and no throwaway repository created.
