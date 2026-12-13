---
release_date: "November 6, 2026"
model_name: "Paradee-8M v1.3"
category: "tts"
summary: "Sahil Mahendrakar — 7.88M-parameter Kokoro-82M distillate with eight voices across English, Hindi, French and Spanish, shipped as one 8.5 MB int8 ONNX file running about 62x real time on a CPU thread."
slug: "paradee-8m-v1-3"
---

# Paradee-8M v1.3

Paradee-8M v1.3 is a small multilingual TTS model distilled from Kokoro-82M. At 7.88M parameters with eight voices in four languages — English, Hindi, French and Spanish — the authors describe it as the smallest single TTS model that speaks more than one language, about six times smaller than the next candidate, M5-TTS at 50M. The voice selects the language and each sentence is spoken in one language. v1.3 keeps a single 8.5 MB int8 ONNX file and roughly 62x real time on one CPU thread. It splits the model into a 4.23M text side that learns the teacher's durations, pitch, loudness and feature encodings and a 3.65M decoder trained adversarially to turn those into audio; the halves are joined without further training. Apache-2.0, matching Kokoro.

## Links

- HuggingFace: https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.3
- GitHub: https://github.com/sahilmahendrakar/paradee
- Paper: https://huggingface.co/papers/2610.06817
- Benchmark: https://huggingface.co/spaces/hf-audio/open_tts_leaderboard
- Predecessor: https://huggingface.co/sahilmahendrakar/Paradee-8M-v1.2

## Features

- voice_cloning: no (eight fixed voices)
- asr: no
- languages: English, Hindi, French, Spanish
- streaming: no
- license: Apache-2.0
- parameters: 7.88M (4.23M text side + 3.65M decoder)
- voices: 8, each fixing the language
- model_size: 8.5 MB int8 ONNX file
- speed: about 62x real time on one CPU thread
- architecture: two-stage distillation of Kokoro-82M — duration/pitch/loudness/feature prediction then adversarial decoder, joined without further training
- training: started from v1.2 and trained further on one cloud GPU; Hindi and Spanish voices weighted three times in the last round
- evaluation: 200 held-out sentences per voice for WER/CER/UTMOS/NISQA; v1.2 speed within 2% of v1.3
- limitation: sentences mixing languages are read with one language's phonemes

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: 4
- streaming: ❌
- license: Apache-2.0

## Innovation

Splitting distillation into a text side and an adversarial decoder, then joining them without further training, lets an 8M model cover four languages from a vocabulary it inherited rather than adding new components. Packaging all eight voices into one 8.5 MB int8 ONNX graph keeps the multilingual claim compatible with genuinely tiny on-device deployment.
