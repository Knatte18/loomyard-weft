# Farm update refusals name a step that does not resend the update

`farm-update-refusal-wording` · Note · bug, farm

## Seen (2026-12-02)

The Code-Bouncer review of `farm-self-update` rejected it at MEDIUM at most: some of the farm server's update refusals tell the caller to start the farm again from its shortcut, and that step does not resend the update.

## Idea

Name a way forward in each update refusal that brings the farm to the caller's build.