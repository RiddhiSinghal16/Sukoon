# Sukoon — Privacy-First Anonymous Emotional Support Platform

![Sukoon Banner](assets/screenshots/banner.png)

## Overview
**Sukoon** is a specialized case study of a privacy-centric emotional support platform designed for individuals facing burnout, life uncertainty, and emotional stress. The project demonstrates a "privacy-first" and "zero-trust-inspired" approach to building safe, anonymous digital spaces.

> [!CAUTION]
> **Medical Disclaimer**: Sukoon is not a replacement for therapy, professional diagnosis, or emergency psychiatric care. It is intended strictly as an early-stage emotional support layer and peer-to-peer wellness community.

## The Problem
Modern digital interactions often lack a safe, non-judgmental space for vulnerability. Students, job seekers, and founders frequently face "high-pressure" environments without an accessible, anonymous outlet for expression.

## The Solution
A web-based platform that facilitates:
- Anonymous peer-to-peer supportive dialogue.
- Safe interactions with **Sukoon AI**, a custom-trained LLM experiment.
- Context-driven voice spaces for shared life experiences.

## Current Status: Beta Phase 1
The project is currently in internal development and testing, focusing on emotional intelligence alignment and security hardening.

## Key Features
- **Anonymous Connection**: Matching users based on shared empathy without requiring personal identity.
- **Sukoon AI Experiment**: Exploring fine-tuned emotional intelligence for mental wellness context.
- **LiveKit-based Voice Architecture**: Facilitating anonymous voice rooms for group support.
- **Expressive Wellness**: Using premium cosmetic assets (stickers/badges) to encourage positive reinforcement.
- **Crisis Anchoring**: Integration of emergency safety resources (including India 112 helpline).

## Tech Stack
- **Frontend**: React.js, TailwindCSS, Framer Motion
- **Backend**: Node.js, Express.js, MongoDB
- **Real-time Communication**: Socket.io, LiveKit
- **Intelligence Layer**: Python, PyTorch, Qwen2.5 (Fine-tuned via LoRA/QLoRA)

## Architecture Overview
Sukoon leverages a decoupled architecture to separate real-time communication from intelligence processing.
- **Identity Layer**: Anonymized session management with no PII (Personally Identifiable Information).
- **Communication Pipeline**: Secure WebSocket and WebRTC signaling for text and voice.
- **Intelligence Bridge**: Custom inference pipeline for emotional analysis.

[Read full ARCHITECTURE.md](docs/ARCHITECTURE.md)

## AI Companion (Experimental Direction)
Our AI research focuses on bridging the gap between raw LLM output and empathetic wellness dialogue.
- **LoRA Experiments**: We have tested various fine-tuning adapters for emotional consistency.
- **Quantization Insights**: Early 4-bit QLoRA experiments showed some generation instability/collapse; current research focuses on stable fp16 LoRA smoke testing for higher reliability.

[Read AI_COMPANION.md](docs/AI_COMPANION.md)

## Safety and Privacy Approach
- **Zero-Trust Inspired**: Implementing backend-verified authority for all socket interactions.
- **Privacy-First Design**: No data points that can lead to Deanonymization are collected by design.
- **Moderation Logic**: Backend-anchored reporting and blocking services.

[Read SAFETY_AND_PRIVACY.md](docs/SAFETY_AND_PRIVACY.md)

## Roadmap
- [x] Phase 1: Core P2P Anonymous Infrastructure
- [/] Phase 2: AI Emotional Intelligence Hardening
- [ ] Phase 3: Community Moderation Expansion
- [ ] Phase 4: Mobile Platform Porting

[Detailed ROADMAP.md](docs/ROADMAP.md)

---

## Source Code Privacy Note
> [!IMPORTANT]
> The full production source code for Sukoon is hosted in a private repository to ensure platform security and protect proprietary AI training logic. This repository acts as a public-facing technical case study for recruiters and developers. **Live demos or partial code reviews are available to qualified parties upon request.**

---
*Developed as a Technical Case Study for Mental Wellness Tech.*
