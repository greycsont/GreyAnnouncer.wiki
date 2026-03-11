The definition of a announcer folder is a folder contains a `config.ini` inside

There's a example ini format:
```
[General]
RandomizeAudioOnPlay = False
AnnouncerGUID = com.greycsont.rankannouncer

[Category:Destruction]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = Destruction.wav

[Category:Chaotic]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = Chaotic.wav

[Category:Brutal]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = Brutal.wav

[Category:Anarchic]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3.0072
AudioFiles = Anarchic.wav

[Category:Supreme]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = Supreme.wav

[Category:SSadistic]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = SSadistic.wav

[Category:SSShitstorm]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = SSShitstorm.wav

[Category:ULTRAKILL]
Enabled = True
VolumeMultiplier = 1
Cooldown = 3
AudioFiles = ULTRAKILL.wav
```

### RandomizeOnPlay
Enable this feature, when calling PlayViaIndex to play a audio, it will search exist AudioClip(Preload and Play)/files can be loaded in `AudioFiles`(Load then Play) and randomly choose one of them

### GUID
The GUID is used to determine the config's belonging of AudioAnnouncers, but it will not effect if you force yourself choose it.

### Enabled
When Enabling this, the AudioAnnouncer will avoid to play audio related to that category

### Volume
volume is in range of 0-1f, idk how to say about it but it's volume

### Cooldown
When Enabling this, after successfully played a audio, the AudioAnnouncer will refuse to play audio when gets triggered by same category

### AudioFiles
the audioFiles should put in the same folder of config.ini, you can create a new folder and put audio in but needs to add folder path at front of audio name like `AudioFiles = .\Audios\ULTRAKILL.wav`

<img width="656" height="252" alt="image" src="https://github.com/user-attachments/assets/17592951-6bb0-4a11-aeca-7e328f40ecdf" />

you can put multiple files in a single category, but don't forget to add comma(,) to split them

```
AudioFiles = ULTRAKILL.wav,Brutal.wav
```

it doesn't matter to use non-english audio name, it'll working correctly

```
AudioFiles = 选中干员1-我在这里.wav
```