<div align="center">

<img src="assets/banners/upskilled-hero.svg" alt="Upskilled LMS — Gold Horizon EdTech AI Banner" width="100%" />

<br />

<p>
  <a href="docs/ai-roleplay.md"><img src="https://img.shields.io/badge/Roleplay_Engine-291F0D?style=for-the-badge&logo=sparkles&logoColor=FBBF24" alt="Roleplay Engine" /></a>
  <a href="docs/system-architecture.md"><img src="https://img.shields.io/badge/AWS_Serverless-0F2C24?style=for-the-badge&logo=awslambda&logoColor=34D399" alt="AWS Serverless" /></a>
  <a href="docs/my-contributions.md"><img src="https://img.shields.io/badge/29_Verified_Commits-1C1917?style=for-the-badge&logo=git&logoColor=FDE68A" alt="29 Commits" /></a>
</p>

**Product-Focused AI Engineering Case Study** · *Built on Frappe Learning v15 · Vue 3 · Amazon Bedrock · AWS Transcribe*

</div>

---

> ### What Hiring Managers Should Notice Here
> Most LMS platforms stop at passive videos and static quizzes. On **Upskilled LMS**, I engineered the **Adaptive AI Roleplay** experience from backend orchestration to a **Gold Horizon** dark-theme Vue 3 interface — complete with **dynamic persona generation**, **AWS Transcribe voice fallback**, **2-way Amazon Bedrock sync**, and real-time Docker/Socket.IO reliability.

---

## Inside the Learner Experience (Adaptive Mode)

Instead of forcing learners between a rigid script and a plain chatbot, **Adaptive Mode** blends live character simulation with on-demand curriculum-grounded coaching:

| Step | What the Learner Does | What Happens Behind the Scenes |
| :---: | --- | --- |
| **1. Start** | Opens a lesson's Roleplay practice | Automatic persona orchestrator generates a **dynamic character** grounded in user type & curriculum (no static hardcoded personas). |
| **2. Speak or Type** | Answers via microphone or keyboard | Input validation hardens role/prompt/voice text; **AWS Transcribe** acts as hybrid STT fallback when browser speech capture drops. |
| **3. Ask AI** | Switches smoothly for a coaching hint | Rate-limited assistant pulls context via **2-way Amazon Bedrock sync** without breaking the active simulation. |
| **4. Finish** | Completes the scenario | Receives rubric-based evaluation; outcome persists to **AI Roleplay Session** records with backfill-safe patches. |

<p align="center">
  <img src="assets/diagrams/ai-roleplay-workflow.svg" alt="Adaptive AI Roleplay Workflow" width="100%" />
</p>

---

## The Other Half of the Platform: AI Course Builder

Enterprise trainers can upload raw **PDF, PPTX, DOCX, HTML, Markdown, or scanned documents**. A spatial layout parser converts them into a **Universal Block AST** and dispatches heavy synthesis jobs to **SQS-triggered AWS Lambda** workers running a 9-stage course generation state machine.

<p align="center">
  <img src="assets/diagrams/course-builder-pipeline.svg" alt="AI Course Builder Document Intelligence Pipeline" width="100%" />
</p>

---

## How I Engineered It (29 Verified Commits)

<table>
<tr>
<th width="33%">Frontend Craft (Vue 3)</th>
<th width="33%">Voice &amp; AI Backend</th>
<th width="33%">Reliability &amp; DevOps</th>
</tr>
<tr>
<td valign="top">

- **55+ file touchpoints** in `frontend/src`
- Gold Horizon dark-theme UI
- Adaptive Mode (Role-Play + Ask AI)
- Per-session quick-tour persistence
- Simplified roleplay layout &amp; Frappe UI call fixes
- Merge artifact cleanup across Courses &amp; Lessons

</td>
<td valign="top">

- **27+ file touchpoints** across `lms/roleplay*.py` &amp; `lms/ai`
- Dynamic character generation (replaced fixed personas)
- Automatic persona selection orchestrator
- **AWS Transcribe** hybrid STT fallback
- 2-way **Amazon Bedrock** sync &amp; rate limiting
- Prompt, role &amp; voice input hardening

</td>
<td valign="top">

- **16+ test touchpoints** in `lms/tests`
- Session persistence &amp; backfill patches
- Course builder category validation
- Docker entrypoint UTF-8 BOM &amp; `setuptools&lt;70` fixes
- Document parsing deps post-bench install
- Local Socket.IO port routing &amp; Vite override guard

</td>
</tr>
</table>

---

## Architecture at a Glance

<p align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="Upskilled LMS AI Platform Architecture" width="100%" />
</p>

| Stack Layer | Technologies |
| --- | --- |
| **UI & Real-Time** | Vue 3 · Vite · Tailwind CSS · Frappe UI · Socket.IO |
| **Core Backend** | Frappe Framework v15 · Python 3.12 · MariaDB · Redis Queue |
| **AI & Voice** | Amazon Bedrock (Claude 3.5 Sonnet, Nova Lite) · AWS Transcribe |
| **Document Parsing** | PyMuPDF (`fitz`) · `python-pptx` · `python-docx` · BeautifulSoup4 |
| **Serverless & Ops** | AWS Lambda · Amazon SQS (+ DLQ) · Secrets Manager · CloudWatch · Docker |

---

## Explore the Deep Dives

- **[Adaptive AI Roleplay](docs/ai-roleplay.md)** — Persona orchestration, voice STT fallback & evaluation flow
- **[System Architecture](docs/system-architecture.md)** — Full Frappe + SQS/Lambda serverless design
- **[My Verified Contributions](docs/my-contributions.md)** — Layer-by-layer breakdown of my 29 commits
- **[Engineering Challenges](docs/engineering-challenges.md)** — Real production issues I debugged and solved

---

<div align="center">
<sub><b>Confidentiality Note:</b> Public portfolio showcase only. Zero proprietary source code, AWS account IDs, ARNs, internal URLs, secrets, or learner data are included.</sub>
</div>
