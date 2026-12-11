```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out as proposed (F9, F11).

One finding.

**LOW**: `internal/gatecli/doc.go` (rewritten line "That kill then sees none of its processes; tenter ends its PID namespace when the shell ends.") and `internal/gaterun/doc.go` ("tenter ends every process in its PID namespace once the line ends.")
- **Summary:** F11's proposal puts the namespaces-layer caveat only in the two `shuttleengine` docs. These two gate docs still read as if tenter always cleans up a confined tier's processes.
- **Evidence:** the new `shuttleengine` sentence says a timeout or cancel leaves the program's group running without the namespaces layer. tenter's code agrees: `tenter/cli/child_linux.go` `runProgramAsInit` starts the program with `Setpgid: true` and kills that group only once the program ends. `supervise_linux.go` gives `Pdeathsig` to tenter's child, not to the program. Without namespaces there is also no PID namespace to end, and the leftover sweep these gate docs describe cannot see the processes.
- **Change:** qualify both sentences with "With tenter's namespaces layer".

Nothing else holds up. I built no breaking case for F9's re-setting of the gate's variables inside tenter, and F11's sentence matches tenter's code.

Tool calls (2 of 6):
1. Grepped and read `internal/envconfig`, which my context lacked, to see whether env module values are documented as secrets now that they land in `env`'s argument list. They are not.
2. Read tenter's `child_linux.go`, `supervise_linux.go` and `cli/doc.go` spans, to check F11's sentence about the process group.

I created no throwaway repositories.
