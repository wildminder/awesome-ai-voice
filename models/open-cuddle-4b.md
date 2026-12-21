---
release_date: "December 18, 2026"
model_name: "open-cuddle 4B"
category: "a2a"
summary: "clxudfast — Apache-2.0 research-preview fine-tune of Haru-4B with a merged LoRA and a separate speak/yield head, trained on 16 public calls in about 29 minutes on one 16 GB GPU."
slug: "open-cuddle-4b"
---

# open-cuddle 4B

open-cuddle 4B is a full-duplex speech model fine-tuned from Higurashi AI's Haru-4B with the training recipe from the cuddle 1 post. It trains both speaker orientations with a merged LoRA on the language model and audio projections, a frozen codec and MeanFlow head, and a separate speak/yield head. The authors describe it as a lightweight research preview, not a full reproduction of cuddle 1. Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/clxudfast/open-cuddle-4b
- Blog: https://taicu.org/cuddle
- Predecessor: https://huggingface.co/higurashi-ai/Haru-4B
- Dataset: https://huggingface.co/datasets/TheAgenticDataCompany/open-yap-1k

## Features

- parameters: 4B
- text: yes
- video: no
- audio: yes (24 kHz full-duplex)
- max_duration: not stated
- sample_rate: 24 kHz
- license: Apache-2.0
- base_model: higurashi-ai/Haru-4B
- training: LoRA r=16 merged, 1,200 steps on 16 calls (8.92 h) from Open Yap 1K, about 29 minutes on an RTX 5060 Ti 16 GB
- speak_head: separate speak/yield head (speak BCE 0.693 to 0.297)
- languages: English
- status: research preview

## Comparison

- text: ✅
- video: ❌
- audio: ✅
- max_duration: —
- sample_rate: 24 kHz
- license: Apache-2.0

## Innovation

The release shows how cheaply a Haru-based full-duplex model can be trained: a merged LoRA plus a speak/yield head on 16 public calls, with training code and adapter weights included.
