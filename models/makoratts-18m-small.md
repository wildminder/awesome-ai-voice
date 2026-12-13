---
release_date: "December 7, 2026"
model_name: "MakoraTTS 18M Small"
category: "tts"
summary: "Izahat2 — 18.2M English TTS adapted from Kyutai Pocket-TTS with voice cloning, streaming, 21 emotion tags, 9 vocal events and 3 styles, reaching about 7.5x real time on a laptop CPU."
slug: "makoratts-18m-small"
---

# MakoraTTS 18M Small

MakoraTTS 18M Small is an English text-to-speech model from Izahat2 based on Kyutai's Pocket-TTS and adapted for English. It has 18.2M parameters, supports voice cloning from a reference WAV and streams chunk by chunk. Its tokenizer carries 33 inline tags — 21 emotions, 9 vocal events and 3 speaking styles — that prompt the model, though the authors note the audible result can vary. On an Intel Core i7-13650HX with four PyTorch threads, a 3.20-second sample generated in 0.427 seconds (RTF 0.134, about 7.5x real time). The repository includes the tokenizer, architecture config and an inference script for CPU and CUDA. The original Pocket-TTS license, CC BY 4.0, is retained.

## Links

- HuggingFace: https://huggingface.co/Izahat2/MakoraTTS-18M-Small
- Predecessor: https://huggingface.co/kyutai/pocket-tts

## Features

- voice_cloning: yes (reference WAV prompt)
- asr: no
- languages: English
- streaming: yes (`--stream` CLI and chunk-wise Python API)
- license: CC BY 4.0
- parameters: 18.2M
- inline_tags: 33 — 21 emotions, 9 vocal events, 3 speaking styles
- base_model: Kyutai Pocket-TTS, adapted for English
- speed: 0.427 s for a 3.20 s sample on Intel Core i7-13650HX with 4 threads (RTF 0.134)
- runtimes: CPU and CUDA via PyTorch
- default_voice: shared Pocket-TTS voice, replaceable with `--voice-prompt`
- caveat: tag prompts do not guarantee the intended audible emotion or event

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: English
- streaming: ✅
- license: CC BY 4.0

## Innovation

Pocket-TTS's compact streaming architecture is extended with a 33-tag English tokenizer, giving a small model explicit emotion, vocal-event and style controls without a separate conditioning network. At 18M parameters it remains CPU-friendly while exposing both cloning and streaming.
