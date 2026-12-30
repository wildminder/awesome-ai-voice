---
release_date: "December 30, 2026"
model_name: "BakaTTS v4"
category: "tts"
summary: "BakaLabs — 51.6M-parameter bilingual English/Japanese zero-shot TTS with inline code-switching, Rectified Flow Matching and a Vocos decoder at 24 kHz."
slug: "bakatts-v4-50m"
---

# BakaTTS v4

BakaTTS v4 is a 51.63M-parameter bilingual English/Japanese zero-shot voice-cloning text-to-speech model from BakaLabs, with inline EN↔JA code-switching and a Vocos decoder producing 24 kHz audio. It uses clause-weighted ZipVoice upsampling with learned pause duration prediction and ships base, 8-step and 4-step distilled checkpoints in SafeTensors, reaching up to 295x real time on an RTX 5080 Laptop. CC BY-NC 4.0.

## Links

- HuggingFace: https://huggingface.co/BakaLabs/BakaTTS-v4-50M

## Features

- parameters: 51.63M
- voice_cloning: yes (zero-shot)
- asr: no
- languages: 2 (English, Japanese)
- streaming: no
- license: CC BY-NC 4.0
- sample_rate: 24 kHz
- code_switching: yes (inline EN↔JA)
- checkpoints: base studio, 8-step distilled, 4-step distilled
- speed: 169x real time (8-step), 295x (4-step) on RTX 5080 Laptop
- peak_vram: 250.5 MB

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 2
- streaming: ❌
- license: CC BY-NC 4.0

## Innovation

Clause-weighted ZipVoice upsampling with explicit learned pause durations, plus a pure-studio cooldown anneal that removes the 8 kHz cutoff and room tone of the previous version.
