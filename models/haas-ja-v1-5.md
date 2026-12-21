---
release_date: "December 18, 2026"
model_name: "Haas-ja-v1.5"
category: "asr"
summary: "Third Intelligence — Apache-2.0 Japanese FastConformer-TDT ASR with streaming, verbatim or intended output modes, speaker focus mode and on-device Core ML, GGUF and ONNX builds."
slug: "haas-ja-v1-5"
---

# Haas-ja-v1.5

Haas-ja-v1.5 is Third Intelligence's Japanese speech recognition model and the successor to Haas-ja-v1.0. It is a FastConformer encoder with a Token-and-Duration Transducer decoder whose prediction network uses Kimi Delta Attention. The same weights transcribe offline and as a live stream, can output verbatim or cleaned-up "intended" text, and offer a focus mode that follows an enrolled speaker among overlapping voices. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/third-intelligence/Haas-ja-v1.5
- GitHub: https://github.com/third-intelligence/Haas-ASR
- Demo: https://third-intelligence-haas-ja-v1-5.hf.space/longform
- Blog: https://third-intelligence.com/ja/posts/haas-ja-v1-5-release
- Benchmark: https://huggingface.co/datasets/third-intelligence/asr-ja-bench
- Predecessor: https://huggingface.co/third-intelligence/Haas-ja-v1.0

## Features

- languages: Japanese
- streaming: yes (0.56–1.12 s algorithmic latency, 0.8 s default)
- license: Apache-2.0
- architecture: FastConformer encoder plus TDT decoder with Kimi Delta Attention prediction network (NeMo)
- cer: 5.11% weighted CER strict on asr-ja-bench v2.0
- output_mode: verbatim or intended per call; punctuation F1 81.2
- focus_mode: follows one enrolled speaker among overlapping voices
- speed: RTFx 23,217 on one NVIDIA H200
- runtimes: NeMo, Core ML, GGUF, ONNX Runtime

## Comparison

- languages: Japanese
- streaming: ✅
- license: Apache-2.0

## Innovation

One set of weights covers offline, streaming and noise-robust use, with a selectable verbatim/intended output style and speaker focus mode.
