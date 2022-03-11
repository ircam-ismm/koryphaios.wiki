Koryphaios allows you to create your own synthesizers to expand the sonic palette of your compositions.  
You will need a basic knowledge of the javascript syntax and of the [WebAudioAPI](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API).

For this, open the controller interface in the web browser and take a look at the 'plugin scripting' section. Multiple text editors are available for customizing different part of the application. Let's focus on the 'synthesizers' editor.

Create a new synthesizer by entering the name of your choice in the field above the editor and pressing ctrl/cmd + s.  
A code template should have appeared in the text editor. This template corresponds to the 'sine' synthesizer available by default in the application.    

[IMAGE]  

This template is in itself a class definition comprised of different functions. Your own template should at least contain the same functions. For a basic use of the scripting option you will only need to : 

1. Define the audio graph of your synthesizer in the `constructor` function by creating audio nodes, connecting them and storing the source nodes (e.g. oscillators, buffer sources) in the `this.sources` array.
2. Define `set XXX` fonctions for parameters you want to manipulate in your composition (e.g. frequency, modulation parameters, delay times, etc...)

Unless your are doing advanced stuff you should not modify the `connect`, `disconnect`, `start` and `stop` functions.  

Once you are done and provided that you code is working, your synthesizer can be used in the rest of the application like any other synthesizer.  
The script you have written can be found in `path_to_koryphaios/src/clients/player/audio/user-scripts` and can be shared with other users.