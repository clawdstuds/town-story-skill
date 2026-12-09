# town-story-skill

Turn one idea into a full plan for a short "In this town..." story video.

Give Claude a town rule. Get back character sheets, a timed script, a shot list, captions, and an optional voiceover script, ready for vertical video (TikTok, Reels, Shorts).

## Quick start

1. Download or clone this repo.
2. Copy the folder into your Claude Code skills directory, for example `~/.claude/skills/town-story-skill`.
3. Ask Claude something like:

> Write a town story where nobody can say goodbye until the clock finishes chiming.

## Example output

Rule and twist from [examples/sample-story-2.md](examples/sample-story-2.md):

> **Rule:** In this town, nobody says goodbye until the clock finishes chiming.
> **Twist:** The clock was stuck for years. Lila's early goodbye finally started it.

Captions, in order:

1. No goodbyes until chime
2. Forty letters. No time.
3. She waves early
4. Everyone waits for the chime
5. Ozzy checks. Slowly.
6. Stuck for years
7. Finally

The full example has character sheets, a 40-second script, a shot list, and a voiceover script.

## What you get

| Output | Template |
|--------|----------|
| Character sheets (one per character) | [templates/character-sheet.md](templates/character-sheet.md) |
| Timed script | [templates/script.md](templates/script.md) |
| Shot list with captions | [templates/shot-list.md](templates/shot-list.md) |
| Voiceover script (optional) | [templates/voiceover.md](templates/voiceover.md) |

## How stories are built

Every story has five parts: **rule, setup, escalation, twist, button**. The twist reuses the rule and changes what it means. `SKILL.md` has the full structure, writing rules, timing for 20 to 45 second stories, and a checklist.

## Repo layout

```
SKILL.md                    the skill itself
templates/                  character sheet, script, shot list, voiceover
examples/                   two complete sample stories
LICENSE                     MIT
```

## Scope

This skill plans the story. It does not render video.

## Origin and license

Written from scratch. It does not include or copy any purchased material.

Licensed under the MIT License. See [LICENSE](LICENSE).
