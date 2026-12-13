---
release_date: "December 9, 2026"
model_name: "LongCat-AudioDiT2-NAR-3.5B"
category: "tts"
summary: "Meituan LongCat — 3.5B non-autoregressive diffusion TTS with a unified post-training recipe that combines few-step distillation and speech-reward reinforcement learning, including 2-step and 16-step checkpoints."
slug: "longcat-audiodit2-nar-3-5b"
---

# LongCat-AudioDiT2-NAR-3.5B

LongCat-AudioDiT2-NAR-3.5B is the non-autoregressive 3.5B release in Meituan LongCat's diffusion TTS family. The project introduces a block-autoregressive variant and a unified post-training framework for both autoregressive and non-autoregressive diffusion TTS, combining few-step distillation with reinforcement learning. This repository ships two variants: `nft/`, reward-fine-tuned with Negative-aware Fine-Tuning and 16 denoising steps with APG, and `dmdr/`, distilled to 2 steps for faster inference by combining Distribution Matching Distillation and NFT in one run. The authors report 7–20x inference speedups from distillation and find that reinforcing the teacher before distillation yields larger gains than reinforcement during student distillation. Voice cloning uses a bundled reference clip and transcript; output is mono at 24 kHz. Weights are MIT; bundled UMT5 components are Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-NAR-3.5B
- GitHub: https://github.com/meituan-longcat/LongCat-AudioDiT2
- Successor: https://huggingface.co/meituan-longcat/LongCat-AudioDiT2-AR-2.5B
- Predecessor: https://github.com/meituan-longcat/LongCat-AudioDiT

## Features

- voice_cloning: yes (bundled reference audio plus transcript)
- asr: no
- languages: Chinese, English
- streaming: no
- license: MIT (bundled UMT5 components Apache-2.0)
- parameters: 3.5B
- architecture: non-autoregressive diffusion transformer
- variants: nft with 16 denoising steps and APG; dmdr distilled to 2 steps
- post_training: Negative-aware Fine-Tuning with speech rewards, Distribution Matching Distillation, and combined DMDR
- speed: 7–20x faster inference from few-step distillation
- sample_rate: 24 kHz mono output
- evaluation: RTFx on Seed-ZH with one NVIDIA H800, LoRA adapters attached during evaluation
- finding: reinforcing the teacher before distillation gives larger gains than reinforcement during student distillation; full pipeline needs no paired speech supervision

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: Chinese, English
- streaming: ❌
- license: MIT

## Innovation

Treating reinforcement learning and distillation as one post-training stage rather than separate pipelines is the contribution: DMDR keeps more of the teacher's quality while cutting denoising to two steps. The ablations also identify teacher quality as the bottleneck and show that improving the teacher first beats adding reinforcement to the student, which is a useful result for anyone distilling diffusion TTS.
