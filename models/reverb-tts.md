---
release_date: "October 1, 2026"
model_name: "Reverb-TTS"
category: "tts"
summary: "Software Mansion — 297M zero-shot voice-cloning TTS distilled and pruned from OmniVoice, ranked fastest and #1 of 11 full-coverage models on the Open TTS Leaderboard with int8/int4 and ExecuTorch on-device builds."
slug: "reverb-tts"
---

# Reverb-TTS

Reverb is a 297M-parameter text-to-speech model from Software Mansion designed for high-quality zero-shot voice cloning: a few seconds of a person's speech plus its transcript is enough to speak any text in that voice, carrying timbre, prosody and emotion. It starts from OmniVoice, a 0.6B masked-diffusion model over audio-codec tokens, then prunes the text vocabulary from 151,676 to 62,035 tokens and KV groups from 8 to 6, retrains in seven languages and applies several rounds of iterative DPO with a judge fitted to human preferences. The result is less than half the size of its base. On the Open TTS Leaderboard snapshot of 21 November 2026 (v1.7.1) it ranks #1 of 11 models with full language coverage and is the fastest in the set, with English cloning WER of 0.78. Speed reaches 232.3x real time on an H200 at batch 32. Code is Apache-2.0 and weights are CC BY-NC 4.0.

## Links

- HuggingFace: https://huggingface.co/software-mansion/Reverb-TTS
- GitHub: https://github.com/software-mansion-labs/Reverb-TTS
- Demo: https://huggingface.co/spaces/software-mansion/Reverb-TTS
- Benchmark: https://huggingface.co/spaces/hf-audio/open_tts_leaderboard
- Website: https://docs.swmansion.com/runntime/zoo/text-to-speech/
- Predecessor: https://huggingface.co/k2-fsa/OmniVoice

## Features

- voice_cloning: yes (3–10 s clean reference with exact transcript)
- asr: no
- languages: 7 (English, German, French, Spanish, Italian, Polish, Portuguese)
- streaming: no
- license: CC BY-NC 4.0 (weights; code Apache-2.0)
- parameters: 297M
- architecture: pruned and distilled OmniVoice masked-diffusion codec-token TTS with iterative DPO post-training
- speed: 232.3x real time on H200 and 164.9x on RTX 5090 at batch 32; over 20x on Apple M4 Pro; 21.6x on iPhone 17 with ExecuTorch MLX plus Core ML codec
- open_tts_leaderboard: #1 of 11 models with full coverage, RTFx #1, #2 English UTMOS; English cloning WER 0.78
- on_device: int8 and int4 weights plus ExecuTorch programs for Apple GPU (MLX), Android Vulkan and WebGPU via ruNNtime
- voices: 16 preset voices as ready-encoded codec codes
- codec_tokenizer: Higgs Audio v2 tokenizer from eustlb
- limitations: only its seven languages; unpredictable output on other languages or scripts

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: 7
- streaming: ❌
- license: CC BY-NC 4.0

## Innovation

The gain comes from a concrete recipe rather than a new architecture: aggressively prune OmniVoice's text vocabulary and KV groups, retrain in seven languages, then align with human preference through iterative DPO. The 297M model beats its 613M/810M base on the Open TTS Leaderboard while being the fastest model in the comparison, and int8/int4 plus ExecuTorch programs make that quality available on phones and in browsers.
