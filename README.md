# Genba Relay (現場リレー) · web version

AI translation and instant machine alerts for Thai–Japanese factory floors. This is the web version of our AMEICC AI Bootcamp prototype, made to run outside Claude, for example on GitHub Pages.

## What works

- Pick a person (Somchai, Niran, Tanaka or Suda) and use the app in Thai, Japanese or English
- One-tap SOS, acknowledge, repair status, work notes, tasks and the team board
- Translation between Thai, Japanese and English by [MyMemory](https://mymemory.translated.net), a free machine-translation service
- Voice input through the browser’s speech recognition (Chrome, Edge and Safari), and read-aloud
- Two tabs in the same browser update each other: open one as Somchai and one as Tanaka to watch an alert arrive

## Limits

- Data stays in this browser. Phones don’t sync with each other.
- MyMemory’s free tier allows about 5,000 characters a day per IP address, and at most 500 bytes a request. The app splits longer notes.
- AI handover summaries and questions to the machine manual need the Claude version: https://claude.ai/artifact/14JnrxWQLGEecZ56GSNNLp
- Machine translation doesn’t use the factory glossary that the Claude version’s AI follows.

## Put it on GitHub Pages

1. Create a repository and upload `index.html` and `README.md`.
2. Go to Settings → Pages, choose Branch: main, and save.
3. Open `https://<your-username>.github.io/<repository-name>/`.
