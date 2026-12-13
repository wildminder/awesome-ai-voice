---
release_date: "November 25, 2026"
model_name: "TontaubeV1.1 Flash"
category: "tts"
summary: "Craitech — single-voice Apache-2.0 TTS that streams from the first frame in 133 ms chunks at roughly 25–30x real time on GPU and 2–4x on CPU, with first audio after about 10 ms."
slug: "tontaube-v1-1-flash"
---

# TontaubeV1.1 Flash

TontaubeV1.1 Flash is the fast, single-voice build of the Tontaube family. It streams speech in 133 ms frames with the first audio after about 10 ms on an NVIDIA GPU, where one stream runs at roughly 25–30x real time and an RTX 3090 serves over 100x combined across many streams. On CPU it still reaches about 2–4x real time on Linux, Windows and macOS, and it can run inside Chrome on the user's machine. The model uses a single-voice encoder that maps that voice's VibeVoice latents into 16 values per frame at 7.5 Hz, a Qwen3-0.6B backbone that reads text character by character, and a codec decoder that expands the values back to audio. A pitch-jump detector listens during streaming to catch artifacts without adding latency. Unlike the other TontaubeV1.1 weights, Flash is released under Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/TontaubeAI/TontaubeV1.1-Flash
- GitHub: https://github.com/craitech/tontaube
- Predecessor: https://huggingface.co/TontaubeAI/TontaubeV1.1

## Features

- voice_cloning: no (single voice, Marcus)
- asr: no
- languages: English
- streaming: yes (133 ms frames, first audio about 10 ms)
- license: Apache-2.0
- architecture: single-voice VibeVoice-latent encoder at 7.5 Hz and 16 values per frame, Qwen3-0.6B-Base character-level backbone, codec decoder
- speed: 25–30x real time on GPU; over 100x combined on an RTX 3090; 2–4x on CPU
- quality_control: zero-latency pitch-jump detector during streaming
- sample_rate: 48 kHz
- runtimes: NVIDIA GPU, CPU (Linux, Windows, macOS), in-browser on Chrome
- deployment: Python streaming API or `tontaube serve --model flash`

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ✅
- license: Apache-2.0

## Innovation

Flash gives up multilingual voice cloning in exchange for a radically small token representation — 16 values per 133 ms frame — and an Apache-2.0 license, then spends that budget on latency: about 10 ms to first audio, streaming from the first frame, and CPU/in-browser execution. The in-stream pitch-jump detector addresses a common failure mode of highly compressed acoustic latents without adding delay.
