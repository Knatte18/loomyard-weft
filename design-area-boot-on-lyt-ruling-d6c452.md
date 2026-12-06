# Decision for area-boot-on-lyt: Keep the narrowing. The area grants no write on ~/.claude, ~/.claude-account<n> or ~/.claude.json, because area sessions keep their Claude config under the hub through accountLaunch, and the area contract refuses write on host-read files outside the hub.

`area-boot-on-lyt-ruling-d6c452` · Note · enhancement

The arbiter of run area-boot-on-lyt ruled finding F1 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: Keep the narrowing. The area grants no write on ~/.claude, ~/.claude-account<n> or ~/.claude.json, because area sessions keep their Claude config under the hub through accountLaunch, and the area contract refuses write on host-read files outside the hub.

Follow-up, which the run does not wait on: The F3 subtest TheShortcutFromAHostShellIsNotRefusedAsAHostVerb in TestArea has not run yet. This kernel has Landlock ABI 3 and the test needs ABI 9. Run lym gate test --tier 2 ./internal/areacli on a host with ABI 9 to confirm that lym s is not refused over an area hub and does not hang at attach.
