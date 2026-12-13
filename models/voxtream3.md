---
release_date: "December 6, 2026"
model_name: "VoXtream3"
category: "tts"
summary: "KTH — zero-shot full-stream TTS speaking 80 languages with a short prompt in any language, first audio in 20 ms, real-time streaming on one CPU core via GGUF and mid-utterance speaking-rate control."
slug: "voxtream3"
---

# VoXtream3

VoXtream3 is a zero-shot, full-stream text-to-speech model from KTH that speaks 80 languages in the voice of a short prompt recorded in any language. Text goes in word by word and audio comes out frame by frame, with the first packet after 20 ms and more than 10x real-time generation on an RTX 3090. Duration distribution guidance lets the target speaking rate, in syllables per second, change mid-utterance. With GGUF q8_0 weights and llama.cpp, the same model streams in real time on a single CPU core. It handles up to five minutes of speech (LibriSpeech-Long WER below 2%) and code-switching within an utterance. Trained from scratch on Emilia, HiFiTTS-2 and a broad multilingual corpus, it reaches CER below 10% on all but one of the 72 FLEURS languages. Weights are CC BY-NC 4.0.

## Links

- HuggingFace: https://huggingface.co/herimor/voxtream3
- GitHub: https://github.com/herimor/voxtream
- arXiv: https://arxiv.org/abs/2612.07804
- Demo: https://huggingface.co/spaces/herimor/voxtream3
- Dataset: https://huggingface.co/datasets/herimor/voxtream3-prompts
- Benchmark: https://github.com/5uck1ess/tts-bench
- Predecessor: https://huggingface.co/herimor/voxtream2

## Features

- voice_cloning: yes (3–15 s prompt in any language; up to 20 s used)
- asr: no
- languages: 80
- streaming: yes (20 ms first packet, full-stream word-by-word input)
- license: CC BY-NC 4.0
- architecture: full-stream transformer with duration distribution guidance, GGUF q8_0 + llama.cpp CPU path
- speaking_rate: dynamic, in syllables per second, changeable mid-utterance
- cross_lingual: a prompt in one language speaks any other; code-switching within an utterance
- speed: more than 10x real time on RTX 3090; real time on one CPU core
- long_form: up to 5 minutes; below 2% WER on LibriSpeech-Long
- multilingual_quality: CER below 10% on 71 of 72 FLEURS languages
- training_data: Emilia, HiFiTTS-2, Common Voice, Emilia other languages, CML-TTS, IndicVoices-R, Nord-Parl-TTS, WorldSpeech, EuroSpeech, KazakhTTS2, viVoice and others
- prompts: herimor/voxtream3-prompts with one male and one female voice per language

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 80
- streaming: ✅
- license: CC BY-NC 4.0

## Innovation

VoXtream3 combines four properties rarely found together: 80-language zero-shot cloning from any-language prompts, word-by-word streaming with a 20 ms first packet, a speaking-rate control signal that can move during generation, and a quantized CPU path that still streams in real time. Training from scratch across the FLEURS language set, with all but one language under 10% CER, makes the breadth more than a label.
