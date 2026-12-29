# Sarvam Year-End Hackathon — final submission copy

Deadline: **12:00 AM IST, 30 Dec 2026**. Submit well before midnight and save a screenshot/confirmation.

## Fields

**Project name:** Daily Planner

**Track:** Open Initiative

**Problem statement:**  
My Daily Planner helps organise the day — tasks, habits, calendar, projects, money and notes in one place. The problem: adding a task usually means typing in English, so small plans are forgotten before they are saved. For Telugu speakers, speaking is faster and more natural. This project adds a Telugu voice layer so one spoken sentence becomes one saved task for today, with a Telugu voice reply confirming the plan.

**Solution / description:**  
Daily Planner — Sarvam Telugu Voice Coach combines a working daily planner (tasks, habits, reminders, intention, notes, calendar, projects, money and insights) with a Sarvam voice layer. The user records Telugu speech in the browser; Sarvam Saaras (`saaras:v3`, `te-IN`) transcribes it; Sarvam-105B (`sarvam-105b`, `POST /v2/chat/completions`) turns the transcript into one clear task for today plus a short encouraging Telugu reply; the planned task can be saved into today’s plan; Sarvam Bulbul (`bulbul:v3`, `te-IN`, speaker `shubh`) speaks the Telugu reply. The design is intentionally simple: one spoken sentence becomes one visible action for today.

**Sarvam products used:** Sarvam-105B and Sarvam Cowork for brainstorming and building the first step of the project. Integrated in code: Saaras speech-to-text (`saaras:v3`), Sarvam-105B chat (`sarvam-105b`), Bulbul text-to-speech (`bulbul:v3`).

**Live link:** https://muse.ai/s/kailash-s-daily-planner-xpxi6xw8pmhcnxx/O1TumO7rG7JtW3II4QbUbHjYAhm2UOdSd-JQaOtOlcI

**Live-demo check before submitting:** Use a deployed URL for this package’s `index.html` if the Muse planner link does not show the “Sarvam AI • Telugu Voice Coach” panel. Judges must be able to see the Sarvam panel in the live demo and in the public code.

**GitHub repo:** https://github.com/kailashpachipala/kailash-daily-planner-mac (must be public before submitting; submission files: `index.html`, `README.md`, `SUBMISSION.md`, `LINKEDIN_POST.md`, `BUILD_NOTES.md`)

**Demo video:** `<paste 60–90 second demo video URL>`

**Team members:** `<paste names exactly as registered on Luma>`

**Registered email:** `<use the same email used on Luma>`

## 60–90 second demo script

1. Open the planner and show the Sarvam Telugu Voice Coach panel.
2. Say in Telugu: “ఈరోజు నేను ఒక గంట చదవాలి” (Today I should study for one hour).
3. Show the Saaras transcript.
4. Tap **Plan with Sarvam-105B** and show the one clear planned task + Telugu reply.
5. Tap **Add 105B task to today** and show it in Today’s plan.
6. Tap **Hear Bulbul reply** and play the Telugu response.
7. End with: “One Telugu sentence becomes today’s first action.”

## Final checklist

- [ ] Registered Luma email used everywhere
- [ ] Public GitHub repo pushed; README visible
- [ ] No API key or secret in repo
- [ ] Live demo opens and shows Sarvam panel
- [ ] Mic works on HTTPS/localhost; Saaras transcript tested with own key
- [ ] Sarvam-105B plan returns TASK + REPLY lines
- [ ] Bulbul reply plays
- [ ] Demo video link works without login
- [ ] Leaderboard update sent (points only; not final submission)
- [ ] Product-feedback form submitted
- [ ] LinkedIn post published and added through Sarvam social-post form
- [ ] Final Discord submission completed before 12:00 AM IST, 30 Dec 2026
- [ ] Confirmation screenshot saved

## Honest note for judges

The Daily Planner base app existed before the hackathon. The Sarvam Telugu Voice Coach layer — Saaras transcription, Sarvam-105B planning, voice-to-task/intention saving, and Bulbul Telugu replies — was added for this Sarvam submission.
