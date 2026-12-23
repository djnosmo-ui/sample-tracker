---
name: sample-tracker
description: Automatically log music, movie, TV, and video samples into a Google Sheets "Things to Sample" tracker. Use when the user gives a song title, a title and artist, or just an artist, describes a song by the sample or samples in it, describes a sample idea, uploads a screenshot of a movie/show/timestamp, mentions wanting to sample a song or sound, asks to update their sample tracker with WhoSampled and YouTube video links, or asks to set up or reconfigure the tracker.
---

# Sample Tracker

Automatically capture, enrich, and log music, movie, TV, and audio sample ideas into a structured Google Sheet so the user only needs to name a song, describe the entry or drop a screenshot.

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
5. **Start.** Invite them to name a song, describe a sample or drop a screenshot. Mention that they can also describe a song by the samples in it.

## When to Use

- The user gives a song title, a title and artist, or just an artist.
- The user describes a song by the sample or samples in it, such as "the track that samples David Axelrod's The Human Abstract".
- The user describes a sound, quote, dialogue line, instrument, or track they want to sample.
- The user uploads a screenshot of a streaming app, movie, TV show, or video player showing a title and timestamp or time remaining.
- The user asks to scan notes or emails for sample ideas and add them to their tracker.
- The user adds a song or artist to remix or bootleg and needs original sample credits and video links.

## Finding the Song

When the entry is a song, work out which one it is before logging it. Search the web, using WhoSampled and other sample databases.

| The user gives | What to do |
| :--- | :--- |
| Title and artist | Find that track. If there are several versions or remixes with different samples, ask which one. |
| Title only | Find songs with that title. If more than one is a likely match, ask which one. |
| Artist only | List up to five of the artist's notable tracks that use samples, with the samples in each, and ask which to log. |
| One sample in the song | Find songs that use that sample. |
| Several samples in the song | Find songs that use all of them. If none do, show the closest matches and say which samples each one is missing. |

- A sample can be described loosely, such as a line of dialogue, a drum break, or "the Blade Runner speech". Work out the source first, say what you think it is, then look for songs that use it.
- When there are several possible songs, show up to five as a numbered list with artist, title, year and the matching samples. Let the user pick one, several or none.
- If a sample appears in many songs, ask for a detail such as genre, era or artist to narrow it down.
- Check alternate and foreign-language titles, since the same sample can be listed under different names.
- When there's one clear match, name it and carry on, following the user's setting for showing entries first.
- Only suggest songs and sample credits you found in a source. If nothing matches, say so and ask for another detail, such as genre, era or a lyric. Never guess.

Then log the chosen song using the workflow below.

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
- If the user gives only an artist and doesn't want to pick a track, log the artist's name as the Title with a link to their WhoSampled page.
