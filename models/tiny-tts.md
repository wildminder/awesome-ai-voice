---
release_date: "December 12, 2026"
model_name: "Tiny-TTS"
category: "tts"
summary: "Scicom-intl — CPU-only ONNX expressive TTS in four sizes (48M–76M) with 21–23 voices across English, German, Spanish, French, Malay and Manglish, still in progress."
slug: "tiny-tts"
---

# Tiny-TTS

Tiny-TTS is a family of small CPU-only expressive text-to-speech models from Scicom-intl, split into an `am` model that predicts a mel spectrogram and pitch curve from text and a `voc` model that produces 24 kHz audio. Four variants ship — `xl` and `xxl`, each with and without the Malaysian voices — covering 21 to 23 fixed speakers in four to seven languages. The release is explicitly in progress: models, scores and the card are replaced as training continues. No license is declared on the model card.

## Links

- HuggingFace: https://huggingface.co/Scicom-intl/Tiny-TTS

## Features

- parameters: 48.3M–76.0M across variants
- voice_cloning: no (21–23 fixed voices)
- asr: no
- languages: English, German, Spanish, French, Malay, Manglish (4 or 7 per model)
- streaming: no
- license: Other (no license declared on the model card)
- sample_rate: 24 kHz
- variants: xl, xxl, xl-without-malaysian, xxl-without-malaysian
- formats: float32 and int8 ONNX weights
- speed: 10x–49x real time on one CPU thread
- status: research preview, updated as training continues

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: 7
- streaming: ❌
- license: Other

## Innovation

Tiny-TTS targets one-core CPU deployment with predicted-MOS-driven sizing, and adds Malay and Manglish voices to the English, German, Spanish and French set.
