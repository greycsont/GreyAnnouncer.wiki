### Volume
Yeahyeahyeah it's volume, will multiply to category's volume and send to AudioSource

### Play Strategy
- Independent: when one audio is playing and other one is also wants to, these two will not affect each other

- Override: will override existing playing audio

### Load Strategy
- Load then play: when trying to play a audio, it will search the available files in AudioFiles, load from disk then plays
reduces RAM uses but more latency & IO's pressure

- Preload and play: it will load all available audio to the memory, when play it will gets clip from cache then play
reduces latency but heavily uses of RAM

THe Preload and play will likely to remove BTW™

### Enable FFmpeg
After enabling this, when the files are not match to unity's AudioType (tbh the code base's AudioType check is worse as fuck), it will directly throw it to FFmpeg to load it

Please don't add some files without audio, that'll fuck you computer

### Muffle sound when under water
when enter the water, AudioSource will get a LowPassFilter to muffle sounds, if you don't know what that mean please go to 5-1 and fire a shot under water