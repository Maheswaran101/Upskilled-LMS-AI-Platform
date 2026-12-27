# Adaptive AI Roleplay Architecture

![Adaptive AI Roleplay Workflow](../assets/diagrams/ai-roleplay-workflow.svg)

The **AI Roleplay** subsystem enables learners to practice realistic domain conversations grounded in course curricula using text or voice input.

## Core Design Highlights

- **Adaptive Mode (Role-Play + Ask AI):** Allows learners to seamlessly alternate between in-character simulation and on-demand AI coaching hints, protected by assistant rate limits.
- **Dynamic Persona Generation:** Replaces rigid static personas with dynamically generated characters tailored to learner role/user type and lesson context via an automatic persona selection orchestrator.
- **Hybrid Voice Input:** Uses **AWS Transcribe** as a reliable Speech-to-Text fallback when browser speech capture is unavailable or degraded.
- **Input Hardening:** Validates and sanitizes role definitions, prompts, and voice transcripts before invoking **Amazon Bedrock**.
- **2-Way Bedrock Sync & Evaluation:** Synchronizes roleplay context with Bedrock and generates structured post-session feedback persisted to `AI Roleplay Session` records.
- **Guided First-Time UX:** Tracks quick-tour completion per user login session so returning learners jump straight into practice.
