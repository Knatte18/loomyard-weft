# A tented task cannot commit on a hub whose host git policy is not approved

`tenting-git-policy-missing` · Note · bug

Found in docs/research/area-trial-sandboxes-round-3.md. On cs and sbone the host git policy dir under tenter-git/<hub id> did not exist, every tented commit was refused, and the handoff check re-prompted the writer in a loop. It held each hub for under two hours. Decide whether turning the switch on should refuse or install the policy for approval.