---
release_date: "November 19, 2026"
model_name: "Lip Service"
category: "tts"
summary: "Lip Service is an open-source voice engine that sings from a written score, sings in choirs and speaks from text, in English, on a CPU with no GPU; Rust engine with no third-party crates, Python package, command line, browser (WebAssembly) build and MCP server; about 56 MB of models; AGPL-3.0."
slug: "lipservice"
---

# Lip Service

**Lip Service** is an open-source voice engine that **sings from a
written score** and **speaks from text**, in English, on a CPU. It
needs no GPU and no hosted service. The engine is **Rust with no
third-party crates** and ships as a Python package (`pip install
lipservice`), a command line (`cargo install lipservice`), a
**WebAssembly build that runs in a browser tab**, and an **MCP
server** (`lipservice mcp`) so a language model can write a song and
have it sung.

A song is plain text: one word a line, with a note for each of its
syllables (`star G4:2`), plus tempo, rests, slurs and vibrato. The
pitch that is written is the pitch that is sung. A **choir** is
several parts, each with its own voice and song; the singers sit left
to right, drift a little off the beat and the pitch, take breaths in
the rests, and go through a room, in stereo. Speech is ordinary
text-to-speech with rate, pitch shift and a subset of **SSML**.

Every clip can also write **timing data**: phones, words, sung notes,
breaths, pitch and loudness, in samples, and per video frame how open
and how round each mouth is. That is enough to drive lip sync from the
same file as the sound.

The models are fetched on first use (about 56 MB for the default
quality, each file checked against a published SHA-256) and kept;
after that nothing is sent to or asked of any server. The voices were
trained on **LibriTTS-R**; the sung pitch motion was measured from
**VocalSet**. There is no voice cloning. The project is before 1.0 and
says its song format and API will still change.

## Links

- GitHub: https://github.com/gileshall/lipservice
- Website: https://lipservice.dev
- Demo: https://lipservice.dev/play/
- PyPI: https://pypi.org/project/lipservice/

## Features

- parameters: about 48M for the default `hifi` quality with one voice loaded (speech model 14.1M, route to sound 24.7M, letter-to-sound 5.6M, pause model 3.4M, voice 0.1M), about 45M for `fast`; almost all stored as int8
- voice_cloning: no (fixed named voices, female and male, trained on LibriTTS-R)
- asr: no
- languages: English
- streaming: no (a call returns the whole clip)
- license: AGPL-3.0 (engine and trained models; a commercial license is offered for closed-source use)
- singing: yes, from a plain-text score (a word a line, a note for each syllable); the written pitch is the sung pitch
- choirs: several parts with a voice each, seated left to right, through a room, stereo output
- speech: text-to-speech with rate, pitch shift, seed and a subset of SSML (`break`, `prosody`, `emphasis`, `say-as`, `phoneme`, `sub`)
- timing_output: phones, words, notes, breaths, pitch and loudness as JSON; per-frame mouth shapes for lip sync
- sample_rate: 24,000 Hz (mono; choirs in stereo)
- footprint: about 56 MB of models for the default `hifi` quality, 52 MB for `fast`, 99 MB for everything
- inference: CPU only; kernels for arm64, x86-64 (AVX2 + FMA) and WebAssembly
- speed: 12x real time on `hifi` and 23x on `fast`, one core of an Apple M3 Max (project's own measurement, 2026-11-18); on a Raspberry Pi 4, four seconds of speech take about 7 seconds at `fast`
- runtime: Rust engine with no third-party crates; Python 3.9+ wheels for macOS on Apple silicon and Linux on x86-64 and arm64
- interfaces: Python API, command line, C ABI, browser module, MCP server (`say`, `sing`, `choir`, `voices`, `devices`)
- training_data: LibriTTS-R (speech and voices), VocalSet (sung pitch motion), CMU Pronouncing Dictionary (pronunciation)
- version: 0.2.1 (November 28, 2026)

## Comparison

- voice_cloning: ❌
- asr: ❌
- languages: English
- streaming: ❌
- license: AGPL-3.0
