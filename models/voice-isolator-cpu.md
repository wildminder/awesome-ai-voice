---
release_date: "October 25, 2026"
model_name: "Scicom voice-isolator-cpu"
category: "restoration"
summary: "Scicom-intl — 22M CPU-only ONNX target-speaker voice isolator for voice agents, 16 kHz with 10 ms frames and 10 ms delay, with 10M variants and a LiveKit plugin."
slug: "voice-isolator-cpu"
---

# Scicom voice-isolator-cpu

Scicom voice-isolator-cpu keeps the caller's voice and removes other speakers and noise before a voice agent's VAD and speech-to-text hear the call. It runs on one CPU thread with ONNX Runtime and NumPy (no PyTorch, no GPU), taking 16 kHz audio in 10 ms frames with 10 ms of delay. The default 22M model is a distillation of Scicom's GPU isolator; 10M variants and an agent-tuned model are included. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Scicom-intl/voice-isolator-cpu
- arXiv: https://arxiv.org/abs/2610.35272
- GitHub: https://github.com/Scicom-AI-Enterprise-Organization/STT-API/tree/main/stt_api/livekit_plugin/voice_isolator

## Features

- type: Voice Isolation
- bandwidth_extension: no
- inpainting: no
- license: Apache-2.0
- parameters: 22M (10M variants available)
- sample_rate: 16 kHz
- frame_size: 10 ms frames, 10 ms delay
- runtime: ONNX Runtime and NumPy on one CPU thread
- variants: default, agent, agent-10m, 10m
- integration: LiveKit plugin
- gpu_version: https://huggingface.co/Scicom-intl/voice-isolator

## Comparison

- type: Voice Isolation
- bandwidth_extension: ❌
- inpainting: ❌
- license: Apache-2.0

## Innovation

The model is sized to sit inline in a LiveKit agent's audio input, before VAD and STT, at 10 ms delay on a single CPU thread.
