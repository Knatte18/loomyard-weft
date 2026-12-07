---
round: 2
focus:
  - "internal/beamcli/dobbyrunwatch.go#arbiterHoldsChildStop: where do the stop's start and the arbiter-off time come from, and do the run watch and batten's notice (internal/battenshed/notice.go, internal/battenshed/stophold.go) judge the hold on the same facts across a same-state status rewrite (pause request, PendingBy), a batten episode left over from an earlier stop, and an absent or unreadable record?"
  - "internal/dobbyengine/runwatch.go#arbiterHoldsStop against the stop causes in watchStop: is the hold asked only about a stop the arbiter can settle, and is a held stop's line still told once the hold ends?"
  - "Tests of arbiterHoldsChildStop in internal/beamcli: do they drive the real reader over real status, park marker and batten episode records, and would they catch a break in the status filter, the stop's start or the park-marker reading?"
---
