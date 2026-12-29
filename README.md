# Daily Planner — Sarvam Telugu Voice Coach

**Sarvam Year-End Hackathon track:** Open Initiative  
**Live planner:** https://muse.ai/s/kailash-s-daily-planner-xpxi6xw8pmhcnxx/O1TumO7rG7JtW3II4QbUbHjYAhm2UOdSd-JQaOtOlcI  
**Submission code:** `index.html` in this repository/package

> Important: deploy this package’s `index.html` as the live demo for judging, because it contains the Sarvam voice layer. The Muse link above is the live Daily Planner app; verify that the deployed submission URL shows the “Sarvam AI • Telugu Voice Coach” panel before final submission.

## Problem

People procrastinate when planning feels like typing, translating, and organising in a second language. Many Telugu speakers think and speak naturally in Telugu, but most planner apps expect English text entry. That small friction is enough to delay the first step.

## Solution

Daily Planner — Sarvam Telugu Voice Coach lets the user speak one task or intention in Telugu, see the transcript, use Sarvam-105B to turn it into one clear task for today, save it into today’s plan, and hear an encouraging Telugu voice reply. The goal is not a bigger planner; it is removing the friction before the first action.

## Features

- Today, Calendar, Projects, Achievements, Money and Insights planner tabs
- Tasks, reminders, habits, water tracking, daily intention and notes
- **Sarvam Saaras speech-to-text:** record Telugu audio in the browser and transcribe with `saaras:v3`, `language_code: te-IN`
- **Sarvam-105B planning:** send the transcript to `sarvam-105b` chat completions and get one clear task for today plus one short encouraging Telugu reply
- Save the Sarvam-105B task, or the raw transcript, as today’s task/intention using the planner’s existing local storage
- **Sarvam Bulbul text-to-speech:** generate and play a Telugu reply with `bulbul:v3`, `language_code: te-IN`, speaker `shubh`
- Backup/restore for planner data
- No API key in the code: each user pastes their own Sarvam API key; it is stored only in that browser’s `localStorage`

## Sarvam integration

### Saaras — speech to text

The browser records audio with `MediaRecorder`, then sends multipart form data:

```http
POST https://api.sarvam.ai/speech-to-text
api-subscription-key: <user's own key>

file=<recorded Telugu audio>
model=saaras:v3
language_code=te-IN
```

The returned transcript is shown in an editable text box before saving, so the user stays in control.

### Sarvam-105B — planning

The **Plan with Sarvam-105B** button sends the Telugu transcript to Sarvam-105B:

```http
POST https://api.sarvam.ai/v2/chat/completions
api-subscription-key: <user's own key>
Content-Type: application/json

{
  "model": "sarvam-105b",
  "messages": [
    {"role": "system", "content": "Turn the Telugu transcript into exactly two lines: TASK: one clear small task for today in simple Telugu; REPLY: one short encouraging Telugu sentence."},
    {"role": "user", "content": "<Telugu transcript>"}
  ],
  "temperature": 0.3,
  "max_tokens": 300
}
```

The full 105B output is shown in the panel. The `TASK:` line fills the planned-task box (editable, then **Add 105B task to today** saves it into the planner), and the `REPLY:` line fills the Bulbul reply box so Bulbul can speak it.

### Bulbul — text to speech

```http
POST https://api.sarvam.ai/text-to-speech
api-subscription-key: <user's own key>
Content-Type: application/json

{
  "text": "బాగుంది! ఈ పని ఈరోజే పూర్తి చేద్దాం.",
  "model": "bulbul:v3",
  "language_code": "te-IN",
  "speaker": "shubh"
}
```

The returned base64 WAV audio is played in the browser.

## Run locally

1. Open `index.html` in a modern browser, or serve the folder with any static server.
2. Allow microphone access when recording.
3. Paste your own Sarvam API key in the Sarvam panel and tap **Save key in browser**.
4. Tap **Record Telugu**, speak one clear task, then tap **Stop recording**.
5. Check/edit the transcript, then tap **Plan with Sarvam-105B**.
6. Check the 105B planned task, tap **Add 105B task to today** (or save the raw transcript as task/intention).
7. Tap **Hear Bulbul reply** for the Telugu voice response.

For microphone access on a deployed site, use HTTPS (or localhost).

## Honest build note

The Daily Planner base app existed before this hackathon submission. For the Sarvam Year-End Hackathon, the Sarvam Telugu Voice Coach layer was added: Saaras Telugu transcription, Sarvam-105B planning into one clear task, saving voice input into the planner, and Bulbul Telugu voice replies. Sarvam-105B and Sarvam Cowork were used for brainstorming and building the first step of the project. Integrated in code: Saaras, Sarvam-105B and Bulbul. No Sarvam API key is committed in this package.
