# Build notes — Daily Planner · Sarvam Telugu Voice Coach

Sarvam Year-End Hackathon · Track: **Stop Procrastinating** · Deadline: 12:00 AM IST, 30 Dec 2026

This file lists every text file in the submission/repo, what each one does, how the project was built, and the skills/tools actually used. Nothing is claimed here that is not in the code or the build history.

## Sarvam products actually integrated in code (3)

1. **Saaras speech-to-text** — `POST https://api.sarvam.ai/speech-to-text`, multipart audio, `model=saaras:v3`, `language_code=te-IN`.
2. **Sarvam-105B chat** — `POST https://api.sarvam.ai/v2/chat/completions`, `model=sarvam-105b`; turns the Telugu transcript into one clear task for today (`TASK:` line) plus one short encouraging Telugu reply (`REPLY:` line).
3. **Bulbul text-to-speech** — `POST https://api.sarvam.ai/text-to-speech`, `model=bulbul:v3`, `language_code=te-IN`, speaker `shubh`; speaks the Telugu reply.

All three calls use the header `api-subscription-key` with the **user's own pasted API key**, stored only in that browser's `localStorage`. No API key or secret is committed in any file.

**Not claimed:** Sarvam Cowork or any other Sarvam product is **not** integrated in this code and is not claimed as used. Only Saaras, Sarvam-105B and Bulbul above are integrated.

## Every text file in the submission / repo

### Submission package (repo root)

| File | What it does |
|---|---|
| `index.html` | The live submission app: full Daily Planner (Today, Calendar, Projects, Achievements, Money, Insights) plus the Sarvam Telugu Voice Coach panel — record Telugu, Saaras transcript, **Plan with Sarvam-105B**, add the 105B task to today, hear the Bulbul Telugu reply. Single self-contained HTML/CSS/JS file; planner data in browser `localStorage` (`kailash-planner-v2`). |
| `README.md` | Project overview for judges: problem, solution, features, the three Sarvam integrations with exact endpoints/models, how to run locally, honest build note. |
| `SUBMISSION.md` | Final-submission copy: project name, track, problem statement, description, Sarvam products, live/repo links, 60–90s demo script, final checklist, honest note for judges. |
| `LINKEDIN_POST.md` | Ready-to-post LinkedIn text (live link first, tags `@SarvamAI @SarvamForDevs`, `#SarvamYearEndHackathon`). |
| `BUILD_NOTES.md` | This file: full file inventory, build history, skills/tools actually used. |

### Existing Daily Planner repo files (same repository)

| File | What it does |
|---|---|
| `app/index.html` | Mac desktop (Electron) copy of the Daily Planner app UI — the planner as packaged in the DMG. This is the pre-hackathon planner base; it does not contain the Sarvam panel (that is in root `index.html`). |
| `main.js` | Electron main process: creates the planner window (1200×860) and loads `app/index.html`. |
| `package.json` | Electron app metadata and build config: app id `com.kailash.dailyplanner`, product name “Kailash Daily Planner”, `electron-builder --mac dmg` script. |
| `.github/workflows/build-dmg.yml` | GitHub Actions workflow that builds the macOS DMG installer for the planner. |

## Build history (honest timeline)

- **6 Dec 2026** — Daily Planner app built (Muse web artifact `kailash-s-daily-planner`): 6 tabs (Today → Calendar → Projects → Achievements → Money → Insights), tasks, habits, water, reminders, intention, notes, projects tracker, money, achievements, insights; automatic live dates; no example/placeholder recommendation text.
- **6–7 Dec 2026** — Mac DMG version built from the same planner (`app/index.html` + `main.js` + `package.json` + `.github/workflows/build-dmg.yml`, Electron + electron-builder via GitHub Actions); name setup (“What's your name?” + Change name) added 7 Dec.
- **15 Dec 2026** — Offline single-file HTML copy of the app planner prepared for download (browser-local storage, backup/restore to move entries).
- **28 Dec 2026** — Shareable live app link published: https://muse.ai/s/kailash-s-daily-planner-xpxi6xw8pmhcnxx/O1TumO7rG7JtW3II4QbUbHjYAhm2UOdSd-JQaOtOlcI
- **29 Dec 2026 (hackathon)** — Sarvam Telugu Voice Coach layer added to the submission `index.html`: Saaras Telugu transcription, Sarvam-105B planning into one clear task, saving the planned task/transcript into the planner, and Bulbul Telugu voice replies. README, SUBMISSION, LINKEDIN_POST and these BUILD_NOTES written for the submission.

Honest note: the Daily Planner base existed before the hackathon. The Sarvam layer (Saaras + Sarvam-105B + Bulbul) was added for this Sarvam Year-End Hackathon submission.

## Skills / tools actually used

- **Muse web artifact builder** — built and iterated the Daily Planner app artifact (tabs, storage, name setup, layout fixes).
- **Electron + electron-builder + GitHub Actions** — packaged the planner as a macOS DMG (`main.js`, `package.json`, `.github/workflows/build-dmg.yml`).
- **GitHub connector / MCP push** — pushed submission files to the `kailashpachipala/kailash-daily-planner-mac` repository.
- **Browser** — checked the official Sarvam hackathon page/FAQ (deadline, tracks, points, submission rules) and Sarvam API documentation (endpoints/models).
- **Node syntax check** — extracted the inline script from `index.html` and ran `node --check` to verify JavaScript syntax; endpoint/model grep and secret scan run over the package.
- **Plain HTML/CSS/JavaScript** — the submission app itself: no framework, `MediaRecorder` for mic capture, `fetch` for the three Sarvam API calls, `localStorage` for planner data and the user's own API key.

No other Sarvam product, framework, or paid service is claimed as used in building this submission.
