---
release_date: "May 14, 2026"
model_name: "Clear"
category: "restoration"
summary: "Desert Ant Labs — on-device speech enhancement that denoizes, dereverberates and loudness-normalizes at 48 kHz, with all 492 Core ML operations on the Apple Neural Engine and LiteRT/ONNX builds for other platforms."
slug: "clear"
---

# Clear

Clear is an on-device speech enhancement model from Desert Ant Labs that reduces noise, removes room echo and normalizes loudness, outputting 48 kHz audio. On Apple platforms all 492 operations of the Core ML model run on the Neural Engine as reported by `MLComputePlan`; on iOS 27 and macOS 27 the Swift SDK uses Core AI with fp16 weights, falling back to Core ML elsewhere. A 60-second clip through the full `clear-studio` SDK pipeline runs at 413x real time on an iPhone 17 Pro using the Core AI build, versus 366x with Core ML. LiteRT `.tflite` files cover Android, Linux, Windows and the browser, and ONNX files are available for other runtimes. The SDK masters stereo channels jointly with one gain and limiter envelope, preserving the recorded stereo image. Clear does not separate sources — overlapping speakers stay overlapping. It uses the Desert Ant Labs Source-Available License, free for most apps with a commercial license required at scale.

## Links

- HuggingFace: https://huggingface.co/desert-ant-labs/clear
- Website: https://license.desertant.com/

## Features

- type: Speech Enhancement
- bandwidth_extension: no
- inpainting: no
- license: Other (Desert Ant Labs Source-Available License; commercial license required at scale)
- sample_rate: 48 kHz output
- operations: 492 Core ML operations, all on the Apple Neural Engine
- speed: 413x real time on iPhone 17 Pro via Core AI, 366x via Core ML, on a 60 s clip through the full SDK pipeline
- capabilities: denoise, dereverberate, loudness-normalize with target LUFS presets
- stereo: joint mastering with one gain and one limiter envelope; optional per-channel LUFS balancing
- runtimes: Swift SDK on Apple platforms, LiteRT on Android/Linux/Windows/browser, ONNX elsewhere
- limitations: does not separate sources; overlapping speakers remain overlapping

## Comparison

- type: Speech Enhancement
- bandwidth_extension: ❌
- inpainting: ❌
- license: Other

## Innovation

Running all 492 Core ML operations on the Neural Engine, with a measured 413x real-time factor through the whole SDK rather than just the model, makes Clear a genuine on-device enhancer rather than a cloud feature. Joint stereo mastering with a single gain and limiter envelope avoids the image collapse that per-channel normalization would cause.
