---
release_date: "December 17, 2026"
model_name: "Talos Voice 7B"
category: "a2a"
summary: "Liam — full-duplex speech-to-speech fine-tune of NVIDIA PersonaPlex 7B that changes only the assistant's self-identity via a merged LoRA."
slug: "talos-voice-7b"
---

# Talos Voice 7B

Talos Voice 7B is a full-duplex speech-to-speech conversational model built by fine-tuning NVIDIA PersonaPlex 7B (Moshi architecture with the Mimi codec). A LoRA trained on 220 short spoken Q&A pairs was merged into the base weights to change only the model's self-identity: it introduces itself as Talos Voice, names Talos o1 as its companion text model, and credits Liam. Knowledge and capabilities are unchanged from PersonaPlex. Weights are under the NVIDIA Open Model License.

## Links

- HuggingFace: https://huggingface.co/liam2828/Talos-Voice-7B
- Website: https://officialtalos.vercel.app/
- Predecessor: https://huggingface.co/nvidia/personaplex-7b-v1

## Features

- parameters: 7B
- text: no
- video: no
- audio: yes (full-duplex speech in and out)
- max_duration: not stated
- sample_rate: 24 kHz
- license: NVIDIA Open Model License
- architecture: Moshi 7B language model with Mimi codec, full-duplex speech-to-speech
- base_model: nvidia/personaplex-7b-v1
- fine_tuning: merged LoRA on 220 spoken identity Q&A pairs
- change_scope: self-identity only; everything else unchanged from PersonaPlex
- languages: English
- limitations: answered 11 of 14 held-out identity questions; sometimes mentions Talos unprompted

## Comparison

- text: ❌
- video: ❌
- audio: ✅
- max_duration: —
- sample_rate: 24 kHz
- license: NVIDIA Open Model License

## Innovation

The fine-tune is deliberately narrow: a single identity LoRA merged into PersonaPlex, with the training pairs and voice prompts published so the change is inspectable.
