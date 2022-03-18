![SimpleOsc](img/default_synths/buffer_schema.png)

This synth lets you play an audio buffer. Can be summoned by the name `buffer`.   
The soundfile must be stored in the directory `path_to_koryphaios/soundbank/`.

## Parameters 

- **buffer**:   
 	Lets you specify the name of the file to play. For instance if you want to play the file `my_sound.wav`, **buffer** should be set to `my_sound`.
 	
- **playbackRate**:  
	Lets you set the playback rate of the soundfile (1.0 is default speed).  
	Can be a fixed value or a Max `function`.
