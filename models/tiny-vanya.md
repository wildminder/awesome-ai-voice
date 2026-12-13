---
release_date: "November 26, 2026"
model_name: "Tiny Vanya"
category: "tts"
summary: "Region23 — small Russian TTS with male and female voices that also reads English words and sentences, trained from scratch on the tiny-voca recipe and running offline on laptop CPUs and iPhone/Mac through Core ML."
slug: "tiny-vanya"
---

# Tiny Vanya

Tiny Vanya (Малёк Ванёк) is a small Russian text-to-speech model from Region23 with two fixed voices, male M1 and female F1. It also reads English sentences and English words inside Russian text. The model runs offline on a laptop CPU, on a server without a GPU, and on iPhone or Mac through Core ML, where it is split into a durations package and a speech package because the number of audio frames depends on predicted durations. It started from the tiny-voca recipe but was trained from scratch with no pretrained weights: Qwen3-TTS 1.7B Base recorded about 72 hours of Russian speech in two voices plus 15 hours of English and mixed sentences, and every clip was checked by Whisper. The first tiny-voca-style version sounded robotic in Russian, so training was changed to show the model real pitch and harmonic locations. Code is Apache-2.0; weights and the stress dictionary are OpenRAIL, which allows commercial use subject to use restrictions.

## Links

- HuggingFace: https://huggingface.co/region23/tiny-vanya
- GitHub: https://github.com/region23/tiny_vanya
- Predecessor: https://github.com/n4ze3m/tiny-voca

## Features

- voice_cloning: no (two fixed voices)
- asr: no
- languages: Russian, English words and sentences
- streaming: no
- license: OpenRAIL-M (weights and stress dictionary; code Apache-2.0)
- voices: M1 male and F1 female
- architecture: tiny-voca-style acoustic model plus separate vocoder, with explicit pitch and harmonic conditioning
- training_data: about 72 h of Russian in two voices plus 15 h of English and mixed sentences, recorded by Qwen3-TTS 1.7B Base and checked with Whisper
- text_front_end: eSpeak NG for Russian with RUAccent stress and ё dictionaries; dizione with tiny-voca-english fixes for English
- runtimes: ONNX, Core ML and PyTorch; one call speaks at most 32 s with automatic splitting for longer text
- version: v0.4 released November 28, 2026; v0.4.11 fixed pitch shifting and voice defaults
- limitations: only two fixed voices; no voice cloning
- packaging_note: the Protect AI scanner flag on `code/*.whl` is a documented false positive; the wheel is a zip of Python sources, not a TorchScript model

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: Russian, English
- streaming: ❌
- license: OpenRAIL-M

## Innovation

The Russian-quality fix is the interesting part: rather than changing the model family, training was conditioned on real pitch and harmonic positions, which the authors say removed the robotic quality of the straight tiny-voca recipe. Combined with an English front end inherited from tiny-voca-english and Core ML packaging designed around duration-dependent frame counts, the result is a genuinely offline Russian/English voice on Apple devices.
