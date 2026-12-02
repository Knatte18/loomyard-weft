# Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy

`hub-event-writers` · Task · feature, config, reconcile, dobby, loom, tender, shed, creel, batten, orch, heddle · draft

Decision record: [Sketch](decision-hub-event-writers.md)

Depends on: [`hub-event-record`](design-hub-event-record.md), [`heddle-renders-board-policy`](design-heddle-renders-board-policy.md)

Filed from the Sketch `intake-under-full-autonomy`.

Takes: hub-event-record's hubevents.Append and the board's why payload key; dobby-intake-triage's intake start, conclusion and triage-line sites; board-policy's text where heddle-renders-board-policy leaves it, which may be heddle's shipped layer (internal/heddleengine/board-policy.md) rather than plugins/ly/skills/board-policy/SKILL.md: D12's Tasks exception and its Review criterion then read at that place.
Delivers: D9's bullets hub-event-record leaves: one event per changed key with key, old and new value, layer and actor from configcli's set, unset and editor save, and from hubreconcile's walk and the dobby's reinterpretations at their call sites, configengine importing no hubevents; events with an optional --why flag from lym loom circling continue and accept, decision add (its --rationale as the why) and replace, lym loom resume, a goto, lym tender's hold and its lift, and lym batten cancel; the dobby's events for a run start, a landing it notices, a halt once per halt with its settle stamp, a chase, a severe post, an intake start and conclusion, and a triage line, wired through beamcli's dobby deps; the settlements recorded through internal/sheddriver/settle.go; a creel post to <shortname>:SLACK with the entry read from its opening words. D7 whole in contracts/orchrole/role-autonomy.md: the triage rule for a [dobby triage] line from <shortname>:DOBBY, the class 2 sentence naming the exception, and a why on every settling, board and config call under autonomy. D12 whole: the glossary's intake agent, event record and task lines, and board-policy's Tasks exception pointing to the Full autonomy rules.
Exports: nothing new.

The part changes these packages:

- internal/configcli (about 160 changed lines)
- internal/hubreconcile (about 60 changed lines)
- internal/dobbyengine (about 280 changed lines)
- internal/beamcli (about 60 changed lines)
- internal/loomcli (about 180 changed lines)
- internal/tendercli (about 60 changed lines)
- internal/sheddriver (about 40 changed lines)
- internal/creelengine (about 60 changed lines)
- internal/battencli (about 80 changed lines)
- contracts/orchrole (about 60 changed lines)
- internal/heddleengine (about 5 changed lines)
- plugins/ly/skills/board-policy (about 8 changed lines)
