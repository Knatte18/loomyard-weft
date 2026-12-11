```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency check of this round's change set.

Findings with a set I did not check: none. I reran the searches for F1, F3 and F4. F2 has no set to check, since it is one test.

Findings:

- LOW: `internal/preflight/preflight.go:22`. The new text says "Archives that earlier reflections moved covered notes into stay beside it as timestamped siblings." Some sibling comments elsewhere still describe the archive as something a reflection makes. Examples are `internal/loomengine/config.go:365` and `:371` ("timestamped reflection-archive sibling") and `internal/battenshed/landfriction_test.go:34` ("a note an older reflection covered"). These comments still read as true, because they describe archives that already exist and not a move that still happens. So the fix agrees with them, and this is not a defect. No action is needed. I list it only to show I checked the set.

no findings

Tool calls:
1. Grepped `docs/overview.md` for reflection lines to rerun F1's set. My context showed only the three spans F1 named. Lines 387, 713, 1053, 1639–1641 and 1994 all match the stub now.
2. Grepped the repository for archive-move wording to rerun F3's set. My context did not show the other comments about archives.
3. Grepped `contracts/stencils` for "reflection" to rerun F4's set. My context showed only the driver stencil.
4. Grepped stencils and `internal` for `friction_dir`, "files what" and "reflection reads". This looked for twins of F4's sentence. Only the fixed line matches.
5. Grepped the friction directive stencils for reflection and filing promises. My context did not show their contents. Nothing matched.

I created no throwaway repositories.
