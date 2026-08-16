# ComfyUI H3 Native Audio Lock

A custom ComfyUI node for **MiniMax H3** that replaces the audio component of an H3 audio/video latent with user-supplied audio.

The node encodes the supplied audio using the H3 audio VAE, locks the resulting audio latent at its clean state, and configures the H3 model to denoise the **video component only** while still allowing the model to attend to the locked audio.

### Node

**MiniMax H3 Native Exact-Audio Lock**

**Inputs:**

* `model` — MiniMax H3 model
* `av_latent` — Joint H3 audio/video latent
* `audio_vae` — H3 audio VAE
* `audio` — Audio to lock into the H3 latent

**Outputs:**

* `model` — Modified H3 model
* `av_latent` — H3 AV latent with the supplied audio locked
* `exact_audio` — Original input audio

### Original Source

This node was originally part of the following project:

https://github.com/Shrek3OnVH5/MiniMax-H3-NativeAudio-MusicVideo-Workflow/tree/master/custom_nodes/ComfyUI-H3-NativeAudioLock
