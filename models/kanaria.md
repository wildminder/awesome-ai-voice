---
release_date: "December 9, 2026"
model_name: "Kanaria v1.0"
category: "asr"
summary: "Parakeet Inc — 262M Japanese RNN-T speech recognition model with ONNX exports tuned for fast CPU inference, trained on about 44,300 hours and benchmarked on five asr-ja-bench sets."
slug: "kanaria"
---

# Kanaria v1.0

Kanaria v1.0 is a Japanese speech recognition model from Parakeet Inc with approximately 262M parameters. The release provides RNN-T ONNX exports for transcribing individual utterances, with q8 and FP32 encoders plus a Python example for sherpa-onnx. The final training epoch used about 44,300 hours of Japanese speech, and parts of the model were initialized from ReazonSpeech k2 v2 and ModernBERT-Ja-70M. Accuracy is reported as strict, flexible and kana CER on five asr-ja-bench test sets using the jacer metrics, with a duration-weighted mean. CPU speed was measured with sherpa-onnx 2.0.3 on four P-cores of an Intel i9-12900K over 500 utterances, three runs, median RTF. The model weights and ONNX exports are Apache-2.0; ModernBERT-derived parts retain MIT terms. A companion app, Parapper, uses Kanaria for real-time microphone and system-audio transcription.

## Links

- HuggingFace: https://huggingface.co/Parakeet-Inc/kanaria
- GitHub: https://github.com/Parakeet-Inc/Parapper-ASR
- Benchmark: https://huggingface.co/datasets/third-intelligence/asr-ja-bench
- Predecessor: https://huggingface.co/reazon-research/reazonspeech-k2-v2

## Features

- voice_cloning: no
- asr: yes
- languages: Japanese
- streaming: no (utterance-level transcription; real-time use is through the Parapper app)
- license: Apache-2.0 (ModernBERT-derived parts MIT)
- parameters: approximately 262M
- architecture: RNN-T with quantized or FP32 ONNX encoder, decoder and joiner
- training_data: about 44,300 hours of Japanese speech in the final epoch
- evaluation: strict/flex/kana CER with jacer on five asr-ja-bench sets, duration-weighted mean
- cpu_benchmark: sherpa-onnx 2.0.3 on four i9-12900K P-cores, 500 utterances x 3 runs, median RTF
- input_duration: about 0.09 to 60 s per utterance

## Comparison

- languages: Japanese
- streaming: ❌
- license: Apache-2.0

## Innovation

Kanaria targets the often-neglected Japanese CPU inference path: plain ONNX RNN-T exports, a quantized encoder, and benchmarks that report three CER conventions rather than one. Training on 44,300 hours and publishing the full five-set evaluation makes it a reproducible baseline for Japanese ASR on ordinary hardware.
