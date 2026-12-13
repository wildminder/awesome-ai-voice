---
release_date: "December 7, 2026"
model_name: "HarmoChrono"
category: "restoration"
summary: "VoVanPhuc — compact causal 16 kHz and 48 kHz voice isolators in four presets, running strictly in real time on CPU and in the browser through WebGPU/WASM with 37x–140x less streaming state RAM than Inworld RT 58M."
slug: "harmochrono"
---

# HarmoChrono

HarmoChrono is a family of compact causal streaming voice isolators from VoVanPhuc, with four presets: `pro` and `base` at 48 kHz and `pro_16k` and `base_16k` at 16 kHz. They are designed for local CPU, browser (WebGPU/WASM) and real-time voice AI pipelines such as Pipecat, LiveKit and WebRTC. The INT8 presets range from 13.1 MB to 27.6 MB and run in strict real time on four CPU threads with 50–53 ms delay; streaming state RAM is 6.52–24.68 MB versus 914.4 MB for Inworld RT 58M. Every preset ships pure ONNX Opset-17 graphs in FP32, FP16, INT8 and optional INT4 forms with no custom ops and no PyTorch dependency. On LibriSpeech Babble the Pro preset cuts WER to 44.89% versus 57.09% for Inworld RT 58M, and on DNS-2020 with reverb it reaches PESQ 1.90 and SDR +5.2 dB. Code, SDK and demos are Apache-2.0; pre-trained checkpoints are CC BY-NC-SA 4.0.

## Links

- HuggingFace: https://huggingface.co/VoVanPhuc/HarmoChrono
- Demo: https://huggingface.co/spaces/VoVanPhuc/HarmoChrono
- Dataset: https://huggingface.co/datasets/SPARCO-project/benchmark_DEMAND_noise

## Features

- type: Voice Isolation
- bandwidth_extension: no
- inpainting: no
- license: CC BY-NC-SA 4.0 (checkpoints; code and SDK Apache-2.0)
- presets: pro 48 kHz at 22.6M, base 48 kHz at 12.5M, pro_16k and base_16k
- model_sizes: 13.1 MB base_16k, 24.7 MB pro_16k, 15.5 MB base, 27.6 MB stem-protected INT8 pro
- latency: 50.0 ms for pro_16k, 52.67 ms for pro
- streaming_state_ram: 24.68 / 10.03 MB at 48 kHz and 16.08 / 6.52 MB at 16 kHz
- formats: pure ONNX Opset-17 FP32/FP16/INT8 plus optional INT4 with `com.microsoft::MatMulNBits`
- runtimes: Python, browser WebGPU and WASM, C++, mobile; no PyTorch dependency
- quality: 44.89% / 47.79% LibriSpeech Babble WER versus 57.09% for Inworld RT 58M; PESQ 1.90 and SDR +5.2 dB on DNS-2020 with reverb
- pipelines: Pipecat, LiveKit, WebRTC
- version: v1.1.0 adds native 16 kHz presets and 74% lower bystander leakage during pauses

## Comparison

- type: Voice Isolation
- bandwidth_extension: ❌
- inpainting: ❌
- license: CC BY-NC-SA 4.0

## Innovation

The state-size number is the differentiator: a causal band-split design keeps streaming memory in single-digit to tens of megabytes instead of the nearly 1 GB reported for Inworld RT 58M, and exporting to plain ONNX Opset-17 lets the same checkpoint run in a browser or on a phone without custom operators. Publishing 16 kHz presets alongside 48 kHz ones acknowledges that voice AI pipelines often run at 16 kHz.
