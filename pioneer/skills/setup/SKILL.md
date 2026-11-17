---
name: "setup"
description: "Runs first-time setup for the Pioneer study toolkit: creates my study Google Sheet and study Google Calendar, builds the sheet's tabs and tracking columns, records the settings, and saves the sheet link back into Seeker. Use for 'set up Pioneer', 'set up Seeker', 'start over', 'my sheet is gone', or when Seeker reports a missing or incomplete Settings tab."
---

# Pioneer setup

Create the two things Seeker needs (a study sheet and a study calendar), wire them together, and save the result so no later chat has to ask for them again.

Run the steps in order. Report each one in a single short line as it finishes. Don't plan any study blocks during setup — hand off to Seeker at the end.

## Step 0: check the connectors

Confirm that **Google Sheets** and **Google Calendar** are both connected. If either is missing, say which one and stop: setup cannot proceed without both.

Then check whether an existing setup is already in place, so a rerun doesn't create duplicates:
- Look for a `Sheet URL:` line near the top of the Seeker skill. If there is one, open that sheet and read its Settings tab.
- If a complete Settings tab is found, report what's already configured and ask whether to keep it, repair the missing parts only, or start fresh with a new sheet. Don't create anything until I answer.

## Step 1: create the study sheet

**The connectors cannot create a spreadsheet or a calendar** — Sheets can only read and write a spreadsheet that already exists, and Calendar can only create events, not calendars. So use the browser for creation, and fall back to asking me.

**Browser route.** Use whichever browser this session has (the built-in browser pane, or Claude in Chrome). Load that browser's own skill first if one is listed, because site permissions and sign-in behavior differ between them.

1. Open `https://sheets.new`. This creates a new untitled spreadsheet in my Google account and opens it.
2. If a Google sign-in wall appears, stop and ask me to sign in to Google in that browser myself. **Never type a Google password or a verification code.** Resume once I say I'm signed in.
3. Rename the spreadsheet to `USMLE Step 1 — Study Sheet` by clicking the title field at the top left and typing.
4. Read the page URL. The spreadsheet ID is the segment between `/d/` and `/edit`. Record both the full URL and the ID.
5. Confirm the ID works by reading the spreadsheet through the Sheets connector before going on. If the connector can't see it, the browser may have created the sheet in a different Google account than the one the connector is authorized for — say so and switch to the fallback.

**Fallback.** If the browser isn't available, hits a wall, or fails twice, stop retrying and ask me:

> Open https://sheets.new in your browser — that creates a blank sheet. Name it anything, then paste the link here.

**Then give me the link** in one line, so I can open the sheet and watch it fill in: the title and the URL.

## Step 2: create the study calendar

**Browser route.**

1. Open `https://calendar.google.com/calendar/u/0/r/settings/createcalendar`.
2. Type `USMLE Step 1` in the name field and click **Create new calendar**. Wait for the confirmation.
3. Find the new calendar's ID: either read it from that settings page under **Integrate calendar**, or call `list_calendars` on the Calendar connector and match by name. Prefer `list_calendars`, because it confirms the connector can actually see the calendar.
4. If `list_calendars` doesn't show it after a short wait, say so and use the fallback.

**Fallback.** Ask me:

> In Google Calendar, click the + next to "Other calendars" → "Create new calendar", name it "USMLE Step 1", and click Create. Tell me when it's done.

Then resolve the ID with `list_calendars`.

**Never create or modify any other calendar.** The rest of my life is on my other calendars, and a wrong write there costs far more than a misplaced study block.

**Then give me the link** in one line: the calendar name and `https://calendar.google.com/calendar/u/0/r`.

## Step 3: build the sheet

Write all four tabs through the Sheets connector.

**Topics tab** (rename the default `Sheet1`). If I already have topic rows in a sheet I pasted, keep my columns and match them by meaning; otherwise create these headers:

| Column | Note |
|---|---|
| What you need to review? | the topic |
| How do you want to review? | my method |
| Why do you want to review? | the question I missed or the gap I noticed |
| Not started / In progress / Complete | status |
| System | subject, filled in by Seeker |
| Date added | |
| Scheduled for | |
| Times reviewed | |
| Last reviewed | |
| Last rating | |
| Next review | |
| Times pushed | |
| Ran out of time | |

Freeze the header row. Set the status column to a dropdown of exactly `Not started`, `In progress`, `Complete`.

**Availability tab:** Date, Start, End, Note.

**Log tab:** Date, Blocks planned, Topics planned, Completed, Couldn't fit, Pushed.

**Settings tab:** label–value rows, in this order. Ask me for the ones marked *ask* in a single batch of questions, not one at a time.

| Label | Value |
|---|---|
| Sheet URL | from step 1 |
| Calendar name | from step 2 |
| Calendar ID | from step 2 |
| Time zone | *ask*, suggesting the one this device reports |
| Exam date | *ask*; leave blank if I don't know |
| Morning plan time | *ask*; default 6:00 am |
| Scheduled run test | filled in at step 5 |

Then add a color key to the Settings tab, as filled example cells, so the sheet explains itself: white = never studied, yellow `#FFF59D` = scheduled this week, green `#C8E6C9` = last rated Easy or Medium, red `#FFCDD2` = last rated Hard or overdue, purple `#E1BEE7` = possible duplicate.

## Step 4: save the sheet link into Seeker

This is what stops every future chat from asking for the link. Memory may be off on this account, so the sheet link lives in two places: the Settings tab (authoritative) and the Seeker skill (so Seeker can find the sheet in the first place).

- **If Seeker is installed as part of the Pioneer plugin:** a plugin's files can't be edited in place from a chat. Use the plugin authoring skill (`cowork-plugin`) to add or update the `Sheet URL:` line under Seeker's title, repackage the plugin as `pioneer.plugin`, and hand it to me with `SendUserFile`. Tell me in one line that I need to reinstall it from the card for the link to stick.
- **If Seeker is installed as a standalone skill:** propose a skill edit that adds `Sheet URL: <link>` on the line under Seeker's title.
- **If neither is possible here:** say so once and tell me to paste the sheet link at the start of a new chat, or to turn on memory in Settings so the link can be remembered.

## Step 5: scheduled run test

Check that a morning run would work, then leave nothing behind. Pioneer does not keep a recurring scheduled task for me; I set that up myself if I want it.

1. Check for an existing Seeker scheduled task. If one exists, report its schedule, whether automatic approval is on, and whether its last run succeeded. Change nothing and skip the rest of this step.
2. Otherwise ask first: "May I create a one-time test task to check that a morning run could work? I'll delete it as soon as it finishes." Test only on a yes.
3. The test runs once, a few minutes from now. Its prompt stands alone, because the run starts with no memory of this chat. It names the Seeker skill, the Sheet URL, the Calendar ID and the time zone, and says: "Seeker connection test. Read only: open the study sheet and list today's events on the Seeker calendar. Don't change the sheet or the calendar. Report whether each step worked."
4. After it runs, check whether it fired, reached the sheet and the calendar, and whether it stopped to wait for approval.
5. Delete the test task whatever the result, and confirm it's gone by listing the scheduled tasks again.
6. Record only the outcome in Settings, for example `Scheduled run test: passed 11/25`. Never record a task ID.

If everything passed, give me the full prompt to use if I set up my own daily task, and mention that its runs need automatic approval.

## Step 6: report

Close with a short summary, not a transcript:

- the sheet: title, link, how many topic rows it holds, which tabs were created
- the calendar: name, link
- the settings recorded, including time zone and exam date
- the scheduled run test result
- anything that fell back to me doing it by hand, and anything still outstanding (a plugin to reinstall, memory to turn on)

Then offer one next step: "Paste your missed-question topics into the sheet, or tell me your study times for the week and I'll plan it."

## If setup is interrupted

Setup is safe to rerun. Step 0 finds what already exists and repairs only the missing parts. Never create a second sheet or a second calendar without asking me first.
