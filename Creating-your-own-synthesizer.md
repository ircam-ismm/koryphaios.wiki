Koryphaios allows you to create your own synthesizers to expand the sonic palette of your compositions.  
You will need a basic knowledge of the javascript syntax and the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API).

For this, open the controller interface in the web browser and take a look at the 'plugin scripting' section. Multiple text editors are available for customizing different part of the application. Let's focus on the 'synthesizers' editor.

Create a new synthesizer by entering the name of your choice in the field above the editor and pressing `ctrl/cmd + s`.  
A code template should have appeared in the text editor. This template corresponds to the 'sine' synthesizer available by default in the application.    

<figure>
    <img align="center" width="400" alt="template" src="img/synth_scripting/template.png">
</figure>


This template is in itself a class definition comprised of different functions. Your own template should at least contain the same functions. For a basic use of the scripting option you will only need to define the audio graph of your synthesizer in the `constructor` function by creating audio nodes, connecting them and storing the source nodes (e.g. oscillators, buffer sources, anything creating sound) in the `this.sources` array.


Unless you know what you are doing you should not modify the `connect`, `disconnect`, `start` and `stop` functions.  

Once you are done and provided that you code is working, your synthesizer can be used in the rest of the application like any other synthesizer.  
The script you have written can be found in `path_to_koryphaios/src/clients/player/audio/user-scripts` and can be shared with other users.

# Defining parameters for your synth

It is possible to define parameters to control your synth from a Max/MSP patch (e.g. by using _slots_ in a `bach.roll`).  
To do this you will need to create a function with the following syntax : 

```
set myParameterName(value) {
	//your code here
}
```

You will then be able to control this parameter provided that, in the mapping you defined between Max/MSP and the server, the dictionnaries sent to Koryphaios include the key `myParameterName`.

### Making your parameter compatible with enveloppes

By default your new parameters will not be controllable by enveloppes (e.g. output of a `function` slot in _bach_). This is because when Koryphaios receives such information, it will create an instance of an `Enveloppe` object and this object must be connected to an `AudioParam` (cf. [the _Web Audio_ API documentation](https://developer.mozilla.org/en-US/docs/Web/API/AudioParam)). However you newly created `set` function is not considered an `AudioParam`.  
To solve this you will need to create a function with the following syntax and that returns an `AudioParam` related to `myParameterName` : 

```
get myParameterNameParam(value) {
	//your code here
}
```



