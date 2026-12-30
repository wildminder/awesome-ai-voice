---
release_date: "December 12, 2026"
model_name: "Trelis Speaker Separation 1"
category: "restoration"
summary: "Trelis — 48 kHz multi-speaker separation for 1 to N speakers across 9 languages with zero caller hints, built on a split w2v-BERT encoder and 4-step flow matching."
slug: "speaker-separation-1"
---

# Trelis Speaker Separation 1

Trelis Speaker Separation 1 separates a mono mixture into per-speaker 48 kHz tracks for 1 to N speakers across nine languages without enrollment clips or manual speaker timestamps. It splits a 24-layer w2v-BERT encoder into per-speaker branches conditioned on 12.5 Hz speaker-activity probabilities and decodes through a 4-step flow-matching bridge into VoxCPM2's AudioVAE at 48 kHz. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Trelis/speaker-separation-1
- Demo: https://huggingface.co/spaces/Trelis/speaker-separation-1

## Features

- type: Speaker Separation
- bandwidth_extension: no
- inpainting: no
- license: Apache-2.0
- sample_rate: 48 kHz
- languages: 9 (English, Spanish, Portuguese, French, German, Mandarin, Japanese, Arabic, Hindi)
- speakers: 1 to N (up to 14 on the hosted API)
- runtime: PyTorch safetensors, ZeroGPU Space
- architecture: split 24-layer w2v-BERT encoder + 48.8M DiT flow matching + AudioVAE V2

## Comparison

- type: Speaker Separation
- bandwidth_extension: ❌
- inpainting: ❌
- license: Apache-2.0

## Innovation

Zero-hint separation: a self-extracted voice reference from solo frames replaces external enrollment, and a cross-speaker attention layer coordinates overlapped frames jointly.
