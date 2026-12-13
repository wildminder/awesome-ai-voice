---
release_date: "November 27, 2026"
model_name: "tiny-voca-english"
category: "tts"
summary: "oddadmix — 4.54M-parameter English TTS with eight synthetic voices in four Pair/Style combinations, trained from scratch with no cloned weights and running about 322x real time on four CPU threads."
slug: "tiny-voca-english"
---

# tiny-voca-english

tiny-voca-english is a 4.54M-parameter English text-to-speech model from oddadmix with eight voices spanning four speaking styles. It uses the original tiny-voca architecture, training code and dizione phonemizer by Muhammed Nazeem, but no tiny-voca weights were reused: it was trained from scratch on 61,989 clips (171 hours) synthesized with eight synthetic voices. The full pipeline ships in the release — text normalization, phonemization, duration/pitch/voicing/energy prediction and a generator that turns text into 24 kHz audio — and runs at about 322x real time on four CPU threads with ONNX Runtime. The authors report a local, non-official recomputation of the Open TTS Leaderboard protocol where the best voice ranks among the top English models by mean WER. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/oddadmix/tiny-voca-english
- GitHub: https://github.com/n4ze3m/tiny-voca
- Benchmark: https://huggingface.co/spaces/hf-audio/open_tts_leaderboard
- Predecessor: https://huggingface.co/n4ze3m/tiny-voca

## Features

- voice_cloning: no (eight fixed synthetic voices)
- asr: no
- languages: English
- streaming: no
- license: Apache-2.0
- parameters: 4.54M
- voices: 8, in four Pair/Style combinations
- architecture: tiny-voca — dizione phonemizer, duration/pitch/voicing/energy prediction, full generator
- sample_rate: 24 kHz output
- speed: about 322x real time on four CPU threads
- training: 200k steps on one GPU; 61,989 clips / 171 h in eight synthetic voices, from scratch, no pretrained weights
- evaluation: local recomputation of the Open TTS Leaderboard protocol (Qwen3-ASR-1.7B transcripts, pooled WER, UTMOS22), explicitly not an official leaderboard entry
- limitations: the promo female voice `pf4` scores lower on naturalness (UTMOS about 3.8) than the other voices (4.2–4.5)

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ❌
- license: Apache-2.0

## Innovation

A complete 4.54M-parameter TTS stack — normalization through waveform — that beats real time by two orders of magnitude on a CPU, with all eight voices trained from scratch rather than distilled from a larger model. The card also separates its own WER measurements from official leaderboard results instead of presenting a local recomputation as a ranking.
