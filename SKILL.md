---
name: sample-tracker
description: Automatically log music, movie, TV, and video samples into a Google Sheets "Things to Sample" tracker. Use when the user describes a sample idea, uploads a screenshot of a movie/show/timestamp, mentions wanting to sample a song or sound, asks to update their sample tracker with WhoSampled and YouTube video links, or asks to set up or reconfigure the tracker.
---

# Sample Tracker

Automatically capture, enrich, and log music, movie, TV, and audio sample ideas into a structured Google Sheet so the user only needs to describe the entry or drop a screenshot.

## First Run: Guided Setup

Run this before logging anything if you don't have the user's Sample Tracker settings, or when they ask to change them. If they opened with a sample idea, keep it and log it once setup is done.

1. **Say what's coming.** Tell the user you're going to ask them a few questions to get the tracker configured.
2. **Explain briefly.** Say that Sample Tracker turns descriptions and screenshots into rows in a Google Sheet, with streaming, WhoSampled and YouTube links added. The configuration tells you which sheet to use, where to look for ideas, and how they like entries logged.
3. **Ask these one at a time**, waiting for each answer. Offer the default so they can just say "yes".
   1. Do you already have a "Things to Sample" sheet, or should I create one? (If they have one, ask for its link. If you can't create or edit sheets, say so and offer rows they can paste in.)
   2. Which streaming services and sample sites do you use most? (Default: ask each time it isn't clear.)
   3. Should I look for sample ideas in Gmail or Google Keep when you ask? (Default: no. Only offer the ones you can access.)
   4. Should I add rows straight away, or show you each one first? (Default: show first.)
4. **Confirm.** Check that the sheet has the nine columns listed under Workflow. Ask before changing an existing sheet's headers. Then show a short "Sample Tracker settings" summary and save it to memory if you can. If you can't, ask the user to keep the summary and paste it into new chats.
5. **Start.** Invite them to describe their first sample or drop a screenshot.

## When to Use

- The user describes a sound, quote, dialogue line, instrument, or track they want to sample.
- The user uploads a screenshot of a streaming app, movie, TV show, or video player showing a title and timestamp or time remaining.
- The user asks to scan notes or emails for sample ideas and add them to their tracker.
- The user adds a song or artist to remix or bootleg and needs original sample credits and video links.

## Workflow

1. **Extract Core Entry Details**
   - Identify the **Title** (Artist - Song Name for music, or Movie/Show Title for visual media).
   - Extract the **Time** (timestamp or time-remaining counter such as `-02:19:56`) from text or screenshots.
   - Capture the user's **Description** verbatim or concisely cleaned up.
   - Classify the **Sample Type** (e.g., `Dialogue / Movie`, `Instrument / Movie`, `Sample Pack`, `Bootleg / Remix`, `Music / Reference`).

2. **Enrich with External Links Automatically**
   - **Link**: Find the direct link to the movie, show, or source on the platform mentioned by the user (e.g., HBO Max, Splice, Reddit).
   - **WhoSampled Song Page**: For songs or artists, search WhoSampled (and other sample databases if needed) and add the direct song page URL. If the user specifies a particular sample, link directly to that sample's page.
   - **WhoSampled Samples Pages**: List all confirmed original samples (Artist - Song Title) as a comma-separated list with active hyperlinks to their WhoSampled pages.
   - **Video Sources**: Search YouTube for official audio, music videos, or sample breakdown videos and add them as a comma-separated list with active hyperlinks.

3. **Append to the Google Sheet**
   - Use the target spreadsheet with columns: `Title | Time | Description | Song Used In | Sample Type | Link | WhoSampled Song Page | WhoSampled Samples Pages | Video Sources`.
   - Leave `Song Used In` blank unless the user specifies where the sample was used.
   - Preserve existing headers, formatting, and rows.

## Gotchas

- Always include active hyperlinks inside comma-separated lists when multiple WhoSampled sample pages or YouTube video sources exist.
- If a screenshot cuts off the timestamp, explicitly tell the user and record the remaining visible details until they provide the time.
- If only an artist name is given without a song title, link to the artist's WhoSampled page and note notable era examples until the user specifies a track.
