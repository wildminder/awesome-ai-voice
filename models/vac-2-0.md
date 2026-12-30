---
release_date: "December 28, 2026"
model_name: "VAC 2.0"
category: "tts"
summary: "Seedyai — 9.91M-parameter, 8-voice TTS in English, Hindi, Spanish and French, shipped as ONNX and PyTorch at 24 kHz."
slug: "vac-2-0"
---

# VAC 2.0

VAC 2.0 is a compact 9.91M-parameter text-to-speech model with eight voices across English, Hindi, Spanish and French, trained from random initialization. It ships as an inference-only bundle: fp32 ONNX (44.2 MB), INT8 ONNX (10.8 MB), stripped PyTorch weights and a local web demo. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Seedyai/Vac-2.0
- Demo: https://huggingface.co/spaces/Seedyai/Vac-2.0-demo

## Features

- parameters: 9.91M (4.23M text model + 5.68M decoder)
- voice_cloning: no (8 fixed voices)
- asr: no
- languages: 4 (English, Hindi, Spanish, French)
- streaming: yes (sentence-chunked playback in the demo server)
- license: Apache-2.0
- sample_rate: 24 kHz
- voices: 8 (af_heart, af_bella, am_echo, bm_george, hf_beta, hm_omega, ef_dora, ff_siwis)

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: 4
- streaming: ✅
- license: Apache-2.0
