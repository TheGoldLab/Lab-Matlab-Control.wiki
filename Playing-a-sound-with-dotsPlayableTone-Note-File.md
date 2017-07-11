Getting a sound to play using dotsPlayable is fairly straightforward. At its core it relies on Matlab's built in audioplayer function. 

A user is not expected to create a dotsPlayable object by itself but to use one of the three sub-classes, dotsPlayableTone, dotsPlayableNote, and dotsPlayableFile. The majority of audio properties are defined within the dotsPlayable classdef, with the individual sub-classes having only a few unique properties. 

The Playables demo has a pretty good sample of the individual features that can be adjusted. However, some properties are not automatically defined so a user will need to input some properties values before a sound can play. 

Lets start with creating a simply tone. 

```
toney = dotsPlayableTone
```
You should see something like this in the command window.
```
toney = 

  dotsPlayableTone with properties:

          frequency: []
             player: []
          isAudible: 1
          intensity: 1
    sampleFrequency: 44100
      bitsPerSample: 16
           duration: []
         soundsPath: '~'
           waveform: []
       lastPlayTime: []
```
However, there are a few steps before a tone will be played. 