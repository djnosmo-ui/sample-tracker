# v1.0.1: Works with more agents

## Works with more agents (`v1.0.1`)

**Sample Tracker** turns song titles, artists, sample descriptions, movie/TV screenshots, and scattered notes into a structured **Things to Sample** Google Sheet, enriched with streaming links, WhoSampled sample trees, and YouTube video sources.

### Use It Now (No Install)

Click the copy button in the corner of the box, paste it into a new chat in ChatGPT, Claude, Gemini or another AI app, and send. It asks a few setup questions, then you can start logging samples.

```text
{{PROMPT}}
```

### Features
- **Works with any agent:** built for any AI agent that can edit Google Sheets and search the web.
- **Guided setup:** it asks a few questions first, such as which sheet to use and whether to show you entries before logging them.
- **Song lookup:** enter a title, a title and artist, or just an artist, or describe a song by the samples in it.
- **Scene recognition:** if a screenshot doesn't show the title or time, it tries to recognize the movie and scene. It looks up when the scene happens, and asks you for the time if it can't find a source.
- **License:** MIT.

The original skill was built and tested on Gemini, and the prompt version was also tried there in December 2026. The newer parts of the installed skill (guided setup, song lookup, and scene recognition) haven't been tested on any agent yet. AI lookups can be wrong, so check sample credits before relying on them.

### What's in the Zip
- `SKILL.md`: the skill
- `README.md`: documentation, requirements, and the prompt version
- `LICENSE`: MIT

### Install It as a Skill Instead

Choose this if you want your agent to keep the instructions, or to check Gmail or Google Keep for sample ideas.

1. Download `sample-tracker.zip` below and unzip it.
2. Connect your agent to Google Workspace, then import `SKILL.md` as a skill or paste its contents into the agent's instructions.
3. Say *"Set up Sample Tracker"* and answer its questions.
4. Name a song, describe a sample, or upload a screenshot.

Built with the help of AI as part of learning AI workflows, APIs, and automation.
