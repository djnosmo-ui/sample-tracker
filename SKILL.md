---
name: sample-tracker
description: Automatically log music, movie, TV, and video samples into a Google Sheets "Things to Sample" tracker. Use when the user describes a sample idea, uploads a screenshot of a movie/show/timestamp, mentions wanting to sample a song or sound, or asks to update their sample tracker with WhoSampled and YouTube video links.
---

# Sample Tracker

Automatically capture, enrich, and log music, movie, TV, and audio sample ideas into a structured Google Sheet so the user only needs to describe the entry or drop a screenshot.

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
