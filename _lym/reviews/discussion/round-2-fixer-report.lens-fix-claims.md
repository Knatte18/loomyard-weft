```yaml
lens: fix-claims
outcome: reported
```

Task: check, under the fix-claims lens, that every claim the round-2 fix added holds against the code at HEAD.

No findings.

Claims checked:
- **The `internal/friction` import set** (Constraints bullet, D2 sentence) holds. `internal/friction/leaf_enforcement_test.go:17-21` allows only `internal/logger`, `internal/stencil` and `internal/stencilstore`, and `pattern/PATTERN-leaf-packages.md` says the same under `## internal/friction`. The package's production files (`doc.go`, `friction.go`) import nothing outside that set; `contracts/stencils` and the testkit packages appear only in `_test.go` files.
- **The lock wait stays in `battenshed`'s `Land`** holds. `acquireLandLock` is a method on `landProducer` at `internal/battenshed/land.go:442`, called at `:202`, so D2's reference to its polling wait still points at real code in `battenshed`.
- **The D4 copy reuses D2's function per slug, temp name then rename** is consistent with D2's own account of the function: file work alone, a temp name the scan ignores, rename into place. The function does not exist yet, so this is a design claim with no code at HEAD to contradict it.

Tool calls beyond context:
1. Grep for `acquireLandLock` in `land.go` and the `internal/friction` imports, plus the `PATTERN-leaf-packages` section, to check the claims that name code and the pattern.
2. Located the `acquireLandLock` method, since the first grep's pattern missed the method receiver, and checked which `internal/friction` file imports `contracts/stencils`.

I created no throwaway repositories.
