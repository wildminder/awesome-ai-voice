---
release_date: "November 14, 2026"
model_name: "Inworld Voice Isolator"
category: "restoration"
summary: "Inworld — Apache-2.0 48 kHz voice isolation that removes noise, music and competing voices while preserving the speaker's own voice and nonverbal sounds, with offline and 63 ms-latency streaming checkpoints."
slug: "voice-isolator"
---

# Inworld Voice Isolator

Inworld Voice Isolator v1 is a pair of 48 kHz voice-isolation models that remove surrounding sound from speech while leaving the target voice — including its laughter, breaths and sighs — as recorded. The offline checkpoint is two-sided over 8 s chunks; the realtime checkpoint is causal with trained 0, 20 or 40 ms look-ahead and 63 ms algorithmic latency at 20 ms. Both use the same architecture: each frame's spectrum is split into 46 bands, tokenized at width 512, then refined by seven alternating blocks. Subtracting the output from the input yields the removed background. The authors are careful to call this denoising, not restoration — it restores no lost bandwidth and is not a speaker selector; restoration is planned for v2. Trained on about 10,000 hours of unique audio, with code and weights under Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/inworld/voice-isolator
- GitHub: https://github.com/inworld-ai/voice-isolator
- Demo: https://github.com/inworld-ai/voice-isolator/blob/main/demo/README.md
- Benchmark: https://github.com/inworld-ai/voice-isolator/blob/main/bench/README.md

## Features

- type: Voice Isolation
- bandwidth_extension: no
- inpainting: no
- license: Apache-2.0
- parameters: 64.0M offline / 58.2M realtime
- sample_rate: 48 kHz mono
- architecture: 46-band spectral tokenizer at width 512, seven alternating refinement blocks
- offline_model: voice-isolator-v1 — bidirectional over 8 s chunks with 2 s overlap
- realtime_model: voice-isolator-v1-realtime — causal, 0/20/40 ms trained look-ahead, 63 ms algorithmic latency at 20 ms
- training_data: approximately 10,000 hours of unique audio, paired speech with noise, music, rooms, transient events and competing talkers
- behavior: preserves the speaker's own nonverbal sounds, level and timing; invents nothing; does not separate two speakers
- runtimes: CUDA, Apple Metal (mps) and CPU; CLI and Python SDK
- evaluation: Inworld VIBE (Voice Isolation Benchmark and Evals), separate denoising and restoration boards

## Comparison

- type: Voice Isolation
- bandwidth_extension: ❌
- inpainting: ❌
- license: Apache-2.0

## Innovation

The useful distinction here is scope: v1 targets denoising rather than the broader "speech enhancement" claim, and the card draws the line explicitly — it will not pick one speaker out of a crowd and will not rebuild missing bandwidth. Publishing both a bidirectional 64M offline model and a causal 58M model with 63 ms latency from one architecture, plus the VIBE benchmark that scores them separately from restoration systems, gives a clean baseline for the voice-isolation layer in live speech pipelines.
