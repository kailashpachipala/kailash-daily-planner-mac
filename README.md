# Daily Planner — Sarvam Telugu Voice Coach

**Sarvam Year-End Hackathon track:** Stop Procrastinating  
**Live planner:** https://muse.ai/s/kailash-s-daily-planner-xpxi6xw8pmhcnxx/O1TumO7rG7JtW3II4QbUbHjYAhm2UOdSd-JQaOtOlcI  
**Submission code:** `index.html` in this repository/package

> Important: deploy this package’s `index.html` as the live demo for judging, because it contains the Sarvam voice layer. The Muse link above is the live Daily Planner app; verify that the deployed submission URL shows the “Sarvam AI • Telugu Voice Coach” panel before final submission.

## Problem

People procrastinate when planning feels like typing, translating, and organising in a second language. Many Telugu speakers think and speak naturally in Telugu, but most planner apps expect English text entry. That small friction is enough to delay the first step.

## Solution

Daily Planner — Sarvam Telugu Voice Coach lets the user speak one task or intention in Telugu, see the transcript, save it into today’s plan, and hear an encouraging Telugu voice reply. The goal is not a bigger planner; it is removing the friction before the first action.

## Features

- Today, Calendar, Projects, Achievements, Money and Insights planner tabs
- Tasks, reminders, habits, water tracking, daily intention and notes
- **Sarvam Saaras speech-to-text:** record Telugu audio in the browser and transcribe with `saaras:v3`, `language_code: te-IN`
- Save the transcript as today’s task or today’s intention using the planner’s existing local storage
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
5. Check/edit the transcript, then **Add transcript as today’s task** or **Save as today’s intention**.
6. Tap **Hear Bulbul reply** for the Telugu voice response.

For microphone access on a deployed site, use HTTPS (or localhost).

## Honest build note

The Daily Planner base app existed before this hackathon submission. For the Sarvam Year-End Hackathon, the Sarvam Telugu Voice Coach layer was added: Saaras Telugu transcription, saving voice input into the planner, and Bulbul Telugu voice replies. No Sarvam API key is committed in this package.
