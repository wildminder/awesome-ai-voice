---
release_date: "November 28, 2026"
model_name: "Quack TTS"
category: "tts"
summary: "Duckwork AI — 35.5M-parameter English TTS that runs on a laptop CPU with two synthetic voices, int8 ONNX and MLX builds, 13x real time on one Apple M4 thread and a typical sentence in about 0.1 s on GPU."
slug: "quack-tts"
---

# Quack TTS

Quack TTS is a small English text-to-speech model from Duckwork AI that runs on a laptop CPU. Its 35.5M parameters include the whole path: a 16.4M acoustic model in the style of Matcha-TTS with a duration predictor and a 10-step flow-matching decoder, a 5.6M grapheme-to-phoneme model for unseen words, and the 13.5M Vocos vocoder at 24 kHz. Weights ship as int8, about 39 MB total. Two voices, Brook and Harbor, are each mixes of two LibriTTS-R readers and imitate no real person; both were chosen by UTMOS from 2,315 training readers and checked in a blind listening test. On an Apple M4 one CPU thread generates speech at 13x real time; the MLX build does a typical sentence in about 0.1 s on GPU, and the ONNX Web build reaches about 5x real time in the browser. Trained from scratch on openly licensed audiobook speech. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/duckwork-ai/quack-tts
- GitHub: https://github.com/duckwork-ai/quack-tts
- Website: https://huggingface.co/spaces/duckwork-ai/quack-tts
- Dataset: https://huggingface.co/datasets/mythicinfinity/libritts_r

## Features

- voice_cloning: no (two fixed voices, each a mix of two readers)
- asr: no
- languages: English
- streaming: no
- license: Apache-2.0
- parameters: 35.5M total (16.4M acoustic, 5.6M G2P, 13.5M Vocos)
- voices: Brook and Harbor, synthetic mixes that imitate no real person
- model_size: about 39 MB in int8
- architecture: rule-based text normalizer, G2P, Matcha-TTS-style duration predictor and 10-step flow-matching decoder, Vocos 24 kHz vocoder
- speed: 13x real time on one Apple M4 CPU thread; about 0.1 s per sentence with MLX on M4 GPU; about 5x real time in browser ONNX
- evaluation: Whisper WER on 500 held-out LibriTTS-R test-clean sentences and Gradium TTS hard cases
- training_data: openly licensed audiobook speech, from scratch
- runtimes: Python/PyTorch, MLX Swift, ONNX Runtime Web with matching int8 weights

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ❌
- license: Apache-2.0

## Innovation

Counting every component makes the 35.5M number comparable rather than flattering, and the int8 ONNX weights produce the same durations and mel spectrograms within tight rounding error across Python, browser and MLX runtimes. The two voices are deliberately synthetic mixes of training readers, which avoids presenting a cloned individual as a licensed product voice.
