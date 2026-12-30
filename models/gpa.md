---
release_date: "December 29, 2025"
model_name: "GPA"
category: "tts"
summary: "Edge0 — 0.3B autoregressive model that unifies TTS, ASR and voice conversion, with a quantized INT8/INT4 edge TTS runtime and streaming concurrent serving."
slug: "gpa"
---

# GPA

GPA (General Purpose Audio) is a 0.3B autoregressive transformer that handles text-to-speech, speech recognition and voice conversion in one model. A distilled GPA-TTS runtime adds zero-shot voice cloning with INT8/INT4 quantization and selectable INT8, FP16 or FP32 decoders for edge deployment. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Edge0/GPA
- GitHub: https://github.com/AutoArk/GPA
- arXiv: https://arxiv.org/abs/2601.10770
- Website: https://autoark.github.io/GPA/

## Features

- parameters: 0.3B
- voice_cloning: yes (GPA-TTS, short reference audio)
- asr: yes (same backbone)
- languages: 2 (English, Chinese)
- streaming: yes (TTFC 258.8 ms at concurrency 1)
- license: Apache-2.0
- tasks: TTS, ASR, voice conversion
- runtimes: PyTorch and ONNX, INT8/INT4 quantized TTS runtime

## Comparison

- voice_cloning: ✅
- asr: ✅
- languages: 2
- streaming: ✅
- license: Apache-2.0

## Innovation

One shared LLM backbone serves understanding (ASR), generation (TTS) and editing (voice conversion), with a separately distilled runtime for edge TTS.
