---
release_date: "November 10, 2026"
model_name: "VoxMel"
category: "tts"
summary: "VoxDance Lab — tokenizer-free autoregressive TTS that models mel spectrograms directly through a fixed invertible Haar transform, with zero-shot English/Mandarin voice cloning in 0.3B and 0.6B checkpoints."
slug: "voxmel"
---

# VoxMel

VoxMel is an open-weight zero-shot TTS model from VoxDance Lab that removes the learned acoustic tokenizer from autoregressive speech synthesis. Instead of predicting VAE latents or discrete codes, it applies a fixed, exactly invertible two-axis Haar transform to the mel spectrogram: a decoder-only Transformer with a flow-matching head generates the coarse frames one at a time, and two non-autoregressive tiers restore the temporal and frequency residuals without feeding them back into the autoregressive history. A frozen Vocos vocoder renders the reconstructed mel into 24 kHz audio. Released in 0.6B and 0.3B checkpoints for English and Mandarin, with a short reference recording and its exact transcript used for voice cloning. Code and weights are Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/VoxDance-Lab/VoxMel-0.6B
- GitHub: https://github.com/VoxDance-Lab/VoxMel
- arXiv: https://arxiv.org/abs/2611.20254
- Demo: https://voxdance.github.io/voxmel-demo/
- Collection: https://huggingface.co/VoxDance-Lab

## Features

- parameters: 0.6B and 0.3B checkpoints
- voice_cloning: yes (zero-shot from a short reference clip and its exact transcript)
- asr: no
- languages: English, Mandarin
- streaming: no
- license: Apache-2.0
- architecture: decoder-only Transformer + flow-matching head, fixed two-axis Haar wavelet decomposition, two non-autoregressive residual tiers
- acoustic_target: Coarse-Mel with temporal and frequency residuals; no learned tokenizer
- vocoder: frozen Vocos at 24 kHz
- text_frontend: Qwen2.5 tokenizer
- training_data: 100K hours of Emilia
- results: 1.51% WER / 0.738 SIM test-en and 1.29% CER / 0.755 SIM test-zh for the supervised model; GRPO improves to 1.15% WER / 0.753 SIM and 1.17% CER / 0.776 SIM
- distilled_variants: two-step and four-step flow-head students
- inference: 32 solver steps with guidance (3.5, 3.0) in the demo comparison
- scope: short-form English and Mandarin; long-form and multi-speaker dialogue listed as future work

## Comparison

- voice_cloning: ✅
- asr: ❌
- languages: English, Mandarin
- streaming: ❌
- license: Apache-2.0

## Innovation

The novelty is making mel spectrograms — a training-free, information-rich target — usable as the acoustic target for autoregressive TTS. A fixed invertible Haar transform splits the mel into coarse content plus temporal and frequency residuals; only the coarse frames enter the autoregressive history, while the residuals are recovered in parallel passes. That removes the learned compression encoder that caps fidelity in VAE-based systems while keeping next-frame prediction stable. GRPO post-training and flow-head distillation to two and four steps show the coarse-frame formulation also supports standard reinforcement learning and inference acceleration.
