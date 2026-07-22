# System Architecture

Sukoon uses a robust, scalable tech stack designed to handle real-time interactions while maintaining absolute user anonymity.

## Technical Stack
- **Frontend**: React.js SPA (Single Page Application).
- **Backend**: Node.js & Express.js.
- **Database**: MongoDB (NoSQL) for flexible schema management.
- **Communication**: Socket.io (Signaling & DM) + LiveKit (Voice).

## Real-time Voice Architecture
Sukoon utilizes a **LiveKit-based voice room architecture**. 
- **Mechanism**: We leverage Selective Forwarding Unit (SFU) technology provided by LiveKit to manage anonymous voice rooms.
- **Privacy**: Voice signals are handled in a way that prevents IP leakage between peers, maintaining the anonymous promise of the platform.

## Intelligence Bridge
The AI component is decoupled from the main Node.js backend.
- **Inference**: A separate Python service (or dedicated pipeline) handles LLM inference using fine-tuned adapters.
- **Reasoning**: The model is trained to output a structured JSON analysis before the natural language reply, allowing the backend to programmatically check for risk or intent before showing the message to the user.

## Security & Privacy: Zero-Trust Inspired
Our security approach is "zero-trust-inspired," meaning we assume no client-side state is authoritative.
- **Backend-Anchored Authorization**: All actions (joining a room, sending a gift, reporting a user) are validated at the server level against the user's active session.
- **Identifier Masking**: Public-facing IDs are used throughout the frontend to prevent leaking internal database references.

## Disclaimers
- **Scalability**: While architected for scalability, current benchmarks are based on internal testing and smoke runs.
- **Compliance**: The platform is built with privacy-first principles; formal certifications (like HIPAA/GDPR) are not currently claimed as the project is in a Beta/Case-Study phase.
