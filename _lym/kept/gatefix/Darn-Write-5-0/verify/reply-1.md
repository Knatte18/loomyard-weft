Fixed: `PATTERN.md` overview was 15679 bytes, past the 15564-byte headroom line.

- Dropped the added clause on `PATTERN-tent-git-writes` (records commit via the broker). The `PATTERN-strand-broker` entry still states the rule.
- Shortened `PATTERN-strand-broker`: "or own records commits", and "a tent's tmux socket or guard-directory write is refused".
- `PATTERN.md` is now 15563 bytes.

Committed as `fix: cut PATTERN.md back under its headroom line`.
`lym gate test --gate darn-write` passes: tier1 827 passed, 0 failed, 6 skipped; tier0 vet and guard pass.

Left: nothing. Comments were not linted by this gate, and I changed none.
