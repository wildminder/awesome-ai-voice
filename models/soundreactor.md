---
release_date: "December 14, 2026"
model_name: "SoundReactor"
category: "a2a"
summary: "Sony — frame-level streaming video-to-audio model that generates synchronized 48 kHz sound for video, with OGameData and VGGSound checkpoints and matching causal/noncausal VAEs."
slug: "soundreactor"
---

# SoundReactor

SoundReactor is Sony's video-to-audio generation model, trained with diffusion pre-training followed by ECT training on the GNSE-T2 architecture. It ships two checkpoints: `ogame` (OGameData) and `vggsound` (VGGSound), each paired with its own VAE, PCA and latent statistics. Generation runs at 48 kHz from 30 fps video, with NFE 4 by default and NFE 1 or 2 also supported. Code and weights are Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Sony/SoundReactor
- GitHub: https://github.com/SonyResearch/soundreactor
- Paper: https://openreview.net/forum?id=Fi3Wob8YyE
- Demo: https://anonymous-sr-submission.github.io/
- Dataset: https://huggingface.co/datasets/koichisaito/SoundReactor-VGGSounder-Evals

## Features

- parameters: not stated
- text: no
- video: yes (30 fps input, at least 8 s)
- audio: no
- max_duration: 8 s default (longer via NTK context)
- sample_rate: 48 kHz
- license: Apache-2.0
- architecture: GNSE-T2 diffusion transformer with frame-level streaming, diffusion pre-training plus ECT
- checkpoints: ogame (OGameData) and vggsound (VGGSound), EMA step 200,000
- vae: causal and noncausal encoder/decoder pairs matched to each checkpoint
- sampling: NFE 4 default, NFE 1 and 2 supported
- paper: TMLR, OpenReview Fi3Wob8YyE

## Comparison

- text: ❌
- video: ✅
- audio: ❌
- max_duration: 8 s
- sample_rate: 48 kHz
- license: Apache-2.0

## Innovation

SoundReactor makes video-to-audio streaming at the frame level rather than generating a fixed clip at once, and pairs each checkpoint with its own causal or noncausal VAE so the encoder side can trade latency for context.
