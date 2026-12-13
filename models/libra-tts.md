---
release_date: "November 19, 2026"
model_name: "Libra-TTS"
category: "tts"
summary: "Ekam — 0.3B multilingual TTS distilled from Qwen3-TTS with low-rank SVD and GRPO, covering 16 languages in eight voices with the lowest English error rate among the open models tested and fast Apple/NVIDIA/CPU inference."
slug: "libra-tts"
---

# Libra-TTS

Libra-TTS is a 0.3B-parameter multilingual text-to-speech model from Ekam, distilled from a fine-tuned Qwen3-TTS-12Hz-1.7B-CustomVoice teacher. A 14-layer low-rank talker and a five-layer residual-code predictor are built from the teacher's own weights through SVD, then trained on over 9,000 hours of teacher speech and finished with online GRPO on the model's own readings in all 16 languages. The result has eight voices, 12 speaking styles, sentence-by-sentence language detection and code-switching, and a 24 kHz output through the shared Qwen3-TTS codec decoder. The authors report 1.64% English WER — below Magpie-357M, Kokoro-82M and both Qwen3-TTS sizes — and a 1.77% ten-language average, beating the 1.7B and 0.6B teachers at a sixth and a third of the size. It runs through MLX on Apple silicon, PyTorch with CUDA graphs on NVIDIA GPUs, and ONNX Runtime on any CPU. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Ekam/Libra-TTS
- Demo: https://huggingface.co/spaces/Ekam/Libra-TTS
- Predecessor: https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice

## Features

- parameters: 307M talker plus 114M Qwen3-TTS codec decoder
- voice_cloning: no (eight preset voices)
- asr: no
- languages: 16 (English, Chinese, Japanese, Korean, German, French, Spanish, Italian, Portuguese, Russian, Arabic, Hindi, Punjabi, Bengali, Urdu, Indonesian)
- streaming: no
- license: Apache-2.0
- voices: 8
- speaking_styles: 12
- architecture: 14-layer low-rank talker + 5-layer residual-code predictor built by SVD from the teacher, Qwen3-TTS 12 Hz codec decoder
- training: over 9,000 hours of teacher speech, then online GRPO in all 16 languages
- language_handling: detects language sentence by sentence; one text can mix languages
- english_wer: 1.64%
- ten_language_average_wer: 1.77% versus 2.75% for Qwen3-TTS 1.7B and 2.62% for 0.6B
- speed: 7.7x real time per sentence on MacBook Pro, 8.7x on RTX 3090; 44x/72x on long text; 2.4x on CPU with ONNX
- runtimes: MLX, PyTorch with CUDA graphs, ONNX Runtime
- sample_rate: 24 kHz output

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: 16
- streaming: ❌
- license: Apache-2.0

## Innovation

SVD decomposition of the teacher's own weights gives a compact student without designing a new architecture from scratch, and the final GRPO round is run on the student's own speech across all 16 languages, cutting the ten-language average error from 1.93% to 1.77%. The result expands Qwen3-TTS's ten-language coverage to 16 while staying below the teacher's error rates at a fraction of the size, and the three runtimes make the small model genuinely portable.
