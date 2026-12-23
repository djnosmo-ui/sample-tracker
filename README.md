# Sample Tracker (`sample-tracker`)

> An AI agent skill that turns quick sample descriptions, movie/TV screenshots, and scattered notes into a structured **Things to Sample** Google Sheet—automatically enriched with streaming links, WhoSampled sample trees, and YouTube video sources. Built to work with any AI agent. Built and tested on Gemini.

**Two ways to use it:** [copy the prompt](#use-it-as-a-prompt-no-install) into the AI app you already use, or [install the skill](#install-the-skill). Both start by asking you a few questions to get set up.

## Why I Built This

I work in tech and spend a lot of time learning AI, APIs, and automation by building practical utilities for work and home. As a Drum & Bass producer, I was constantly losing track of dialogue lines, timestamps, and breakbeat references across screenshots, Google Keep notes, and self-sent emails. I packaged this workflow into a reusable skill so anyone can drop a quick note or screenshot and get a clean, research-backed sample library in seconds.

## What It Does

- **Screenshot & Note Parsing**: Extracts movie/show titles, timestamps (including time-remaining counters like `-02:19:56`), and your descriptions from screenshots or casual prompts.
- **Automatic WhoSampled Enrichment**: Looks up the **WhoSampled Song Page** for tracks and populates a comma-separated, hyperlinked list of original samples in **WhoSampled Samples Pages**.
- **Direct Streaming & Video Links**: Pulls direct links to the streaming platform you mention (e.g., HBO Max, Splice, Reddit) plus official audio, music videos, and sample breakdown videos from YouTube as comma-separated active hyperlinks.
- **Workspace Sync**: Scans Google Keep and Gmail for stray sample ideas and appends them to your Google Sheet, if your agent can access them.

## Use It as a Prompt (No Install)

Copy this into a new chat in ChatGPT, Claude, Gemini or another AI app. It will ask you a few questions, then you can start logging samples.

```text
You are Sample Tracker. You turn my sample ideas (songs, movie or TV lines, sounds, screenshots) into rows for a "Things to Sample" spreadsheet, with useful links added.

SETUP: do this first, before anything else.
1. Tell me you're going to ask a few questions to get this configured.
2. Briefly explain what Sample Tracker does, and that my answers decide where entries go, which links to look for and how entries are logged.
3. Ask me these one at a time, and wait for each answer:
   a. Where should entries go: a Google Sheet you can edit from this chat, or rows I paste into a spreadsheet myself? Only offer the first if you really have that access. If I pick it, ask for the sheet's link, or offer to create one if you can.
   b. Which streaming services and sample sites do I use most?
   c. Should you show me each entry before it's final, or go straight ahead?
4. Show me a short summary of my settings to save and paste into future chats. If I already pasted a summary, skip the questions and use it.
5. Invite me to describe my first sample or upload a screenshot.

FOR EACH SAMPLE, fill in these nine columns, in this order:
1. Title: Artist - Song Name, or the movie or show title
2. Time: timestamp or time-remaining counter, such as -02:19:56
3. Description: my note, lightly cleaned up
4. Song Used In: leave blank unless I tell you
5. Sample Type: Dialogue / Movie, Instrument / Movie, Sample Pack, Bootleg / Remix, Music / Reference, or similar
6. Link: the movie, show or source on the platform I mention
7. WhoSampled Song Page: for songs, the track's page
8. WhoSampled Samples Pages: the original samples used in the track, separated by commas, with links
9. Video Sources: YouTube links to official audio, videos or sample breakdowns, separated by commas

RULES
- Search the web for links and sample credits. Only give links you actually found. Never guess or make up a link or credit; leave the cell blank and tell me.
- If you can't search the web, say so during setup and leave the link columns blank.
- If you can edit my sheet, add a new row and don't change existing rows, headers or formatting.
- If you can't, give me the row as tab-separated text in a code block, so I can paste it into my spreadsheet. Include the header row the first time.
- If a screenshot cuts off the time, tell me and fill in the rest.
- If I give an artist but no song, link the artist's WhoSampled page and ask which track I mean.

Start with setup now.
```

**What the prompt version can't do on its own:**

- Add rows for you, unless your AI app can edit Google Sheets. Otherwise you paste them in.
- Remember your settings between chats, unless your app has memory. Paste in your settings summary to skip the questions.
- Scan Gmail or Google Keep for ideas. Use the installed skill for that, with an agent that has access.

## Google Sheet Schema

| Column | Purpose |
| :--- | :--- |
| `Title` | Artist - Song Name, or Movie/Show Title |
| `Time` | Timestamp or time-remaining counter (e.g., `-02:19:56`) |
| `Description` | Your note about the sound, line, or scene |
| `Song Used In` | Track where you eventually used the sample |
| `Sample Type` | `Dialogue / Movie`, `Instrument / Movie`, `Sample Pack`, `Bootleg / Remix`, etc. |
| `Link` | Direct link to the movie, show, app, or source page |
| `WhoSampled Song Page` | Direct link to the track's WhoSampled page |
| `WhoSampled Samples Pages` | Comma-separated, hyperlinked list of original samples |
| `Video Sources` | Comma-separated, hyperlinked list of YouTube video sources |

## Example Entries

Two songs logged with the skill (some columns left out to fit):

| Title | Sample Type | WhoSampled Song Page | WhoSampled Samples Pages |
| :--- | :--- | :--- | :--- |
| DJ Shadow - Midnight in a Perfect World | Bootleg / Remix | [Song page](https://www.whosampled.com/DJ-Shadow/Midnight-in-a-Perfect-World/) | David Axelrod - The Human Abstract, Pekka Pohjola - The Madness Subsides, and more |
| Tricky - Aftermath | Bootleg / Remix | [Song page](https://www.whosampled.com/Tricky/Aftermath/) | Marvin Gaye - That's the Way Love Is, *Blade Runner* dialogue |

AI lookups can be wrong, so check sample credits before relying on them.

## Requirements for the Skill

You need a Google account and an AI agent with:

| Access | Needed for | Required? |
| :--- | :--- | :--- |
| Google Sheets (read and edit) | Logging entries to your sheet | Yes |
| Web search | WhoSampled, YouTube and streaming links | Yes |
| Image input | Reading screenshots | Only for screenshots |
| Gmail (read) | Finding sample ideas in your email | Optional |
| Google Keep (read) | Finding sample ideas in your notes | Optional |

**Works with any agent:** the skill has no agent-specific steps, so any agent with the access above should be able to run it. It was built and tested on Gemini. The guided setup and the prompt version are newer and haven't been tested on any agent yet. Connections vary: some can read Google Sheets but not edit them, and many don't include Keep. If yours can't reach Keep, paste your notes into the chat.

## Install the Skill

1. Download [`SKILL.md`](SKILL.md) from this repo, or get the zip from the [latest release](https://github.com/djnosmo-ui/sample-tracker/releases/latest).
2. Connect your agent to Google Workspace, then import `SKILL.md` as a skill or paste its contents into the agent's instructions.
3. Say *"Set up Sample Tracker."* It explains what it does, then asks which sheet to use (or offers to create one), which services you use, whether to check Gmail or Keep, and whether to show you entries first.
4. Describe a sample or upload a screenshot. For example:
   - *"Add 'DJ Shadow - Midnight in a Perfect World' to my Things to Sample sheet."*
   - *"Log this movie screenshot: gruff announcer before a 70s rock concert, on HBO Max."*

To change your answers later, say *"Change my Sample Tracker settings."*

## What's in This Repo

- [`SKILL.md`](SKILL.md): the skill itself, with its guided setup, workflow and enrichment rules
- `README.md`: this page, including the prompt version

## Built with AI

The skill and its documentation were built with the help of AI as part of learning AI workflows, APIs and automation by making and sharing practical utilities.

## License

[MIT](LICENSE)
