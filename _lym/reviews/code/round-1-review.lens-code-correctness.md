```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens.

**Branches and the case run on each**

- `internal/lymcwd/enforcement_test.go`, the `account-dir-trials/` allowlist entry. Case: the tree scan reaches `account-dir-trials/session/main.go`, which calls `os.Getwd` at line 176, and `grants/main.go`, which calls it at line 138. The key ends in `/`, and `Allowed` matches a key ending in `/` by prefix (`scankit.go:249`), so both files are skipped. The default walk scans `.go` files only (`scankit.go:163`), so the `--show-toplevel` call in `run.sh:24` is never scanned and the "resolves no lym root" text needs no exception for it. Two files match the entry, so `RequireNoStale` holds. **Correct.**
- `internal/fslink/linkcalls_enforcement_test.go`, the `account-dir-trials/` allowlist entry. Case: `session/main.go:1256` and `grants/main.go:220` each call `os.Symlink`. The test checks `rel + ":os.Symlink"`, for example `docs/research/platform/account-dir-trials/grants/main.go:os.Symlink`, against the key ending in `/`. The key is a prefix of that string, so both calls are allowed and the entry is not stale. **Correct.**
- Weaver step 2 and Webster step 2 / FRESH-READ, read as a procedure an implementer runs:
  - Case: a card with one member target and no `Uses:`. The implementer reads the member's span and then edits. **Correct.**
  - Case: a `Create` target that an earlier card of the same batch already created. The "does not exist yet" condition no longer holds, so the file is read. **Correct.**
  - Case: a package target where the implementer cannot yet tell which files the change touches. "The files your change touches" names nothing it can read before it has looked at the package. **Gap; see finding 1.**
  - Case: a `Uses:` entry that is a file glyph or a package glyph, not a member. "Only the span the edit needs, never the whole file it lies in" cannot be followed when the entry is itself a whole file. **Gap; see finding 2.**
  - Case: the template markers. Neither stencil adds or drops a `{{.x}}` marker, so rendering is unchanged. **Correct.**

**Findings**

1. LOW, design, `contracts/stencils/weaver/weaver-template-batch.md:86` and `contracts/stencils/webster/webster-body-implementer.md:61`. For a package target, the up-front read is "the files your change touches", which the implementer cannot know before reading the package. The step gives no way to find those files, such as listing the directory first. Evidence: the same lines.
2. LOW, design, `contracts/stencils/weaver/weaver-template-batch.md:88` and `contracts/stencils/webster/webster-body-implementer.md:63`. "Read a `Uses:` entry … only the span the edit needs, never the whole file it lies in" assumes every `Uses:` entry is a member. The plan spec lets `Uses:` take the same bullet shape as targets (`contracts/specs/loom-plan-spec.md:96`), so file and package glyphs can appear there. For a file entry, the rule is self-contradictory. Evidence: the same lines and the spec line.

Throwaway repositories created: none.

Tool calls:
- grep of `internal/testkit/scankit/scankit.go`, to see how `Allowed` matches keys and which extensions `Walk` scans. My context held only the callers, not the definitions.
