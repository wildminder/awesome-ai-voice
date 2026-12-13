---
release_date: "November 1, 2026"
model_name: "PiVo-1.4M"
category: "tts"
summary: "Empero AI — 1,401,562-parameter English TTS including its vocoder, running entirely on CPU with NumPy and ONNX Runtime in two fixed voices with no teacher, speaker encoder or network access at inference."
slug: "pivo-1-4m"
---

# PiVo-1.4M

PiVo is an experiment in how few parameters a voice needs: 1,401,562 learned parameters including the vocoder, split into a 584,965-parameter acoustic model and an 816,597-parameter neural vocoder. It is an English TTS model with two fixed voices that runs locally on a CPU with NumPy and ONNX Runtime — no PyTorch, teacher model, speaker encoder or network connection at inference. The acoustic model predicts vocoder features phone by phone with durations and 40-sample subframes; training discriminators are not part of the release. The voices were recorded with a Qwen3-TTS Base teacher through VoiceDesign, giving about 12.29 hours of audio (10.77 hours after silence trimming) split into 8,362 training, 114 validation and 152 test utterances. The authors stress these recordings are not a general English benchmark. Code and acoustic weights are Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/empero-ai/PiVo-1.4M
- Benchmark: https://huggingface.co/spaces/hf-audio/open_tts_leaderboard

## Features

- voice_cloning: no (two fixed English voices)
- asr: no
- languages: English
- streaming: no
- license: Apache-2.0
- parameters: 1,401,562 total (584,965 acoustic + 816,597 vocoder)
- sample_rate: 16,000 Hz mono float32 PCM output
- architecture: small convolutional acoustic model with phone durations and 40-sample subframes plus a neural vocoder
- runtime: NumPy and ONNX Runtime on CPU; no PyTorch, teacher, speaker encoder or network at inference
- input_limit: 2,000 characters and 512 frontend tokens by default
- text_handling: short all-caps words such as CPU are spelled out letter by letter
- training_data: about 12.29 hours (10.77 h trimmed) of Qwen3-TTS Base VoiceDesign speech in two voices
- quantization: ONNX graphs match the PyTorch model closely; quantized versions not tested

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ❌
- license: Apache-2.0

## Innovation

Counting the vocoder in the parameter budget makes the 1.4M figure an honest end-to-end number rather than an acoustic-model-only claim. With all inference in NumPy and ONNX Runtime on a CPU, and no teacher or speaker encoder at runtime, PiVo is a useful lower bound for what a fully local English voice requires.
