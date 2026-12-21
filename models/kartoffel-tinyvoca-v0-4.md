---
release_date: "December 17, 2026"
model_name: "Kartoffel-TinyVoca v0.4"
category: "tts"
summary: "Sebastian Bodza — 31.5M German CPU TTS with 73 built-in voices, a Conformer-RoPE backbone and 2-step rectified flow, running 10.6x real time on one CPU thread."
slug: "kartoffel-tinyvoca-v0-4"
---

# Kartoffel-TinyVoca v0.4

Kartoffel-TinyVoca v0.4 is a German text-to-speech model with 73 built-in voices and a 31.5M-parameter Conformer-RoPE backbone. It pairs a 2-step residual rectified-flow mel generator with an NSF-iSTFTNet vocoder, trained on 880 hours of German speech, and runs at 10.6x real time on one CPU thread in a 60.1 MB fp16 checkpoint. CC BY 4.0.

## Links

- HuggingFace: https://huggingface.co/SebastianBodza/Kartoffel-TinyVoca-v0.4
- Demo: https://huggingface.co/spaces/SebastianBodza/Kartoffel-TinyVoca
- Predecessor: https://github.com/n4ze3m/tiny-voca

## Features

- parameters: 31.5M (60.1 MB fp16)
- voice_cloning: no (73 built-in voices)
- asr: no
- languages: German
- streaming: no
- license: CC BY 4.0
- sample_rate: 24 kHz
- architecture: 6-layer Conformer-RoPE text encoder, ConvNeXt-v2 duration predictor, Conformer prosody predictor, Conformer acoustic decoder, 2-step rectified flow
- training_data: 880 h, 558k German utterances
- speed: 10.6x real time on one CPU thread, RTF 0.0944
- runtime: PyTorch and ONNX
- g2p: bundled Apache-2.0 German dizione

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: German
- streaming: ❌
- license: CC BY 4.0

## Innovation

v0.4 replaces the 6.8M deterministic backbone of earlier versions with a 4.6x larger Conformer-RoPE stack and a 2-step flow generator jointly fine-tuned through the vocoder.
