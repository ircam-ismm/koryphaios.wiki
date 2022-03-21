This page presents a first example of using _Koryphaios_ for playing music in the web browser.

# Starting the application
Using the terminal, go to the application directory and do `npm run watch`

# Composing your first example
Open `koryphaios_documentation.maxhelp` found in `max/examples`.  
Check that it was able to connect to the server (it should be written 'js • attached to score' in the Max console).   

This patch contains two objects :   

1. A `bach.roll` object. This serves as an interactive scoresheet in which you can start composing.   
Please refer to _Bach_'s help and tutorials in Max/MSP for more information.
2. A bpatcher containing _Koryphaios_' `kp.to_soundworks.maxpat` patch. This receives information output from `bach.roll`'s 7th outlet and sends it to the server.

First write some notes in the bach.roll. 
You can attach metadata to notes using 'slots' : select a note and press `shift+1` to open the first slot. In this specific example, this allows you to define the amplitude enveloppe of the note. 
In this basic example, slots are assigned respectively to :   
**1** : Amplitude enveloppe  
**3** : AM modulation amplitude (for AM synth)  
**4** : AM modulation depth (for AM synth)  
**6** : FM harmonicity (for FM synth)  
**7** : FM modulation index (for FM synth)  
**10** : Synth name (used to define the synth to use for this note. If empty, current default synth will be used).

To open a slot: select a note then press `shift + [number]`.  
To modify a slot's name, type, domain and other parameters : open the slot then press `cmd/ctrl + i`.

You can use _bach_'s "markers" to define the default synth (which will be used if there is no synthType entry in the note dictionnary) in a section of your score. For this create a marker with the name 'synth [synth_name]'. By default the application supports 4 synths : 'sine' ( a simple sinewave), 'am' (an AM synth), 'fm' (a FM synth), 'buffer' (an audio player buffer).  

# Defining the mapping between _Bach_ and _Koryphaios_

In the current state of the patch, communication between _Bach_ and _Koryphaios_ cannot be established.  
On one side, the _bach.roll_ object outputs many information but not all of it might be useful to you. For example maybe your composition does not use the FM synthesizer and thus information from slots 6 and 7 is useless.  
On the other side, for the moment _Koryphaios_ has no way to interpret data output by the `bach.roll` object on its own. 

To solve this you will need to **define the mapping between _Bach_ and _Koryphaios_**.

### Defining which data to collect from the `bach.roll`

To define which parameters to collect from the `bach.roll` object you will need to send a message `playkeys param1 param2 param3 etc...` to the 2nd outlet of the `kp.to_soundworks.maxpat` bpatcher.  
For example if you want to get pitch, velocity, duration, slots 1, 2 and 10 you will need to send `playkeys cents velocity duration [slot 1] [slot 2] [slot 10]`.  
 
Please refer to `bach.playkeys`'s help for more information about the syntax.  

### Defining the mapping to parameters in _Koryphaios_

To define which parameters in _Koryphaios_ will be associated to the list of parameters you just defined with `playkeys` you will need to send a message `dictkeys param1 param2 param3 etc...` to the 2nd outlet of the `kp.to_soundworks.maxpat` bpatcher. The order of the parameters between the two lists should be the same.

For example let's say I want the following mapping : 

| **_Bach_** | **_Koryphaios_** |
|------------|------------------|
| cents      | frequency        |
| velocity   | velocity         |
| duration   | duration         |
| [slot 1]   | envelope         |
| [slot 2]   | amModFreq        |
| [slot 10]  | synthType        |

I will need to send `dictkeys frequency velocity duration envelope amModFreq synthType`.

You are now ready to play your composition in the browser.

# Playing sound in your browser
Open your web browser to the page [http://localhost:8000/](http://localhost:8000/) to access soundworks's player interface. Click on the welcome screen to access the audio playing page.  
Once you're ready, press the *play* button in the Max patch to start playback of your composition.  

You should be hearing sound :)

Assuming you have launched a local network, the web page is also available on every devices connected to the network. This allows you to play your music over multiple devices.

# More example

You can find more advanced example patches developed by composer [Luciano Leite Barbosa](https://www.lucianoleitebarbosa.com/) in the `max/examples/` directory.   
Feel free to add pages to this wiki detailing your own examples