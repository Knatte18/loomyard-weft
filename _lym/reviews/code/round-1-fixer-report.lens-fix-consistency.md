```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of commit `24dffaa04` against its surrounding text.

- **LOW**, `internal/fabricengine/clone.go`, doc comment of `earlierLayoutLockFiles`: the rewrapped last sentence breaks mid-phrase, between "wherever it sits" and "in the records store or the Bolt checkout". The repository's comment line-break convention (`scribe:prose`) forbids this, and the joined sentence fits under 120 characters.

I found no other disagreement:
- The `doc.go` reset paragraph and the doc comments of `hubWorkOriginLacks`, `storeWorkOriginLacks`, `ignoredWork` and `mayHoldWork` agree with the code store being excluded from the skip.
- The `--reset` help in `internal/fabriccli/fabric.go` and the sentence in `internal/fabriccli/doc.go` ("ignored files lym did not write") are still true, since earlier lym binaries wrote those lock files.

Tool calls:
1. One grep across `.go`, `.md` and `.yaml` files for other descriptions of the reset's ignored-file check; my context held only `clone.go`, `doc.go` and the test spans.
