---
release_date: "December 26, 2026"
model_name: "Yuzu-TTS Mini"
category: "tts"
summary: "Single-speaker English TTS trained from scratch on one RTX 2070, fitting a 2M-parameter voice and 24 kHz output into an 8.2 MB file."
slug: "yuzu-tts-mini"
---

# Yuzu-TTS Mini

Yuzu-TTS Mini is a single-voice English text-to-speech model trained from scratch on one RTX 2070 from a single audiobook reader, with no TTS teacher. Its 1.99M-parameter model file is 8.2 MB, runs on CPU at about 47x real time on one thread, and outputs 24 kHz mono speech for one sentence of up to 500 characters. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Sxlo777/Yuzu-TTS-Mini
- GitHub: https://github.com/skins-777/Yuzu-TTS-Mini

## Features

- parameters: 1.99M
- voice_cloning: no (one fixed voice)
- asr: no
- languages: 1 (English)
- streaming: no (full-sentence synthesis)
- license: Apache-2.0
- sample_rate: 24 kHz
- model_file: 8.2 MB (yuzu-mini.npz)
- training: 10,133 clips, ~9 h, one reader from Hi-Fi TTS
- utmos: 3.846 (Encore release), 3.918 (Coda variant)

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: 1
- streaming: ❌
- license: Apache-2.0
