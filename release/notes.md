# v1.1.0: Identify a song from almost anything

## Identify a song from almost anything (`v1.1.0`)

**Sample Tracker** works out the song, movie or show from almost anything you give it (streaming links, audio files, web pages, screenshots, lyrics, descriptions or scattered notes) and turns it into a structured **Things to Sample** Google Sheet, enriched with streaming links, WhoSampled sample trees, and YouTube video sources.

![A Google Sheet with example rows for A Star Is Born, DJ Shadow, Tricky and Portishead, with links to WhoSampled and YouTube](https://raw.githubusercontent.com/djnosmo-ui/sample-tracker/main/images/example-sheet.jpg)

### What's New
- **Give it anything:** paste a streaming or video link, upload an audio file, or share a web page, photo, lyric or description. It tries several ways to work out what it is, then finds the samples as before.
- **Says how sure it is:** it tells you how it made the match. If it isn't certain, it asks you to confirm or shows you the likely candidates.
- **Clear fallbacks:** if your AI app can't open links, view images or hear audio, it tells you what to give it instead.
- **Fuller rows:** sample credits found outside WhoSampled are now listed as plain text, with the source named, instead of being left out.

The sheet's nine columns haven't changed, so your existing sheet still works.

### Use It Now (No Install)

Click the copy button in the corner of the box, paste it into a new chat in ChatGPT, Claude, Gemini or another AI app, and send. It asks a few setup questions, then you can start logging samples.

```text
{{PROMPT}}
```

**What the prompt version can't do on its own:** open links, view images, hear audio or add rows to your sheet, unless your AI app can. It also can't remember your settings between chats unless your app has memory, or scan Gmail or Google Keep.

### Features
- **Works with any agent:** built for any AI agent that can edit Google Sheets and search the web.
- **Guided setup:** it asks a few questions first, such as which sheet to use and whether to show you entries before logging them.
- **Song lookup:** enter a title, a title and artist, or just an artist, or describe a song by the samples in it.
- **Scene recognition:** if a screenshot doesn't show the title or time, it tries to recognize the movie and scene. It looks up when the scene happens, and asks you for the time if it can't find a source.
- **License:** MIT.

### Tested On

The original skill was built and tested on Gemini. The prompt version was tried in Gemini in December 2026 with a Spotify link, a dead link, a YouTube movie clip, a web article, a lyric, a sample description, a screenshot, a short spoken audio file and a 40-second song clip with no title or artist tags. It got the song right from the sung words. The prompt hasn't been tested with instrumentals or live sound. The newer parts of the installed skill (guided setup, the identification step, song lookup and scene recognition) haven't been tested yet, and neither has any other agent.

**"Confirmed" can be overstated:** in one test, Gemini called a YouTube clip "Confirmed" when it had only seen the link in search results. The movie was right, but the prompt says to call that "Likely". Check a "Confirmed" match before relying on it.

Many AI apps can't recognize a song from audio alone. If yours can't, paste in the result from a music recognition app such as Shazam. AI lookups can be wrong, so check sample credits before relying on them.

### What's in the Zip
- `SKILL.md`: the skill
- `README.md`: documentation, requirements, and the prompt version
- `images/`: the example screenshot
- `LICENSE`: MIT

### Install It as a Skill Instead

Choose this if you want your agent to keep the instructions, or to check Gmail or Google Keep for sample ideas.

1. Download `sample-tracker.zip` below and unzip it.
2. Connect your agent to Google Workspace, then import `SKILL.md` as a skill or paste its contents into the agent's instructions.
3. Say *"Set up Sample Tracker"* and answer its questions.
4. Name a song, paste a link, upload a file, describe a sample, or share a screenshot.

Built with the help of AI as part of learning AI workflows, APIs, and automation.
