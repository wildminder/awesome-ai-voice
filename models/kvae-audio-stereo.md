---
release_date: "November 25, 2026"
model_name: "KVAE-Audio-Stereo"
category: "audio_codecs"
summary: "Kandinsky Lab — stereo 48 kHz continuous audio autoencoder with 128-channel posterior latents that keeps left and right separate, aimed at high-fidelity reconstruction and as a drop-in latent space for generative audio models."
slug: "kvae-audio-stereo"
---

# KVAE-Audio-Stereo

KVAE-Audio-Stereo is the stereo release of Kandinsky Lab's KVAE-Audio autoencoder. It compresses raw stereo waveforms at 48 kHz into continuous latents with 128 posterior channels, keeping left and right as separate channels rather than folding them into a mono representation. It is designed both for faithful reconstruction across speech, music and general sound and for use as the latent space of a generative model. In the authors' internal text-to-audio pipeline, a fixed 0.6B diffusion transformer trained for 60,000 steps produced better generative quality with the KVAE stereo autoencoder than with SAME-L, Stable Audio 3's autoencoder or the LTX 2.5 audio VAE. Reconstruction is evaluated on about 13 hours of held-out true-stereo material with mel/STFT/MFCC distances, SI-SDR, PESQ and a cross-channel phase coherence metric. MIT licensed.

## Links

- HuggingFace: https://huggingface.co/kandinskylab/KVAE-Audio-Stereo
- GitHub: https://github.com/kandinskylab/kvae-audio
- Paper: https://arxiv.org/abs/2611.36545
- Website: https://kandinskylab.ai/
- Predecessor: https://huggingface.co/kandinskylab/KVAE-Audio

## Features

- type: Audio VAE
- bandwidth_extension: no
- inpainting: no
- license: MIT
- sample_rate: 48 kHz full-band
- latent_dim: 128 channels, stereo
- modalities: Speech, Music, Sound
- channels: left and right kept as separate waveform channels
- architecture: continuous autoencoder, stereo posterior latent
- generative_evaluation: fixed 0.6B diffusion transformer trained 60,000 steps on one internal general-audio dataset; compared against SAME-L, Stable Audio 3 autoencoder and LTX 2.5 audio VAE
- reconstruction_evaluation: about 13 hours of held-out true-stereo music, speech and effects; mel, STFT, MFCC, waveform L1, SI-SDR, SNR, PESQ and cross-channel phase coherence
- compression_metric: waveform samples per latent timestep at 48 kHz

## Comparison

- type: Audio VAE
- sample_rate: 48 kHz
- latent_dim: 128
- modalities: Speech, Music, Sound
- license: MIT

## Innovation

Stereo is treated as a first-class property rather than a post-hoc upmix: left and right remain separate waveform channels through a 128-channel continuous latent, and the evaluation adds cross-channel phase coherence so a reconstruction cannot score well while collapsing the stereo image. Holding the generator, data and step count fixed when swapping autoencoders isolates the latent space as the variable, which is the right experiment for a drop-in codec replacement.
