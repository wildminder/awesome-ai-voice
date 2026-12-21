---
release_date: "December 11, 2026"
model_name: "LeanTTS"
category: "tts"
summary: "mrjoker17 — compact ONNX streaming TTS for English and Mandarin with zero-shot voice cloning, a 58M flow-matching generator and 24 kHz RedAE decoder, reaching 179 ms first audio on CPU."
slug: "leantts"
---

# LeanTTS

LeanTTS is a compact streaming text-to-speech model for English and Mandarin. It clones a voice from a short reference clip and its transcript, generating acoustic latents in chunks with a 58M-parameter flow-matching generator and decoding them to 24 kHz mono audio through RedAE. Two ONNX bundles are provided: an 8-step model for accuracy and a 4-step DMD model for CPU throughput. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/mrjoker17/LeanTTS
- GitHub: https://github.com/11Jo17e/LeanTTS
- Demo: https://11jo17e.github.io/LeanTTS-demo-page/

## Features

- parameters: 58M generator
- voice_cloning: yes (reference clip plus transcript)
- asr: no
- languages: English, Mandarin
- streaming: yes (chunked latents, up to 320 ms first chunk)
- license: Apache-2.0
- sample_rate: 24 kHz
- variants: 8-step base8 and 4-step DMD dmd4 ONNX bundles
- latency: 4-step DMD median TTFA 178.9 ms and RTF 0.1995 on four CPU threads with a prepared reference
- runtime: ONNX Runtime, CPU
- decoder: RedAE

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 2
- streaming: ✅
- license: Apache-2.0

## Innovation

LeanTTS pairs a small flow-matching generator with cached ONNX graphs and a DMD-distilled 4-step variant, so streaming TTS runs on plain CPU threads with sub-200 ms first audio.
