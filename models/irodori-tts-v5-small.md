---
release_date: "December 7, 2026"
model_name: "Irodori-TTS-v5-Small"
category: "tts"
summary: "Aratako — Japanese RF-DiT TTS with zero-shot cloning, text-based voice and style captions, inline tags and continuation, plus integrated SilentCipher watermarking."
slug: "irodori-tts-v5-small"
---

# Irodori-TTS-v5-Small

Irodori-TTS-v5-Small is the fifth generation of Aratako's Japanese text-to-speech model, built on a Rectified Flow Diffusion Transformer over continuous DACVAE latents. One model accepts text with tags, reference speech, a voice caption, a style caption and preceding audio, enabling zero-shot cloning, voice design without a reference, style control and continuation. Generations cover up to 60 seconds and carry SilentCipher watermarks. MIT.

## Links

- HuggingFace: https://huggingface.co/Aratako/Irodori-TTS-v5-Small
- GitHub: https://github.com/Aratako/Irodori-TTS
- Demo: https://huggingface.co/spaces/Aratako/Irodori-TTS-v5-Small-Demo
- arXiv: https://arxiv.org/abs/2612.20156
- Predecessor: https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small

## Features

- parameters: 1.19B (F32, measured)
- voice_cloning: yes (up to 120 s of reference audio)
- asr: no
- languages: Japanese
- streaming: no
- license: MIT
- voice_design: yes (free-form voice caption in Japanese or English)
- style_control: yes (style caption plus inline tags)
- continuation: yes
- max_duration: 60 s per generation
- watermark: SilentCipher
- architecture: Rectified Flow Diffusion Transformer over DACVAE latents

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: Japanese
- streaming: ❌
- license: MIT

## Innovation

v5 splits speaker identity and delivery into separate Voice and Style caption encoders while keeping inline tags for local control, and folds watermarking into the generated output.
