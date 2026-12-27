# System Architecture — Upskilled LMS AI Platform

![Upskilled LMS Architecture](../assets/diagrams/system-architecture.svg)

Upskilled LMS extends **Frappe Learning v15** with two major AI subsystems: an **AI Course Builder** powered by spatial document parsing and serverless AWS pipelines, and an **Adaptive AI Roleplay** simulator for interactive learner practice.

## Runtime Layers

1. **Presentation Layer (Vue 3 + Vite + Frappe UI):** Renders courses through a reactive `UniversalBlockRenderer`, hosts the Adaptive AI Roleplay interface (Gold Horizon dark theme), and connects via Socket.IO for live updates.
2. **Core LMS Layer (Frappe v15 / Python / MariaDB / Redis Queue):** Manages courses, learners, roleplay sessions, orchestration state, and document spatial parsing (`PyMuPDF`, `python-pptx`, `python-docx`, `BeautifulSoup4`).
3. **Serverless AI Layer (Amazon SQS + AWS Lambda):** Decouples heavy LLM workloads with dead-letter queues (DLQs) and partial batch failure reporting:
   - **Doubt Solver Lambda:** Drafts contextual discussion replies via Bedrock Agents.
   - **Quiz Grader Lambda:** Drafts rubric-aligned submission feedback with confidence scores.
   - **Course Builder Lambda:** Runs a 9-stage course generation state machine with selective module regeneration.
4. **AI & Observability Layer:** Amazon Bedrock (Claude 3.5 Sonnet, Amazon Nova Lite), AWS Transcribe (hybrid STT fallback), AWS Secrets Manager, and Amazon CloudWatch metrics/logs.
