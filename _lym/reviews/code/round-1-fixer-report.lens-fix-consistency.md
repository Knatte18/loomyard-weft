```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F6 change set against its surroundings. I created no throwaway repositories.

1. **LOW**: `internal/pythonimpact/narrow.go` `newModuleIndex`/`filesOf`, and `doc.go` lines 11–12.
   - The root `__init__.py` is now linked only to absolute imports. Its relative-import twin is unchanged.
   - Evidence: `byPath` is filled only when `module != "."`, and `filesOf` stops at `module != "." && module != ""`. With `dir: mypkg`, `mypkg/test_x.py` doing `from .core import f` (or `from . import core`) therefore gets no edge to `__init__.py`. A change to `mypkg/__init__.py` now selects tests that write `import mypkg…`, but not this one.
   - `doc.go` says the parents of an imported module "name their files too, since importing a submodule runs its packages' `__init__.py`".
   - The gap predates the fix, and F1 closed only the absolute half.

2. **LOW**: `_lym/landing/summary.md`, the bullet "A module `a.b.c` names every file whose worktree-relative path ends in …, and its parents do the same."
   - The inserted words leave the line over the 120-character limit. It can break at ", and its parents".

I found no other stale twin:
- The remaining "test class" wording (`gatecli/doc.go`, `docs/gate-farm.md`, `docs/dotnet-hub.md`, `farmroute.go:187`) is in dotnet sections or on farm paths. From the `farmBar` doc and its no-farm-language refusal, I infer python never reaches the `farmroute.go:187` message.
- The new farm listener log agrees with `gatecli/doc.go:229` and `farmBar`.
- The comments on `diffScopeByDir` and `derivedShare` are already scoper-neutral.

Tool calls:
- Grep of the `diffScopeByDir` and `derivedShare` comments: the context held only grep hits from `dotnetscope.go`.
- Grep for farm toolchain wording and the dotnet project path: `farmlisten` docs and the other `CallerToolchain` sites were not in context.
- Repo-wide grep for twins of the changed wording across `internal` and `docs`: the context had searched only a few files.
