# AI Companion: Experimental Emotional Intelligence

The Sukoon AI layer is an ongoing experiment in fine-tuning Large Language Models (LLMs) for high-empathy, mental wellness-focused conversations.

## Research Objectives
- Achieving high-fidelity emotional analysis (Context, Intent, Risk).
- Maintaining natural "Hinglish" and GenZ slang comprehension.
- Suppressing "meta-analysis" or "lecturing" tones common in standard instruct models.

## Training Methodology & Honest Findings

### LoRA vs. QLoRA Experiments
We have explored various Low-Rank Adaptation (LoRA) techniques to create a lightweight "emotional intelligence" adapter for the Qwen2.5-1.5B base model.

1. **4-bit QLoRA (Quantized LoRA)**:
   - **Observation**: While memory-efficient, early experiments with 4-bit quantization on high-empathy datasets showed some **instability**. 
   - **Result**: In some smoke tests, the model's generation collapsed into gibberish (Chinese tokens or punctuation loops). This highlighted the sensitivity of the emotional intelligence layer to aggressive quantization.

2. **fp16 LoRA Smoke Testing**:
   - **Observation**: Switching to fp16 (half-precision) LoRA training provided significantly more **stable results**.
   - **Status**: Currently conducting smoke tests to verify consistent "Analysis-First" output (JSON analysis + natural reply) without format violations.

## Current Maturity
> [!IMPORTANT]
> **Not Production-Ready**: Sukoon AI is currently in the **Smoke Testing** and **Validation** phase. It is a research prototype and is not currently deployed as a production-ready emotional intelligence service.

## Limitations & Disclaimer
- **Not Therapy**: Sukoon AI is a supportive dialogue experiment. It cannot provide clinical therapy, medical diagnosis, or psychological treatment.
- **Safety First**: If the model detects high-risk intent, it is designed to prioritize de-escalation and direct the user to verified emergency helplines like 112 (India).

## Roadmap
- [x] Slang-aligned training dataset (v0.5.5).
- [x] Analysis-first reasoning architecture.
- [/] Stability hardening (moving from QLoRA to stable LoRA).
- [ ] Integration with real-time feedback loops.
