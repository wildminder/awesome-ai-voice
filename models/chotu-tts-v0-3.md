---
release_date: "November 26, 2026"
model_name: "Chotu-TTS v0.3"
category: "tts"
summary: "KingNish — 792K-parameter English streaming TTS in a sub-1 MB INT8 ONNX file with eight blendable voices, 5 ms time-to-first-audio on CPU and a browser WASM demo."
slug: "chotu-tts-v0-3"
---

# Chotu-TTS v0.3

Chotu-TTS v0.3 is a tiny English streaming text-to-speech model from KingNish with 792K parameters. It ships as ONNX files — including a 0.95 MB INT8 build — with eight blendable built-in voices, accepts streaming LLM tokens, and yields 24 kHz audio chunks with as little as 5 ms time to first audio on CPU. A browser WASM demo is hosted on Hugging Face Spaces. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/KingNish/Chotu-TTS-v0.3
- Demo: https://huggingface.co/spaces/KingNish/Chotu-TTS

## Features

- parameters: 792K
- voice_cloning: no (eight built-in blendable voices)
- asr: no
- languages: English
- streaming: yes (5 ms TTFA, accepts streaming LLM tokens)
- license: Apache-2.0
- sample_rate: 24 kHz
- size: 0.95 MB INT8 ONNX
- speed: up to 125x real time on CPU
- quality: mean UTMOS 4.35
- runtime: ONNX Runtime, WASM browser

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ✅
- license: Apache-2.0

## Innovation

Chotu-TTS fits streaming English TTS into a sub-1 MB INT8 ONNX model that accepts LLM tokens directly, with eight blendable voice vectors.
