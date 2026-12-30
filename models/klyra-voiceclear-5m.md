---
release_date: "December 22, 2026"
model_name: "Klyra-VoiceClear-5M"
category: "restoration"
summary: "Polyvor Labs — 2.2M-parameter causal 24 kHz speech enhancer for CPU and edge, combining denoising, dereverberation, mic EQ repair and light de-clipping in one ONNX pass."
slug: "klyra-voiceclear-5m"
---

# Klyra-VoiceClear-5M

Klyra-VoiceClear-5M is an ultra-lightweight (~2.22M parameter) causal speech enhancer from Polyvor Labs that works in the 24 kHz complex STFT domain, so it is language-agnostic. It denoises, dereverberates, repairs cheap-microphone EQ and bandwidth, and de-clips in a single forward pass. It ships as ONNX FP32 (8.54 MB) and INT8 (6.74 MB) for real-time CPU inference at RTF 0.22. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Jahirrrr/Klyra-VoiceClear-5M

## Features

- type: Speech Enhancement
- bandwidth_extension: yes (cheap-mic bandwidth restoration)
- inpainting: no
- license: Apache-2.0
- parameters: ~2.22M
- sample_rate: 24 kHz
- runtime: ONNX FP32 (8.54 MB) and INT8 (6.74 MB), CPU RTF 0.216
- capabilities: denoising, dereverberation, cheap-mic EQ and bandwidth repair, light de-clipping
- evaluation: SI-SDRi +7.02 dB at 0 dB SNR on LibriTTS-R test.clean

## Comparison

- type: Speech Enhancement
- bandwidth_extension: ✅
- inpainting: ❌
- license: Apache-2.0
