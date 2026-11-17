# Pioneer

A USMLE Step 1 study toolkit. Two skills that feed each other: Scout finds the gaps, Seeker schedules the fixes.

## Skills

### Seeker — review planner
Reads a Google Sheet of missed-question topics, builds study blocks from study times given in chat, mixes in spaced reviews of completed topics, writes the blocks to a Google Calendar, and color-codes the sheet by status. On request it also maps the sheet's topics onto the Step 1 blueprint and proposes condensing rows that cover the same material, for approval row by row.

Say: "plan my week", "morning plan", "I have an extra hour", "1E 2M 3H 4X" (ratings), "skip block 2", "condense my spreadsheet".

Row colors in the sheet:

| Color | Means |
|---|---|
| White | never studied |
| Yellow | scheduled this week (first-time study, or a review) |
| Green | last rated Easy or Medium |
| Red | last rated Hard, or overdue |
| Purple | possible duplicate — confirm or reject |
| Grey | folded into another row by a condense pass |

### Scout — practice question generator
Turns pasted take-home points or an attached notes file into USMLE-style vignette MCQs, renders them as an interactive quiz or flashcards, flags places where the notes conflict with board teaching, and tracks strong and weak topics. Weak topics can be handed to Seeker's sheet for scheduling.

Say: "make questions", "quiz me", "15 hard MCQs on this", or just paste notes.

## Setup

Both Google connectors must be enabled for Seeker:

- **Google Sheets** — reads and writes the study sheet
- **Google Calendar** — writes study blocks to one named calendar only

Seeker runs its own setup the first time it's used: it finds the study sheet, adds the tracking columns and the Availability, Log and Settings tabs, and records the calendar ID. The sheet link lives in a `Sheet URL:` line near the top of `skills/seeker/SKILL.md`.

Scout needs no setup or connectors.

## Sharing this plugin

Before sending it to anyone else, remove the `Sheet URL:` line from `skills/seeker/SKILL.md`. It points at a personal study sheet, and Seeker will ask the new user for their own link if the line is absent.
