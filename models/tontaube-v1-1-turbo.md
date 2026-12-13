---
release_date: "November 30, 2026"
model_name: "TontaubeV1.1 Turbo"
category: "tts"
summary: "Craitech — streaming TTS that keeps TontaubeV1.1's voice cloning and five style sliders, starts audio in 25 ms on an RTX 5090 and runs in real time on a desktop CPU with no PyTorch."
slug: "tontaube-v1-1-turbo"
---

# TontaubeV1.1 Turbo

TontaubeV1.1 Turbo is the low-latency streaming model of the TontaubeV1.1 family. It keeps the family's prosody, voice cloning and five style sliders but replaces the decoder path with the VibeVoice-1.5B acoustic decoder, so audio leaves the server in short steps rather than whole segments. On an RTX 5090 the first audio arrives in 25 ms with `start_mode=fast` (40 ms with the default `natural`) and a stream runs at about 22x real time. A desktop AMD Ryzen 7 5800X runs about 0.8–1x real time without a GPU, using a CPU engine that needs no PyTorch. The GPU path works from 4 GB cards upward, choosing bf16 or quantized adapters by GPU tier. Weights use the Tontaube Community Model License 1.0; VibeVoice and DualCodec components keep their own MIT terms.

## Links

- HuggingFace: https://huggingface.co/TontaubeAI/TontaubeV1.1-Turbo
- GitHub: https://github.com/craitech/tontaube
- Benchmark: https://github.com/craitech/tontaube/blob/v1.4.1/BENCHMARKS.md
- Predecessor: https://huggingface.co/TontaubeAI/TontaubeV1.1

## Features

- voice_cloning: yes (TontaubeV1.1 cloning path with five style sliders)
- asr: no
- languages: English, German, Spanish, French, Italian, Dutch, Portuguese
- streaming: yes (25 ms first audio on RTX 5090 in fast mode)
- license: Other (Tontaube Community Model License 1.0)
- architecture: TontaubeV1.1 predictors with VibeVoice-1.5B acoustic decoder and DualCodec codebooks
- speed: about 22x real time on RTX 5090; roughly real time on an 8-core Ryzen 7 5800X
- gpu_tiers: bf16 adapter for GPUs of 11.5 GiB or more; quantized layers for cards down to 4 GB
- cpu_engine: x86-64 with AVX2, FMA and F16C; no GPU and no PyTorch; 1.5 GB `cpu/` folder
- sampling: 24-step default sampler, 16 steps under the GPU serving profile
- deployment: Tontaube inference server with `/stream` endpoint returning raw 16-bit PCM
- third_party: VibeVoice-1.5B and DualCodec under MIT; CB0 derived from Qwen3-1.7B under Apache-2.0

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 7
- streaming: ✅
- license: Other

## Innovation

Turbo keeps the quality-oriented predictors of TontaubeV1.1 but swaps in a streaming acoustic decoder so audio can be emitted in short steps instead of segment by segment — the measured consequence is 25 ms to first audio on an RTX 5090. Publishing both a bf16 and a quantized GPU profile plus a no-PyTorch x86 CPU engine makes the same model deployable from 4 GB GPUs down to desktop CPUs.
