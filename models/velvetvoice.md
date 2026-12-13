---
release_date: "November 28, 2026"
model_name: "VelvetVoice"
category: "tts"
summary: "Yatharth Sharma — lightweight one-step flow-matching TTS with streaming, zero-shot voice cloning and text-prompted voice control, running from 60x to 600x real time on GPU in roughly 250 MB to under 2 GB of RAM."
slug: "velvetvoice"
---

# VelvetVoice

VelvetVoice is a compact text-to-speech model built on a one-step flow-matching architecture. It supports zero-shot voice cloning, preset characters and text-prompted voice generation — emotion, pitch, timbre and speed can be requested in the prompt — along with low-latency streaming and complex text normalization. The authors report 60x–600x real time on GPU and 2x–20x on CPU, with memory use from about 250 MB to under 2 GB. It builds on the MNN-Pocket-0.3B small language model and a Granite retrieval component for text handling. Model weights are CC BY 4.0 and the code is Apache-2.0, permitting research, personal and commercial use with attribution.

## Links

- HuggingFace: https://huggingface.co/YatharthS/VelvetVoice
- GitHub: https://github.com/ysharma3501/VelvetVoice

## Features

- voice_cloning: yes (zero-shot)
- asr: no
- languages: English
- streaming: yes (low latency)
- license: CC BY 4.0 (weights; code Apache-2.0)
- architecture: one-step flow matching
- text_prompted_voice: yes (emotion, pitch, timbre, speed)
- preset_characters: yes
- text_normalization: yes (complex forms)
- speed: 60x–600x real time on GPU, 2x–20x on CPU
- memory: about 250 MB to under 2 GB RAM
- base_model: taobao-mnn/MNN-Pocket-0.3B

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: English
- streaming: ✅
- license: CC BY 4.0

## Innovation

A single flow-matching step is the core efficiency claim: the model avoids the iterative decoding that usually makes flow-based TTS expensive, while retaining prompt-controlled emotion, pitch, timbre and speed and a zero-shot cloning path. Packaging that in a few hundred megabytes with streaming output makes it a practical browser/edge option rather than only a server model.
