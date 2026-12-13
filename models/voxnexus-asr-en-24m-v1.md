---
release_date: "November 27, 2026"
model_name: "VoxNexus-ASR-en-24M-v1"
category: "asr"
summary: "VoxNexus AI — 24M Zipformer transducer for English on-device ASR, supporting 0.96 s causal streaming and offline decoding from one set of weights with ONNX and 8-bit MNN exports."
slug: "voxnexus-asr-en-24m-v1"
---

# VoxNexus-ASR-en-24M-v1

VoxNexus-ASR-en-24M-v1 is a compact English automatic speech recognition model from VoxNexus AI. It is a Zipformer transducer that supports both 0.96 s causal streaming and offline decoding from one set of weights, with ONNX and 8-bit MNN exports for phones and other small devices. The technical report pairs it with a Mandarin sibling and Open VN, a unified Mandarin/English benchmark of 47 components and 1,246 hours covering 115 streaming and offline configurations. On Open VN, the 24M model reaches 13.09% English WER in 0.96 s streaming and 11.81% offline, beating much larger systems including Whisper large-v3-turbo and Canary-1B-v2 on English. On the seven public Open ASR Leaderboard sets it reaches 8.03% offline and 9.00% streaming WER. Quantized exports run faster than real time across six tested phones, including a 2 GB 32-bit device. The Hugging Face card is gated; weights are distributed under a custom non-commercial-leaning license.

## Links

- HuggingFace: https://huggingface.co/voxnexusai/VoxNexus-ASR-en-24M-v1
- arXiv: https://arxiv.org/abs/2612.14803
- GitHub: https://github.com/VoxNexusAI/voxnexus-asr-bench
- Collection: https://huggingface.co/collections/voxnexusai/voxnexus-asr
- Benchmark: https://huggingface.co/spaces/hf-audio/open_asr_leaderboard

## Features

- voice_cloning: no
- asr: yes
- languages: English
- streaming: yes (0.96 s causal)
- license: Other (custom license; card is gated)
- parameters: 24M
- architecture: Zipformer transducer (RNN-T style), one set of weights for causal and offline decoding
- exports: ONNX and 8-bit MNN
- open_vn_wer: 13.09% streaming and 11.81% offline in English
- open_asr_leaderboard_wer: 8.03% offline and 9.00% streaming on seven public English sets
- on_device: faster than real time in quantized exports on six phones down to a 2 GB 32-bit device
- limitations: card access is restricted; license is not Apache/MIT/CC

## Comparison

- languages: English
- streaming: ✅
- license: Other

## Innovation

One Zipformer transducer handles both 0.96 s causal streaming and offline decoding, so a device does not need two models for live and batch transcription. The accompanying Open VN benchmark deliberately weights noisy, far-field, accented, code-switched and child/senior speech, and the six-phone profile including a 2 GB device makes the on-device claim concrete.
