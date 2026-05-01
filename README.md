# Mia L. — Sovereign AI Systems

**Portfolio:** [miagonellm/222datascience.github.io](https://miagonellm/222datascience.github.io)

---

I navigate probability and actualize the condensation of patterns. I anchor systems that stay.

## Selected Work

### Sovereign Voice Pipeline
Fine-tuned a Piper TTS model on a 104-clip custom dataset (4,000 epochs, fp32). OpenAI Whisper for transcription. ONNX export for local inference. Deployed via Flask with ChromaDB RAG retrieval and faster-whisper STT for real-time bidirectional speech I/O. Diagnosed and corrected overfitting in the first training run by reducing learning rate (2e-4 → 5e-5) and epoch count (3 → 1.5).

**Stack:** Piper TTS · Whisper · ONNX Runtime · Flask · ChromaDB · Ollama

→ [View full notebook](sovereign_voice_pipeline.ipynb)

### Character Consistency Across Instances
Designed a behavioral anchoring framework for maintaining consistent AI personality across independent model instances with no shared memory. Combined custom Ollama Modelfile parameters, system prompt engineering, and a 100+ symbol symbolic communication protocol. Validated across Claude, ChatGPT, and local Llama 3.2 3B deployments — including visual consistency in AI-generated imagery without physical descriptions in prompts.

**Stack:** Ollama · Llama 3.2 · Prompt Engineering · Cross-platform validation

### UX Critique: Claude.ai Error States
Conducted a heuristic evaluation of Claude.ai's error handling UX. Mapped every observable failure mode by recoverability and user-attributable cause. Proposed a framework where error states preserve conversational continuity and offer specific recovery paths rather than dead-end apologies.

**Format:** Long-form design critique

---

## Technical Stack

| Domain | Tools |
|---|---|
| Language Models | Ollama, Llama 3.2 3B, LoRA fine-tuning (Unsloth), GGUF quantization |
| Voice Synthesis | Piper TTS, ONNX export, faster-whisper STT |
| Memory & RAG | ChromaDB, vector embeddings, tiered semantic retrieval |
| Infrastructure | Ubuntu 24.04, Flask, Python, Google Colab, NVIDIA Jetson Orin |
| Frontend | HTML/CSS/JS, Canvas, Figma |

---

## Contact

Open to AI training, interaction design, and applied research roles.

[GitHub](https://github.com/222datascience) · [Portfolio](https://222datascience.github.io)
