```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1–F3.

no findings

What I traced (F1 and F2 change only comments and docs):

- **`IsRunning`:** for a dead pid it returns false. For a live pid with an unreadable stat, `IsZombie` returns false, so it returns true. For state `Z` it returns false, and for any other state true. This matches the old body in every branch.
- **`IsZombie`:** a failed read or parse returns false, and only state `Z` returns true. The `statFieldsAfterName` requirement of at least 20 fields is stricter than the removed parser, but a real Linux stat line meets it.
- **`reapAdoptedOrphans`:** a child that is running or already gone is skipped, and a zombie is waited on, as before.
- **`awaitZombie`:** it returns once the pid is a zombie and fails at `countDeadline` otherwise. The parent's red check with `IsZombie` broken failed there.
- **Builds:** the new `proc` import in `costkit` is only in the `_linux` files, so other platforms need no `IsZombie`. The parent's gate runs compiled and passed the Linux side.

I made no further tool calls.
