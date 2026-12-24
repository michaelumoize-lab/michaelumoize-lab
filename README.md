<h1 align="center">Hi, I'm Michael 👋🏾</h1>

<p align="center">
  <a href="https://michael-umoize.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&center=true&vCenter=true&width=620&lines=Computer+Engineering+Student;AI+%26+Machine+Learning;Computer+Vision;Software+Engineering;Embedded+Systems+%26+IoT" alt="Typing animation: Computer Engineering Student, AI & Machine Learning, Computer Vision, Software Engineering, Embedded Systems & IoT" />
  </a>
</p>

<p align="center">
  <a href="https://michael-umoize.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/michael-umoize"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/mike_tech90"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:michaelumoize@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

Computer Engineering student at the **European University of Lefke** (Class of 2027), building intelligent software and practical engineering systems across:

**AI & Machine Learning → Computer Vision → Software Engineering → Embedded Systems**

- 🔬 **Graduation project:** [DriveGuard](https://github.com/michaelumoize-lab/DriveGuard), a personalized real-time driver drowsiness detection system
- 💼 **Experience:** Full Stack Developer Intern at Ata Hançer Bilişim Teknolojileri (Jul – Aug 2026)
- 📍 **Based in:** North Cyprus · open to internships and junior engineering roles
- 🖥️ **Daily drivers:** Python, TypeScript, C++, Next.js, FastAPI, PostgreSQL, Git

---

## 🚗 Featured: DriveGuard

**Personalized real-time AI driver drowsiness detection and early warning system.** This is my graduation research project.

Most drowsiness detectors compare eye openness against one fixed threshold for everyone, which causes false alarms. DriveGuard first calibrates to each driver across four gaze zones (road, left mirror, right mirror, dashboard). It then warns on microsleep, eye closure, yawning, head nodding and road distraction, and every alert explains the measurement that triggered it.

- **Vision:** MediaPipe 478-point Face Landmarker → EAR, MAR, head yaw / pitch / roll
- **Logic:** state machine over closure duration, 60 s PERCLOS, yawns, nods and off-road dwell time, with four alert levels (Normal → Critical)
- **Two engines:** TypeScript in the browser (MediaPipe WebAssembly) and Python (FastAPI + OpenCV). A parity harness checks they agree across 14,453 assertions.
- **Privacy:** video never leaves the device; only session summaries sync

`Python` `MediaPipe` `OpenCV` `FastAPI` `Next.js` `TypeScript` `WebAssembly` `PostgreSQL`

**Status:** academic research prototype. The participant study is in progress, so no accuracy figures are claimed yet. It is not a certified automotive safety system.

🔗 [Repository](https://github.com/michaelumoize-lab/DriveGuard) · [Live demo](https://drive-guard-mu.vercel.app)

---

## 🛠️ Other Projects

**🛡️ [IntelliGuard](https://github.com/michaelumoize-lab/IntelliGuard)**: AI / Computer Vision / IoT<br />
Edge-to-cloud biometric access control that fails closed. ArcFace 512D face embeddings matched with pgvector (HNSW), photo and screen-replay spoof detection with a dual MiniFASNet ensemble, YOLOv8 tailgating detection, and HMAC-signed ESP32-S3 terminals. 70 automated tests passing; hardware currently being assembled.<br />
`Python` `FastAPI` `InsightFace` `ONNX Runtime` `YOLOv8` `pgvector` `Next.js` `ESP32-S3` `C++` · [Live demo](https://intelliguard-ai.vercel.app)

**🩺 [TriageAI](https://github.com/michaelumoize-lab/triage-ai)**: AI / Machine Learning<br />
Clinical decision support demo that analyzes symptom patterns to suggest likely diagnoses, alternatives, confidence scores, red flags and specialist routing.<br />
`Python` `FastAPI` `Scikit-learn` `Next.js` · [Live demo](https://triage-ai-ashy.vercel.app)

**📚 [StudySync](https://github.com/michaelumoize-lab/study-sync)**: AI / Full-Stack<br />
Course-grounded study platform that turns lecture PDFs into an AI tutor with page citations, flashcard decks and practice quizzes.<br />
`Next.js` `TypeScript` `FastAPI` `Drizzle ORM` `PostgreSQL` `pgvector` `Google Gemini` · [Live demo](https://www.studysync.website/)

**⌨️ [Sniply](https://github.com/michaelumoize-lab/sniply)**: Full-Stack Web<br />
Keyboard-first manager for code snippets and commands, with fuzzy search and dual-theme syntax highlighting.<br />
`Next.js` `Drizzle ORM` `Neon PostgreSQL` `Fuse.js` `Shiki` · [Live demo](https://sniply-black.vercel.app)

**🔨 [Ustacik](https://ustacik.vercel.app)**: Full-Stack Web (internship team project)<br />
Marketplace connecting customers with verified craftsmen in Northern Cyprus, with role-based dashboards for customers, craftsmen and admins.<br />
`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Tailwind CSS`

**💬 [Whispr](https://github.com/michaelumoize-lab/Whispr)**: Full-Stack Web<br />
Privacy-first anonymous feedback platform that stores no sender IPs or device data.<br />
`Next.js` `MongoDB` `Better Auth` · [Live demo](https://whispr-orcin.vercel.app)

👉 More projects and full case studies are on my **[portfolio](https://michael-umoize.vercel.app)**.

---

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,ts,js,pytorch,sklearn,opencv,fastapi,nodejs,express,nextjs,react,tailwind,postgres,mongodb,prisma,arduino,docker,git,linux,vercel&perline=11" alt="Tech stack icons" />
</p>

| Area | Tools |
| :--- | :--- |
| **Languages** | Python · C/C++ · TypeScript · JavaScript · SQL |
| **AI / ML / Vision** | PyTorch · Scikit-learn · ONNX Runtime · OpenCV · MediaPipe · InsightFace · YOLOv8 |
| **Backend** | FastAPI · Node.js · Express · REST APIs · Prisma |
| **Frontend** | Next.js · React · Tailwind CSS |
| **Databases** | PostgreSQL · pgvector · MongoDB |
| **Embedded & IoT** | ESP32 / ESP32-S3 · Arduino · MQTT · PlatformIO |
| **Tools** | Git · GitHub Actions · Docker · Linux · Vercel |

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=michaelumoize-lab&show_icons=true&theme=github_dark&hide_border=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=michaelumoize-lab&layout=compact&theme=github_dark&hide_border=true" alt="Most used languages" />
</p>
<p align="center">
  <img height="170" src="https://streak-stats.demolab.com?user=michaelumoize-lab&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=michaelumoize-lab&theme=github_dark&utcOffset=2" alt="Productive time" />
</p>

---

## 🐍 Contribution Graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/michaelumoize-lab/michaelumoize-lab/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/michaelumoize-lab/michaelumoize-lab/output/github-snake.svg" />
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/michaelumoize-lab/michaelumoize-lab/output/github-snake.svg" />
</picture>

---

## 📜 Recent Activity

<!--START_SECTION:activity-->
1. 🎉 Merged PR [#45](https://github.com/michaelumoize-lab/DriveGuard/pull/45) in [michaelumoize-lab/DriveGuard](https://github.com/michaelumoize-lab/DriveGuard)
2. 💪 Opened PR [#45](https://github.com/michaelumoize-lab/DriveGuard/pull/45) in [michaelumoize-lab/DriveGuard](https://github.com/michaelumoize-lab/DriveGuard)
3. 💪 Opened PR [#6](https://github.com/michaelumoize-lab/study-sync/pull/6) in [michaelumoize-lab/study-sync](https://github.com/michaelumoize-lab/study-sync)
4. 🎉 Merged PR [#44](https://github.com/michaelumoize-lab/DriveGuard/pull/44) in [michaelumoize-lab/DriveGuard](https://github.com/michaelumoize-lab/DriveGuard)
5. 💪 Opened PR [#44](https://github.com/michaelumoize-lab/DriveGuard/pull/44) in [michaelumoize-lab/DriveGuard](https://github.com/michaelumoize-lab/DriveGuard)
<!--END_SECTION:activity-->

---

## 📫 Connect

<p align="center">
  <a href="https://michael-umoize.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/michael-umoize">LinkedIn</a> ·
  <a href="https://x.com/mike_tech90">X</a> ·
  <a href="mailto:michaelumoize@gmail.com">Email</a>
</p>
