<div align="center">

<img src="assets/hero.svg" width="100%" alt="Divyansh Kumar — Technical Product Manager and AI System Architect, Team Devdoots">

<br>

<img src="assets/ticker.gif" width="100%" alt="Currently building: VyomAcre, NETRA, Sahayak, Auto Reels Studio">

<br>

<a href="https://github.com/Devdootjii?tab=repositories"><img src="https://img.shields.io/badge/repositories-16-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories"></a>
<a href="https://devdoots-vyom-acre-nine.vercel.app"><img src="https://img.shields.io/badge/VyomAcre-live-00E585?style=flat-square&logo=vercel&logoColor=white" alt="VyomAcre"></a>
<a href="https://sahayak-1hi1.onrender.com/"><img src="https://img.shields.io/badge/Sahayak-live-FE703B?style=flat-square&logo=render&logoColor=white" alt="Sahayak"></a>
<a href="https://auto-reel-maker.streamlit.app"><img src="https://img.shields.io/badge/Auto%20Reels-live-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Auto Reels"></a>
<a href="https://x.com/Devdootji"><img src="https://img.shields.io/badge/@Devdootji-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>

</div>

<img src="assets/divider.svg" width="100%" alt="">

## 01 — The one rule

> **If a student in Lucknow cannot clone it and run it tonight, it is not finished.**

That single constraint has shaped everything below. No GPU. No paid tier. No "coming soon." Every project here runs on a laptop, and every README carries a *Known limitations* section that says plainly what does not work — because that section is the reason the rest of the document is worth believing, and I do not let it go empty.

My work sits in one narrow but useful gap: **taking a technology nobody has pointed at a real problem yet, and pointing it there.** Satellite imagery for rooftop leasing. Pose estimation for distress detection. Sarvam voice agents for a government scheme nobody has explained in your language. Whisper for turning a two-hour lecture into ten postable reels. In each case the interesting part was never the model — it was the loop around it that makes it usable by a person who has never heard of the model.

<img src="assets/divider.svg" width="100%" alt="">

## 02 — Shipped

| Project | What it actually does | Stack | Status |
| :--- | :--- | :--- | :--- |
| **[Sahayak](https://github.com/Devdootjii/sahayak)** | Voice-first helpdesk for Indian government schemes — call, ask in your own language, get an answer grounded in official documents + a deterministic eligibility check | Sarvam Voice Agents · FastAPI · Python 3.12 | 🟢 live |
| **[VyomAcre](https://github.com/Devdootjii/Devdoots_VyomAcre)** | Rooftop leasing marketplace where **Google Earth Engine measures the roof from satellite imagery** instead of a broker visiting it | React 19 · FastAPI · PostgreSQL · Earth Engine · Gemini | 🟢 live |
| **[NETRA](https://github.com/Devdootjii/Devdoots_Netra)** | Turns a passive CCTV feed into an emergency engine — detects a **3-second SOS gesture**, writes a Gemini forensic report, files evidence to Drive | YOLOv8-pose · Gemini Vision · FastAPI · React 19 | 🟢 working system |
| **[Auto Reels Studio](https://github.com/Devdootjii/auto-reel-maker)** | Long video in, caption-burned 9:16 reels out — Whisper transcript, topic cuts, Hindi captions | Whisper · FFmpeg/libass · Streamlit · yt-dlp | 🟢 live |
| **[Devdoots Python Sprint](https://github.com/Devdootjii/Devdoots_Python)** | Not a tutorial repo — a working engineering org: isolated workspaces, branch standards, PR checklists, peer review | Python · Git workflow | 🟢 275 commits |
| **[vyomacre-leads](https://github.com/Devdootjii/vyomacre-leads)** | Lead capture where priority is **scored at submit time**, so nobody sorts a spreadsheet later | Serverless · Postgres | 🟢 live |
| **[VyomAcre Android](https://github.com/Devdootjii/Devdoots_VyomAcre_Android)** | Native client — every screen real Compose, no WebView wrapper | Kotlin · Jetpack Compose · Material 3 | 🟡 v4.0 |
| **[YT + Insta AutoPost](https://github.com/Devdootjii/yt-insta-autopost)** | One `queue.json` in, daily posts out — GitHub Actions uploads YouTube Shorts and Instagram Reels, replies to comments and writes its own insights report | Python · GitHub Actions · YouTube Data API · Instagram Graph API | 🟢 daily |

<img src="assets/divider.svg" width="100%" alt="">

## 03 — Five I would defend in an interview

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/card-sahayak.gif" width="100%" alt="Sahayak — waveform bars pulse while the voice helpdesk listens">

### 🗣️ Sahayak

A phone number that answers in your own language. Ask about **PM-Kisan**, **Ayushman Bharat PM-JAY** or **MGNREGA** — every fact comes from official documents, and eligibility is decided by a rules engine, not by the model.

Built for the **Sarvam AI Year-End Hackathon 2026** on Sarvam Voice Agents (Samvaad) and Document AI. It never asks for an Aadhaar number or an OTP, and a 34-question eval in four languages passes **34/34**.

![Sarvam](https://img.shields.io/badge/Sarvam%20Voice%20Agents-FE703B?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python%203.12-3776AB?style=flat-square&logo=python&logoColor=white)

**[Call it →](https://sahayak-1hi1.onrender.com/call)** · **[Dashboard →](https://sahayak-1hi1.onrender.com/)** · **[Repo →](https://github.com/Devdootjii/sahayak)**

<img src="https://img.shields.io/github/last-commit/Devdootjii/sahayak?style=flat-square&label=last%20commit&color=FE703B" alt="last commit">

</td>
<td width="50%" valign="top">

<img src="assets/card-vyomacre.gif" width="100%" alt="VyomAcre — a scan line sweeps over a rooftop on a grid">

### 🛰️ VyomAcre

India has idle rooftops. Solar, telecom and logistics need land. Between them sits a broker and a two-week site visit. VyomAcre deletes both.

An owner lists a roof in about two minutes. Earth Engine pre-screens the usable area from satellite imagery. An admin signs off. Businesses send lease requests, and the owner's phone number unlocks **only on acceptance**.

The full loop is in production: signup → list → verify → request → accept → contact unlock.

![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Earth Engine](https://img.shields.io/badge/Earth%20Engine-4285F4?style=flat-square&logo=googleearth&logoColor=white)

**[Live app →](https://devdoots-vyom-acre-nine.vercel.app)** · **[Swagger →](https://devdoots-vyomacre-y0gr.onrender.com/docs)** · **[Repo →](https://github.com/Devdootjii/Devdoots_VyomAcre)**

<img src="https://img.shields.io/github/last-commit/Devdootjii/Devdoots_VyomAcre?style=flat-square&label=last%20commit&color=00E585" alt="last commit">

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/card-netra.gif" width="100%" alt="NETRA — a pose skeleton raises its arm while a pulse ring expands">

### 👁️ NETRA

A camera records. It does not understand. NETRA makes it act.

It counts people, watches for a **sustained SOS — wrist above the shoulder, held three seconds** — and on confirmation sends a snapshot to Gemini Vision, which writes a structured forensic report: threat level, hazards, recommended action. Snapshot and report go to Drive as an evidence pack while the dashboard raises the alarm.

Runs on a webcam, a phone IP camera or an RTSP stream. No GPU. Gemini and Drive are optional — without keys it keeps detecting, it just stops filing paperwork.

![YOLOv8](https://img.shields.io/badge/YOLOv8--pose-00B4D8?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini%20Vision-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black)

**[Repo →](https://github.com/Devdootjii/Devdoots_Netra)**

<img src="https://img.shields.io/github/last-commit/Devdootjii/Devdoots_Netra?style=flat-square&label=last%20commit&color=00B4D8" alt="last commit">

</td>
<td width="50%" valign="top">

<img src="assets/card-reels.gif" width="100%" alt="Auto Reels Studio — one long bar splits into three reel clips">

### 🎬 Auto Reels Studio

A two-hour lecture becomes ten postable reels, with the captions already burned in — including Hindi.

Whisper transcribes, the topic boundaries are found, each segment is reframed to 9:16, captions are rendered with FFmpeg/libass, and the whole set leaves as a ZIP. Source can be a file, a YouTube/Instagram/X/Vimeo link, or Drive. Output can be pushed straight to YouTube or Drive.

No watermark, no clip limit, no subscription.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg%2Flibass-007808?style=flat-square&logo=ffmpeg&logoColor=white)

**[Live app →](https://auto-reel-maker.streamlit.app)** · **[Repo →](https://github.com/Devdootjii/auto-reel-maker)**

<img src="https://img.shields.io/github/last-commit/Devdootjii/auto-reel-maker?style=flat-square&label=last%20commit&color=FF4B4B" alt="last commit">

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/card-autopost.gif" width="100%" alt="YT + Insta AutoPost — a video block feeds YouTube and Instagram pills">

### 📤 YT + Insta AutoPost

One `queue.json`, and GitHub Actions publishes to YouTube Shorts and Instagram Reels every day — the pipeline that feeds my own channel.

It is **idempotent**: every platform id is written back to the queue the moment it succeeds, so a retry never double-posts. It also answers comments, writes an Instagram insights report, and posts an Instagram Story from the same file. Zero cost — free Actions minutes and a Cloudinary free plan.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![YouTube API](https://img.shields.io/badge/YouTube%20Data%20API-FF0000?style=flat-square&logo=youtube&logoColor=white)
![Instagram API](https://img.shields.io/badge/Instagram%20Graph%20API-E4405F?style=flat-square&logo=instagram&logoColor=white)

**[Repo →](https://github.com/Devdootjii/yt-insta-autopost)** *(private)*

</td>
<td width="50%" valign="top">

### 🐍 Devdoots Python Sprint

The repo I am quietly proudest of, because it is about people.

Six members, one protected `main`, and rules that are written down instead of assumed. Isolated member workspaces so nobody touches a shared file. Branch naming standard. Structured commit messages — `done` and `update` are banned. A PR merges only after a checklist review. Proof-of-work logs for every task.

275 commits of daily sprint work behind it.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Workflow-F1002B?style=flat-square&logo=git&logoColor=white)

**[Repo →](https://github.com/Devdootjii/Devdoots_Python)** · **[Sprint hub →](https://github.com/Devdootjii/Devdoots_Sprint)**

<img src="https://img.shields.io/github/last-commit/Devdootjii/Devdoots_Python?style=flat-square&label=last%20commit&color=3776AB" alt="last commit">

</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

## 04 — The numbers

Both charts are generated from this account's own commit history and language bytes. Nothing here is a third-party widget — if a service goes down, these still render.

<img src="assets/activity.svg" width="100%" alt="Commit activity: 731 commits over the last 52 weeks across 15 public repositories">

<img src="assets/langs.svg" width="100%" alt="Languages by bytes: HTML 63.0%, Python 17.0%, JavaScript 13.7%, Kotlin 3.5%, and others">

<img src="assets/divider.svg" width="100%" alt="">

## 05 — Stack

|  |  |
| :--- | :--- |
| **AI & vision** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8-00B4D8?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Sarvam](https://img.shields.io/badge/Sarvam%20Voice%20Agents-FE703B?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Neon](https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=neon&logoColor=black) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Frontend** | ![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin%20%2B%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white) |
| **Platform** | ![Earth Engine](https://img.shields.io/badge/Earth%20Engine-4285F4?style=flat-square&logo=googleearth&logoColor=white) ![Drive](https://img.shields.io/badge/Google%20Drive-4285F4?style=flat-square&logo=googledrive&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F1002B?style=flat-square&logo=git&logoColor=white) ![Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

<img src="assets/divider.svg" width="100%" alt="">

## 06 — How I run a team

Six people, one protected `main`, and rules that are written down rather than assumed.

Every task is scoped to a **45–60 minute focus block**, so "not done" is a fact about the task, not about the person. Every PR gets reviewed against a checklist before it merges — does it run, are the names right, is the proof-of-work log filled in. Every evening there is a five-minute technical standup where each member explains their own work out loud, because a commit nobody can explain is a commit you cannot debug. Three missed submissions earns a review, not a lecture.

| | Role | Owns |
| :--- | :--- | :--- |
| **Divyansh** | TPM · Lead Architect | Roadmap, architecture review, PR audits, `main` merges |
| **Harsh** | Discipline & Compliance | Submission tracking, Git rule compliance, attendance |
| **Balram** | Content & Task Lead | Sprint task design, test datasets, README templates |
| **Ritesh · Aryan · Khushi** | Core Developers | Implementation, feature branches, peer review, proof-of-work logs |

The result is a team whose repos read like a company's, not a classroom's.

<img src="assets/divider.svg" width="100%" alt="">

## 07 — Also on GitHub

| Repo | What it is |
| :--- | :--- |
| **[Devdoots_HTML](https://github.com/Devdootjii/Devdoots_HTML)** | Exam notes as static HTML pages — DS Unit 1, 3, 4 sessions, cheat sheet, PYQ, answer copy |
| **[CyberShieldAI](https://github.com/Devdootjii/CyberShieldAI-)** | Mini project — checks a notice's authenticity, scores risk, drafts a complaint PDF |
| **[Devdoots_Sprint](https://github.com/Devdootjii/Devdoots_Sprint)** | Summer vacation upgrade plan — the team's roadmap and progress tracker |
| **[Devdoots-Wall-of-Fame](https://github.com/Devdootjii/Devdoots-Wall-of-Fame)** · **[First-Pull-Request](https://github.com/Devdootjii/First-Pull-Request)** | Open practice repos — add your name, send your first PR |
| devdoot-hq · devdoot-live · Devdoot_HQ | Early Streamlit experiments from the first months |

<br>

<div align="center">

<a href="https://github.com/Devdootjii?tab=repositories"><img src="https://img.shields.io/badge/Explore%20the%20repos-00E585?style=for-the-badge&logo=github&logoColor=black" alt="Explore repositories"></a>

</div>

<img src="assets/footer.svg" width="100%" alt="Building for the next user, not the next demo">
