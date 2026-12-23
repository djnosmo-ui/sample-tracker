# Sample Tracker (`sample-tracker`)

> A Gemini skill that turns quick sample descriptions, movie/TV screenshots, and scattered notes into a structured **Things to Sample** Google Sheet—automatically enriched with streaming links, WhoSampled sample trees, and YouTube video sources.

## Why I Built This

I work in tech and spend a lot of time learning AI, APIs, and automation by building practical utilities for work and home. As a Drum & Bass producer, I was constantly losing track of dialogue lines, timestamps, and breakbeat references across screenshots, Google Keep notes, and self-sent emails. I packaged this workflow into a reusable skill so anyone can drop a quick note or screenshot and get a clean, research-backed sample library in seconds.

## What It Does

- **Screenshot & Note Parsing**: Extracts movie/show titles, timestamps (including time-remaining counters like `-02:19:56`), and your descriptions from screenshots or casual prompts.
- **Automatic WhoSampled Enrichment**: Looks up the **WhoSampled Song Page** for tracks and populates a comma-separated, hyperlinked list of original samples in **WhoSampled Samples Pages**.
- **Direct Streaming & Video Links**: Pulls direct links to the streaming platform you mention (e.g., HBO Max, Splice, Reddit) plus official audio, music videos, and sample breakdown videos from YouTube as comma-separated active hyperlinks.
- **Workspace Sync**: Scans Google Keep and Gmail for stray sample ideas and appends them to your Google Sheet.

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

## Quick Start

1. Create a Google Sheet called **Things to Sample** with the nine columns above.
2. Download [`SKILL.md`](SKILL.md) from this repo, or get the zip from the [latest release](https://github.com/djnosmo-ui/sample-tracker/releases/latest).
3. Import or paste the skill into your Gemini workspace.
4. Describe a sample or upload a screenshot—for example:
   - *"Add 'DJ Shadow - Midnight in a Perfect World' to my Things to Sample sheet."*
   - *"Log this movie screenshot: gruff announcer before a 70s rock concert, on HBO Max."*

## What's in This Repo

- [`SKILL.md`](SKILL.md): the skill itself, with its workflow and enrichment rules
- `README.md`: this page

## Built with AI

The skill and its documentation were built with the help of AI as part of learning AI workflows, APIs and automation by making and sharing practical utilities.

## License

[MIT](LICENSE)
