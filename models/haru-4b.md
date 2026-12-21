---
release_date: "November 12, 2026"
model_name: "Haru-4B"
category: "a2a"
summary: "Higurashi AI — 4B multilingual full-duplex spoken dialogue model at 7.5 Hz frames that listens and speaks simultaneously, with character cards and reference-clip voice control."
slug: "haru-4b"
---

# Haru-4B

Haru-4B is a low-latency multilingual full-duplex spoken dialogue model from Higurashi AI. Every 133 ms it takes one frame of user audio and produces one frame of its own audio and text, summing user audio, model audio and model text into a single language-model position. A text card sets the character and a short reference clip sets the voice. It is released as a pretrained base model for research. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/higurashi-ai/Haru-4B
- GitHub: https://github.com/higurashi-ai/Haru
- Blog: https://blog.higurashi.ai/melte/haru4b/

## Features

- parameters: 4B (bfloat16, about 10.5 GB)
- text: yes (text tokens emitted alongside audio)
- video: no
- audio: yes (24 kHz speech in and out)
- max_duration: not stated
- sample_rate: 24 kHz
- license: Apache-2.0
- architecture: Qwen3.5-4B language model, VibeVoice codec and MeanFlow head at 7.5 Hz frames
- languages: English, Spanish, Portuguese, German, French, Chinese, Japanese, Russian, Korean
- voice_control: 3 s to 3 min reference clip; character via text card
- memory: about 12 GB GPU
- runtime: PyTorch, MLX, vLLM-Omni plugin

## Comparison

- text: ✅
- video: ❌
- audio: ✅
- max_duration: —
- sample_rate: 24 kHz
- license: Apache-2.0

## Innovation

Haru sums user audio, its own previous audio and its previous text token into one language-model position per 133 ms frame, and predicts continuous 64-dimensional speech latents with a one-step MeanFlow head instead of discrete audio tokens.
