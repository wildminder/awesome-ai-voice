---
release_date: "September 23, 2026"
model_name: "Kova TTS 1"
category: "tts"
summary: "Kova AI — English audiobook TTS on Llama 3.2 1B with streaming and zero-shot voice cloning, built for long-form narration with 48 kHz output and roughly 190 ms warm time-to-first-audio on an RTX 5090."
slug: "kova-tts-1"
---

# Kova TTS 1

Kova TTS 1 is an English text-to-speech model built by Kova AI specifically for audiobook narration — warm, natural and listenable for hours at a time. The company began as an audiobook app serving 10,000 readers and found no existing model fit its cost, voice quality and long-form needs, so it trained its own on Llama 3.2 1B. The Llama backbone predicts discrete audio tokens at 80 tokens per second and a neural codec decodes them to 48 kHz mono audio; a separate 13.7M CTC aligner provides word timestamps for cloning from reference audio plus its transcript. Generation streams from about 190 ms warm TTFA on an RTX 5090 and under 100 ms in the optimized H100 serving system, with local support for CUDA, Apple silicon through MLX, and CPU. The licensed voice-actor voices used by the commercial app are not included. Weights use the Research and Non-Commercial Model License.

## Links

- HuggingFace: https://huggingface.co/kova-ai/kova-tts-1
- GitHub: https://github.com/evalabs-ai/kova-tts
- Website: https://kova.ai/
- Demo: https://apps.apple.com/us/app/kova-ai-audio-series/id6744546041

## Features

- voice_cloning: yes (reference audio plus matching transcript, no fine-tuning)
- asr: no
- languages: English
- streaming: yes (Python, HTTP SSE and WebSocket)
- license: Research Only (Kova Research and Non-Commercial Model License; commercial use needs a written license)
- architecture: Llama 3.2 1B predicting 80 tokens/s discrete audio, neural codec decoder at 48 kHz
- aligner: 13.7M-parameter CTC model for word timestamps, used by cloning and timestamps
- time_to_first_audio: about 190 ms warm on RTX 5090, under 100 ms on optimized H100 serving
- sample_rate: 48 kHz mono output
- runtimes: CUDA, Apple silicon via MLX, CPU
- intended_use: long-form narration; other languages are not supported by this release
- limitations: cloning depends on reference-audio quality and an accurate transcript

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: English
- streaming: ✅
- license: Research Only

## Innovation

Kova is optimized for one use case rather than general TTS: audiobook-length narration. The design pairs a small Llama 3.2 1B token predictor with an 80-token/s codec and a dedicated 13.7M aligner, which makes transcript-anchored cloning and word timestamps possible without a large speaker encoder. Publishing the local runtime alongside a research/non-commercial license makes the engineering reproducible while keeping the app's licensed actor voices out of the release.
