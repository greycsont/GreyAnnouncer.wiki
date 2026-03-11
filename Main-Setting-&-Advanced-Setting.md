### Volume
Yeahyeahyeah it's volume, will multiply to category's volume and send to AudioSource

### Play Strategy
- Independent: when one audio is playing and other one is also wants to, these two will not affect each other

### Load Strategy
- Load then play: when trying to play a audio, it will search the available files in AudioFiles, load from disk then plays

reduces RAM uses but more latency & IO's pressure

- Preload and play: it will load all available audio to the memory, when play it will gets clip from cache then play

reduces latency but heavily uses of RAM