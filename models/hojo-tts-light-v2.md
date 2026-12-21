---
release_date: "December 11, 2026"
model_name: "Hojo-TTS-Light V2"
category: "tts"
summary: "HojoAI — 157M streaming zero-shot TTS for English and Mandarin with 12 ms first-audio latency and 24 kHz output."
slug: "hojo-tts-light-v2"
---

# Hojo-TTS-Light V2

Hojo-TTS-Light V2 is a lightweight streaming text-to-speech model from HojoAI that clones a voice from reference audio and its transcript. It generates 64-dimensional acoustic latents at 12.5 Hz frame by frame, so playback can start while synthesis continues, and outputs 24 kHz audio. The model combines an 86.5M language model with a 70.5M diffusion head (157M total). Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/HojoAI/Hojo-TTS-Light-V2
- GitHub: https://github.com/HojoAI/Hojo-TTS-Light
- arXiv: https://arxiv.org/abs/2612.20795

## Features

- parameters: 157M (86.5M language model + 70.5M diffusion head)
- voice_cloning: yes (zero-shot from reference audio and transcript)
- asr: no
- languages: English, Mandarin
- streaming: yes (12 ms first-audio latency)
- license: Apache-2.0
- sample_rate: 24 kHz
- latents: 64 dimensions at 12.5 Hz
- evaluation: WER 1.96% and SIM 0.724 on LibriSpeech-PC; CER 1.19% on Seed-ZH with the 10-step teacher
- variants: multi-step teacher and 1-step student
- runtime: PyTorch and ONNX

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 2
- streaming: ✅
- license: Apache-2.0

## Innovation

Hojo-TTS-Light V2 keeps the whole model at 157M parameters and generates continuous latents frame by frame, with a 1-step student that keeps accuracy close to the multi-step teacher.
