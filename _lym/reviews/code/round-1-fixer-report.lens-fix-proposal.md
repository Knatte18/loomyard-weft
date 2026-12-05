No findings.

- F2: no case found where "reads no other tag's index row or kept records" is false.
- F3: every `joinOnly` exception the docs state matches a gate in the code (`report.go:89`, `runs.go:192`, `landings.go:175`, `landings.go:541`).
- F4: the new text names the two mis-joins and contradicts nothing in the doc's opening sentence.

Tool calls:
1. `grep -rn "joinOnly" internal/reportengine --include=*.go`, to check each stated exception against a gate in the code.
