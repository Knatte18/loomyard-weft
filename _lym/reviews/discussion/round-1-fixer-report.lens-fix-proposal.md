```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as written, under the fix-proposal lens.

**[MEDIUM] F9's unjudged root message misnames the cause in the F4 bound case**
- Changed text: D10, "when no testcase's joined classname matches a test file the run selected, the unjudged message names the vitest root as the cause", read together with the new D10 bound "when vitest records neither a testcase nor a failing testsuite for such a file, that file reads unjudged by step 3".
- Summary: the trigger "no joined classname matches a selected file" also fires when the root is right.
- Concrete case: a bug fix changes one test file, and that file imports a module only the fix adds. On the base the file fails to load. If vitest records nothing for it, which is the case the fix itself states as a bound, the JUnit file holds no testcase whose classname matches the selected file. The run reads unjudged, and the message names the vitest root as the cause. The root is fine; the real cause is the load failure.
- The same false cause appears when the tier's `include` globs do not match the changed file.
- This is the most common TypeScript bug-fix shape (review F4), so the wrong cause lands on the case operators will hit most.
- Evidence: D10's two sentences above. Review F4 calls this "the most common TypeScript bug-fix shape". Review F9's proposal offered the message as an alternative to the bound; the fixer adopted both without separating the two causes.
- What would close it: give the root cause only when the JUnit file holds testcases and none of their joined classnames matches a selected file. Otherwise give a cause that names the load-failure bound.

Proposals challenged with no finding:
- F3, the digest folded into `Version`: the layout's `isMarker` is a path predicate and never turns a path back into a `Dependency`, so a content path with no name in it breaks nothing.
- F5, stopping Python red-first's build: `docs/python-hub.md:52` says the build installs the lock's export without the project, so there is no editable install whose `.pth` would point the base run at head source.
- F21, the stand-in script: the farm's word is shell-expanded (`farmattempt.go:296`), so the script receives a real path.
- F6, F7, F10, F12, F15, F17 to F20: no concrete case found where the proposal is wrong.

Throwaway repositories created: none.

Tool calls beyond context:
1. Read `internal/planparser/targetdirs.go:280-310`, `farmattempt.go`'s JUnit word and the Python red-first tests. My context lacked the code around the F7 fallback, the farm's results-file word for F21, and whether a test asserts Python red-first's build for F5.
2. Grepped `docs/python-hub.md` for the build and `redfirstpython.go` for PYTHONPATH and editable. My context lacked what the Python `gate.build` installs, which decides F5's impact.
3. Read `internal/farmwire/dependency.go:50-66,318-345`. My context lacked whether held markers are parsed back into a `Dependency`, which decides F3's impact.
