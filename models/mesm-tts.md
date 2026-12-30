---
release_date: "November 5, 2026"
model_name: "mesm-tts"
category: "tts"
summary: "Mesmer — ten tiny English voices that run in the browser via WebAssembly, with the smallest cold app at 0.61 MB and up to 1,641x real time on one CPU core."
slug: "mesm-tts"
---

# mesm-tts

mesm-tts packages ten small English text-to-speech voices distilled from Kokoro-82M, Phonon-31m-en and Paradee-8M v1.1, shipped as ONNX and as a WebAssembly engine (pdn) that runs fully on-device in the browser. The Heart v5.9 voices fit in a 0.61–0.78 MB cold app and reach up to 1,641x real time on one CPU thread, with first audio in 1.3–3.0 ms. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/mesmertech/mesm-tts
- Website: https://mesmer.tools

## Features

- parameters: not stated (0.61–6.5 MB model bundles)
- voice_cloning: no
- asr: no
- languages: 1 (English)
- streaming: yes (first audio 1.3–3.0 ms)
- license: Apache-2.0
- sample_rate: 24 kHz
- voices: 10 (Heart, Wren, Everly, Hadley, Bryony, Maeve, Miles, Trevor, Edwin, Hugh)
- runtime: ONNX and WebAssembly (pdn), CPU only
- speed: up to 1,641x real time on one CPU thread

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: 1
- streaming: ✅
- license: Apache-2.0

## Innovation

A custom WebAssembly engine and compact lossless phonemizer bring the whole cold browser app — model, engine and G2P — under 1 MB.
