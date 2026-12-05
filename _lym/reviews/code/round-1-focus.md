---
round: 1
focus:
  - "internal/configcli/configcli.go parseSetFlags: does the quote-to-empty rewrite apply to every --set path (module keys, open-map keys, profiles dotted keys), and does any caller bypass parseSetFlags so `=\"\"` still stores two characters?"
  - "internal/configcli/configcli.go parseSetFlags: does the rewrite change the value of a list key or flow-mapping value, such as `[\"\"]`, or a value that merely contains quotes, and could a field legitimately need the literal two-character string?"
  - "internal/configcli/configcli_test.go TestDispatchSetProfiles: do the two new rows duplicate coverage another test holds, and does `wantContain: lenses: \"\"` check the stored empty string rather than a two-character string that renders alike?"
  - "internal/configcli/configcli.go buildConfigLong and doc.go: does the help text and doc comment match the behaviour the diff implements, with the doc comment following the repository's conventions and naming no tooling?"
  - "Commit messages in the range: do they carry the trailers the rubric expects, and do their claims match the diff?"
---

The answer key is the board entry alone: read `=""` as the empty string, or refuse it naming `key=`.
The diff takes the first option, so the checks are where the rewrite applies and what it could wrongly catch.
