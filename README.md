<div align="center">

# Upskilled LMS — AI Learning & Roleplay Platform

**Enterprise Learning Management System Extended with AI Course Builder, Adaptive Roleplay & Serverless AWS Pipelines**

*Transform Static Documents into Interactive Courses. Practice with Adaptive AI.*

<p>
  <a href="docs/system-architecture.md"><img src="https://img.shields.io/badge/Architecture-0F172A?style=flat-square&logo=diagram&logoColor=38BDF8" alt="Architecture" /></a>
  <a href="docs/ai-roleplay.md"><img src="https://img.shields.io/badge/AI_Roleplay-0F172A?style=flat-square&logo=sparkles&logoColor=F59E0B" alt="AI Roleplay" /></a>
  <a href="docs/my-contributions.md"><img src="https://img.shields.io/badge/My_Contributions-0F172A?style=flat-square&logo=check&logoColor=2DD4BF" alt="Contributions" /></a>
  <a href="docs/engineering-challenges.md"><img src="https://img.shields.io/badge/Challenges-0F172A?style=flat-square&logo=wrench&logoColor=C084FC" alt="Engineering Challenges" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Vue_3-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D" alt="Vue 3" />
  <img src="https://img.shields.io/badge/Frappe_v15-0089FF?style=for-the-badge&logo=python&logoColor=white" alt="Frappe v15" />
  <img src="https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white" alt="AWS Lambda" />
  <img src="https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Bedrock" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<sub>Enterprise EdTech Case Study · Based on Frappe Learning (Open Source) · Portfolio Showcase</sub>

</div>

---

## Project Overview

**Upskilled LMS** extends **Frappe Learning v15** (Python / MariaDB + Vue 3 SPA) into an AI-native corporate learning platform featuring:

- **AI Course Builder** — Autonomous ingestion of PDF, PPTX, DOCX, HTML, Markdown, and scanned documents into a deterministic **Universal Block AST**, rendered as interactive courses with quizzes.
- **Adaptive AI Roleplay** — Interactive voice and text roleplay simulations grounded in course curricula, featuring dynamic persona generation, **Adaptive Mode (Role-Play + Ask AI)**, and **AWS Transcribe** hybrid STT fallback.
- **Serverless AWS AI Pipelines** — SQS-triggered **AWS Lambda** consumers powered by **Amazon Bedrock** (Claude 3.5 Sonnet & Amazon Nova Lite) for course generation, doubt solving, and automated quiz grading.

> **Transparency Note:** This public portfolio repository documents verified architecture and personal engineering contributions. Proprietary source code, credentials, AWS account IDs, ARNs, internal URLs, and customer data are strictly excluded.

---

## System Architecture

<p align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="Upskilled LMS AI Platform Architecture" width="100%" />
</p>

Deep dive: [`docs/system-architecture.md`](docs/system-architecture.md).

---

## Adaptive AI Roleplay Workflow

<p align="center">
  <img src="assets/diagrams/ai-roleplay-workflow.svg" alt="Adaptive AI Roleplay Workflow" width="100%" />
</p>

Key capabilities implemented in the roleplay subsystem:
- **Adaptive Mode (Role-Play + Ask AI)** with assistant rate limiting and refined **Gold Horizon** dark-theme UI.
- **Dynamic Character Generation** replacing rigid hardcoded personas, orchestrated automatically based on user type and curriculum context.
- **Hybrid Voice Input** with **AWS Transcribe** Speech-to-Text fallback and hardened role/prompt/voice input validation.
- **2-Way Amazon Bedrock Sync** and rubric-driven post-session evaluation.
- **Session Persistence** storing outcomes, quick-tour completion per login session, and backfill migration patches.

Deep dive: [`docs/ai-roleplay.md`](docs/ai-roleplay.md).

---

## AI Course Builder Pipeline

<p align="center">
  <img src="assets/diagrams/course-builder-pipeline.svg" alt="AI Course Builder Document Intelligence Pipeline" width="100%" />
</p>

---

## My Verified Contributions

Across **29 verified commits** spanning the Vue 3 frontend (`frontend/src` — 55+ file touchpoints), Frappe Python backend (`lms/roleplay*.py`, `lms/ai`, `lms/lms`), tests (`lms/tests` — 16+ touchpoints), Docker setup, and backfill scripts:

| Area | Summary of Work |
| --- | --- |
| **AI Roleplay Engine** | Adaptive Mode (Role-Play + Ask AI), dynamic character generation, automatic persona selection orchestrator, curriculum-grounded evaluation flow. |
| **Voice & Bedrock Integration** | AWS Transcribe hybrid STT fallback for voice input, 2-way Amazon Bedrock sync, hardened prompt/role/voice input handling. |
| **Frontend UX (Vue 3)** | Gold Horizon dark-theme UI, simplified roleplay layout, per-session quick-tour persistence, discovery callout, Frappe UI integration fixes. |
| **Persistence & Data Hygiene** | AI Roleplay Session persistence, backfill patches, course builder category validation, duplicate template/import merge conflict cleanup. |
| **DevOps & Real-Time** | Docker entrypoint/worker fixes (UTF-8 BOM, `setuptools<70`, document parsing deps), local Socket.IO routing, Vite/Frappe-UI override guards. |

Full breakdown: [`docs/my-contributions.md`](docs/my-contributions.md).

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | Vue 3, Vite, Tailwind CSS, Frappe UI, Socket.IO |
| **Backend** | Frappe Framework v15, Python 3.12, MariaDB, Redis Queue |
| **AI & Document Intelligence** | Amazon Bedrock (Claude 3.5 Sonnet, Nova Lite, Bedrock Agents), AWS Transcribe, PyMuPDF (`fitz`), `python-pptx`, `python-docx`, BeautifulSoup4 |
| **Serverless & Ops** | AWS Lambda, Amazon SQS (+ DLQ), AWS Secrets Manager, Amazon CloudWatch, Docker |
| **Testing** | Python unit tests, Cypress, Lambda serverless test suites |

---

## Documentation Index

- [`docs/system-architecture.md`](docs/system-architecture.md) — Platform & serverless SQS/Lambda architecture
- [`docs/ai-roleplay.md`](docs/ai-roleplay.md) — Adaptive AI Roleplay design, voice STT & evaluation flow
- [`docs/my-contributions.md`](docs/my-contributions.md) — Verified full-stack engineering contributions
- [`docs/engineering-challenges.md`](docs/engineering-challenges.md) — Real technical challenges and solutions

---

## Confidentiality Notice

This repository is a **public personal portfolio case study**. No proprietary source code, internal Git history, AWS account IDs, ARNs, secret names, internal URLs, or learner data are included.
