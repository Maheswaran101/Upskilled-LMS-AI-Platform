# Engineering Challenges & Solutions — Upskilled LMS

## 1. Fragile Browser-Only Speech-to-Text in Roleplay
- **Challenge:** Web speech recognition behaves inconsistently across browsers and networks, disrupting voice-based roleplay simulations.
- **Solution:** Implemented a **hybrid STT fallback powered by AWS Transcribe**, seamlessly preserving voice interaction reliability with hardened transcript validation.

## 2. Static, Repetitive Roleplay Personas
- **Challenge:** Fixed, hardcoded personas failed to reflect diverse learner roles and course topics.
- **Solution:** Refactored the subsystem to **dynamically generate characters** grounded in user type and lesson curriculum via an automatic persona selection orchestrator.

## 3. Balancing Free Practice vs. Guided Help
- **Challenge:** Separate "Guided Flow" and chat screens created UX clutter and extra friction.
- **Solution:** Consolidated the experience into **Adaptive Mode (Role-Play + Ask AI)** with assistant rate limiting and a streamlined **Gold Horizon** UI.

## 4. Long-Running Course Generation Timeouts
- **Challenge:** Converting complex PDFs/PPTXs into multi-module interactive courses exceeds synchronous HTTP request limits.
- **Solution:** Offloaded generation to **SQS-triggered AWS Lambda** workers running a 9-stage state machine with selective module regeneration and DLQ retry policies.

## 5. Docker & Local Dev Environment Drift
- **Challenge:** Windows CRLF/UTF-8 BOM line endings in shell entrypoints, `setuptools` incompatibilities, and mismatched Socket.IO ports broke container startup and real-time UI updates.
- **Solution:** Cleaned entrypoint encodings, pinned `setuptools<70` with document parsing dependencies after bench requirements, guarded missing `frappe-ui` Vite overrides, and configured local Socket.IO routing.
