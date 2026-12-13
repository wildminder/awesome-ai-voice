---
release_date: "November 10, 2026"
model_name: "TontaubeV1.1"
category: "tts"
summary: "Craitech — multilingual streaming TTS built from four cascaded Qwen3-derived codebook predictors and DualCodec, with zero-shot voice cloning from up to 60 seconds, five style sliders and a 6.4 GB download that runs on small GPUs and CPUs."
slug: "tontaube-v1-1"
---

# TontaubeV1.1

TontaubeV1.1 is a multilingual text-to-speech model from Craitech built around four causal codebook predictors: CB0 generates semantic audio and duration from text, while progressively smaller CB1–CB3 models add acoustic detail. The trunks are derived from Qwen3-1.7B (CB0) and Qwen3-0.6B (CB1–CB3), with the language-model output head replaced by a two-layer audio-token head; the four streams are decoded with DualCodec. Text uses character-level tokenization with compact BPE-encoded language and style controls, and five public style sliders are exposed. English and German are the primary languages, with Spanish, French, Italian, Dutch and Portuguese included but not comparatively evaluated. The release supports zero-shot cloning from 5–60 s of clean speech, WAV generation and low-latency MP3/Opus streaming, and runs on small GPUs and CPUs. Weights use the Tontaube Community Model License 1.0, which is not an open-source license.

## Links

- HuggingFace: https://huggingface.co/TontaubeAI/TontaubeV1.1
- GitHub: https://github.com/craitech/tontaube
- Successor: https://huggingface.co/TontaubeAI/TontaubeV1.1-Turbo

## Features

- voice_cloning: yes (5–60 s clean single-speaker reference)
- asr: no
- languages: English, German, Spanish, French, Italian, Dutch, Portuguese
- streaming: yes (WAV, MP3 and Opus via the inference server)
- license: Other (Tontaube Community Model License 1.0)
- architecture: four cascaded causal codebook predictors — CB0 from Qwen3-1.7B, CB1–CB3 from Qwen3-0.6B — with DualCodec decoding
- style_control: five sliders via BPE-encoded tags
- download_size: about 6.4 GB
- voice_cloning_reference: 5–60 seconds of speech with matching transcript
- decoding: DualCodec; optional small VibeVoice adapter refines acoustic latents; recognizer on CB0 output improves correctness
- inference: vLLM backend on NVIDIA GPUs, or CPU through the inference server
- quantization: users can build their own int8 builds with `tontaube quantize`
- limitations: no comparative quality claims for the five secondary languages; license restricts use

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 7
- streaming: ✅
- license: Other

## Innovation

Rather than one large token predictor, TontaubeV1.1 uses a cascade of four progressively smaller Qwen3-derived predictors, each replacing the LM head with a shallow audio-token head — semantic content and duration come first, acoustic detail is added in three cheaper passes. Character-level text and BPE-encoded style/language tags keep the controls compact, and the design yields a 6.4 GB release that still supports long-form generation, cloning and streaming on modest hardware.
