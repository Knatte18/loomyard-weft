---
round: 2
ledger:
  - key: farm-language-map-keyed-by-language-literals
    rounds: [1]
    status: resolved
  - key: farm-language-assertions-dropped
    rounds: [1]
    status: resolved
  - key: blast-radius-names-less-than-diff
    rounds: [1]
    status: resolved
  - key: languages-doc-describes-unread-fact-as-behaviour
    rounds: [1]
    status: resolved
  - key: overview-keeps-old-red-first-wording
    rounds: [1]
    status: resolved
  - key: parse-ignores-later-yaml-documents
    rounds: [1]
    status: resolved
  - key: config-language-row-test-repeats-langtable-pins
    rounds: [1]
    status: resolved
---

Round 1 raised seven findings, one BLOCKING.
Round 2 found nothing new and confirmed each of them resolved.
The farm language now lives on the language row, the row-facts test pins it, the docs and change description match the code, and `Parse` refuses a second YAML document.
