# Safety & Privacy Commitment

Safety and anonymity are the core pillars of Sukoon. Our approach is **privacy-first** and **zero-trust-inspired**.

## 1. Zero-Trust Inspired Moderation
We do not trust client-side logic for safety enforcement.
- **Backend-Anchored Actions**: Actions like blocking or reporting are processed by a secure backend service that validates every event against server-side session state.
- **Socket Authority**: Room access is strictly gated; a user can only participate in a voice or text room if they have a backend-signed permission token.

## 2. Privacy-First Identity
- **No PII Collection**: By design, Sukoon does not require Personally Identifiable Information (PII) such as phone numbers, emails, or government IDs to participate in basic supportive dialogue.
- **Masked Identifiers**: Internal database IDs are never exposed to the frontend, preventing potential scraping or data-linking attacks.

## 3. Emergency Safety Anchors
- **Indian National Emergency 112**: The platform includes integrated links and instructions for contacting emergency services in high-risk situations.
- **AI-Assisted Risk Detection**: Early experiments in using fine-tuned models to flag high-risk conversations for immediate de-escalation.

## 4. Honest Disclaimers
> [!WARNING]
> **Not a Clinical Tool**: Sukoon is an early emotional support layer and peer-to-peer community. It is **not** a clinical, medical, or diagnostic tool. 
> 
> **No Certification**: While we follow high security and privacy standards, we do not claim formal certifications (e.g., ISO, HIPAA) at this stage of the project.

## 5. User Sovereignty
- **Voluntary Participation**: Users choose their level of interaction.
- **Data Deletion**: Built-in mechanisms to clear conversation history and reset randomized identities.
