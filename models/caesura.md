---
release_date: "December 3, 2026"
model_name: "Caesura"
category: "tts"
summary: "Manifestro — 0.6B conversational TTS for Kazakh, Russian and English that adds its own fillers, pauses and hesitations, with 23 invented voices and a liveliness dial."
slug: "caesura"
---

# Caesura

Caesura is a 0.6B speech language model trained on unscripted conversation: fillers, pauses and hesitations come from the model itself rather than from tags or text rewriting. One dial sets how lively the speech is (level 0 calm, 1 lively, 2 very lively), and an optional emotion prompt pushes the delivery. It speaks Kazakh, Russian and English in 23 built-in voices or a voice cloned from a 3–10 s clip. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/manifestro/caesura-0.6B
- GitHub: https://github.com/Manifestro/caesura
- arXiv: https://arxiv.org/abs/2612.05410
- Demo: https://huggingface.co/spaces/manifestro/caesura
- Website: https://manifestro.io/models/caesura
- PyPI: https://pypi.org/project/caesura-tts/

## Features

- parameters: ~620M
- voice_cloning: yes (3–10 s reference clip)
- asr: no
- languages: 3 (Kazakh, Russian, English)
- streaming: yes (0.46 s to first audio on an A10G)
- license: Apache-2.0
- sample_rate: 24 kHz
- voices: 23 built-in, invented by the model
- controls: liveliness level 0–2, optional emotion (happy, sad, angry, surprised, fearful)

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 3
- streaming: ✅
- license: Apache-2.0

## Innovation

Instead of hand-placed hesitation tags, Caesura learns disfluencies from real conversational speech so pauses, "um"s and restarts appear on their own.
