---
name: fire-everybody
description: Use when a failure persists after a fix, the same tactic keeps failing, or the user says it is still broken after prior attempts. Reconsider the assumption and test a different explanation. Skip first-pass debugging and personnel matters.
---

# Fire everybody

Retire the failed idea. Preserve the evidence.

1. Identify the original acceptance check and the last known working state. Read the current diff, relevant logs and previous attempts. Separate user work from changes made during this task. Leave uncertain ownership untouched.
2. Stop repeating the failing tactic. Coordinate only redundant work you own within the host's permissions. The catchphrase gives no permission to terminate unrelated processes, discard files, reset Git, spend money, or contact anyone.
3. State the assumption shared by failed attempts. Pick a cheap observation that would distinguish it from a materially different explanation. Run that check before another patch. If the failure cannot be reproduced, get a trace at the boundary where expected and actual behavior first diverge.
4. Keep working pieces. Replace only the disproved part within the authorized task, respecting local brief requirements. If the user asked only for a diagnosis, present the evidence and recommended change without editing.
5. Replay the original failure and a nearby working case. If the same symptom persists, use the new evidence to choose a different test. When blocked, identify the precise missing observation and what it would decide.

Example — “Third debounce fix and it still saves twice. Fire everybody.” Count UI events, requests and writes for one click. One request and two writes moves the investigation to the server. Two requests after a remount points toward subscription cleanup. Verify a second intentional save still succeeds.
