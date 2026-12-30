---
release_date: "December 22, 2026"
model_name: "Skydive Duo"
category: "a2a"
summary: "Full-duplex speech-to-speech model that listens while it speaks, bridging a frozen Qwen3.8-27B language model to speech towers through a differentiable latent bridge."
slug: "skydive-duo"
---

# Skydive Duo

Skydive Duo is a full-duplex speech model that can listen while it speaks: if a question is corrected mid-answer, it can pause, take in the correction and change course. A differentiable latent bridge lets a speech tower and a frozen language model exchange information before a transcript exists. The repo ships three speech checkpoints — Duo for full-duplex interaction, Audio MoT for recognition and synthesis, and EditX for rendering text plans. CC0-1.0.

## Links

- HuggingFace: https://huggingface.co/Skywalker0410/SkydiveDuo
- GitHub: https://github.com/Skywalker-yqz/SkydiveDuo
- arXiv: https://arxiv.org/abs/2612.27098
- Website: https://skywalker-yqz.github.io/SkydiveDuo/
- ModelScope: https://www.modelscope.ai/models/Skywalker0410/SkydiveDuo

## Features

- parameters: 27B backbone plus speech towers (15B variant withdrawn)
- license: CC0-1.0
- text: yes
- video: no
- audio: yes (full-duplex speech in and out)
- max_duration: not stated
- sample_rate: not stated
- duplex: full duplex (listens while speaking)
- base_model: Qwen/Qwen3.8-27B
- checkpoints: Duo (full-duplex), Audio MoT (recognition and synthesis), EditX (text-plan rendering and speech continuation)
- codec: DuoCodec

## Comparison

- text: ✅
- video: ❌
- audio: ✅
- max_duration: —
- sample_rate: —
- license: CC0-1.0

## Innovation

A differentiable latent bridge connects speech towers to a frozen language model before any transcript is available, so the listening stream can reach the reasoning stack directly.
