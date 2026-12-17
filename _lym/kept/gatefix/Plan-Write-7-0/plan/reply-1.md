# Gate fix reply

`lym loom validate-plan --lens-review` now answers `ok: true`.

## Fixed

- `directory-target`, `rename-to-not-handle`, `rename-from-not-glyph`, `rename-tool-missing` (card 16):
  the extensionless recordings `neve-status`, `neve-mounts`, `neve-swaps` and `septim-mounts` are now spelled as file self glyphs (`path#`) on both sides,
  so they are file pairs moved by `git mv`.
- `test-tier-unstated` (card 16): added the Intent line "`lymnet/farmcaller/testmain_test.go` is untagged support."
- `uses-later-target`: removed only the `Uses:` entries a later card targets:
  `internal/farmserve/doc.go` (card 1), the three `internal/gitrepo#Repo.*` members (card 4), `internal/langtable#Farm.Settings` (card 7),
  and the `doc.go` of `gateslot`, `farmlisten` and `farmserve` (card 8).
  The Intent text of cards 4 and 7 still names the source code they take over from.

No card's targets, scope, decisions or test assertions changed.

## Left

- Informational only: `create-new-unit`, and `caller-uncovered` on card 17
  (a name match in `docs/research/platform/landlock-trials/threads-seccomp/main.go` whose receiver could not be resolved).
