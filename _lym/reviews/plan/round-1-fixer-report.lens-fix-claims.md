```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens over the round-1 plan edits.

no findings

The added claims about the code hold:
- `Record` drops a gone path, and `WriteShortname` replaces existing content.
- With card 5's new step order, `Run` writes nothing before the bind.
- The `ConfigDirs` sentence in card 3 holds under card 4's shared lookup.

The htmx claims rest on the parent's fetch of `htmx.js`. The first-match loop and `detail.successful` came from that fetch's summary, not from a verbatim quote.

Tool calls (1 of 6): `grep` of `WriteShortname` in `internal/fabricengine`, to check card 6's "written to `one`" rewrite; my context did not hold that function.
