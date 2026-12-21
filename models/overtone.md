---
release_date: "December 12, 2026"
model_name: "Overtone"
category: "restoration"
summary: "mrfakename — 48 kHz stereo audio bandwidth extension and codec restoration in 2 flow-matching steps, restoring compressed or low-passed music and audio with 30.8M and 18.7M checkpoints."
slug: "overtone"
---

# Overtone

Overtone restores compressed or band-limited stereo audio (MP3, AAC, Ogg Vorbis, Opus and low-passed tracks) to 48 kHz stereo in two flow-matching steps. It operates directly in cubic-compressed Mid/Side complex STFT space with a 2D Conv U-Net and an Axial DiT bottleneck, without a separate neural vocoder. Two checkpoints are provided: a 30.8M base model and an 18.7M small model. The release is experimental and outputs can still contain audible artifacts. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/mrfakename/overtone
- GitHub: https://github.com/fakerybakery/overtone
- Demo: https://huggingface.co/spaces/mrfakename/overtone-demo

## Features

- type: Bandwidth Extension
- bandwidth_extension: yes
- inpainting: no
- license: Apache-2.0
- parameters: 30.8M base / 18.7M small
- sample_rate: 48 kHz stereo
- architecture: 2D Conv U-Net with Axial DiT bottleneck in complex STFT Mid/Side space, 2 flow-matching steps
- speed: about 1.4x real time for base and 4.2x for small on MPS fp16
- inputs: MP3, AAC, Ogg Vorbis, Opus and low-passed audio
- status: experimental, audible artifacts possible

## Comparison

- type: Bandwidth Extension
- bandwidth_extension: ✅
- inpainting: ❌
- license: Apache-2.0

## Innovation

Overtone works directly on complex STFT Mid/Side spectra with a two-step flow model, restoring bandwidth and codec damage without a separate neural vocoder.
