```yaml
lens: fix-consistency
outcome: reported
```

Task: checking that the fix change set agrees with its surroundings (lens fix-consistency).

1. **MEDIUM** — `cmd/lym/crosscompile_test.go`, the added `//lym:guard` above `//lym:only` (F9). The test now carries both guard and watch, which contradicts the rules for that pairing.
   - `pattern/PATTERN-test-speed.md` ("Narrow tests carry `//lym:watch`") says: "A `//lym:guard` test whose scan reads a bounded set of files carries the marker too. Its patterns cover every file that can change its outcome". It also says "A guard that scans all the Go code of the module … stays unmarked."
   - This test runs `go build ./...` over the whole module under `//lym:watch *_linux.go *_unix.go`. Those patterns do not cover every file that can change its outcome, such as a `//go:build linux` file with another name, or a changed symbol that a Linux file uses.
   - The same file's slot-key bullets still say "A watched guard that reads a bounded set of files … stays at the task gates", which assumes watched guards are bounded.
   - Counterpoint: the "reads repository files outside its own package directory carries `//lym:guard`" rule argues for the marker, so the two rules pull against each other for this test. The fixer's change set states no bound or exception for it.

2. **LOW** — `cmd/lym/crosscompile_test.go`, the doc comment of `TestCrossCompileLinux`, left unchanged while F9 qualified its twin in `PATTERN-test-speed.md`.
   - It still says "Only the parent-align and finalize gate keys run it, each over the whole tree."
   - A `--diff`-narrowed finalize does not run over the whole tree. The pattern now says "over the whole tree or, at a landing `--diff` narrows, through the guard step".
   - The comment's next sentence ("A narrowed call that names one of them runs it only when …") covers narrowed calls only partly, and it sits against "each over the whole tree".

Everything else I checked agrees: the three-condition statements (`finalize.go`, `landingshed/doc.go`, `PATTERN-gate-slot.md`, the summary), the `gatecli` doc lines, the `verifytree` doc, the seam lists and the report's method text. No remaining text claims that the parent's tip passed a gate.

Tool calls:
- grep over `internal`, `cmd`, `pattern`, `docs` and `contracts` for the old guarantee wording and `--diff`/`DiffCall`: my context did not show whether other twins existed.
- grep of `internal/verifytree/doc.go` for narrowing text: the file was not in my context.
