This page presents a first example of using Koryphaios for playing music in the web browser.

# Starting the application
Using the terminal, go to the application directory and do `npm run watch`

# Composing your first example
Open `basic_example.maxpat` found in `max/examples`.  
Check that it was able to connect to the server (it should be written 'js • attached to score' in the Max console).   

This patch contains two objects :   
1. A `bach.roll` object. This serves as an interactive scoresheet in which you can start composing.   
Please refer to bach's help and tutorials in Max/MSP for more information.
2. A bpatcher containing Koryphaios' `to_soundworks.maxpat` patch. This receives information output from `bach.roll`'s 7th outlet and sends it to the network side of the application.

Write some notes in the bach.roll. 
You can customize the note using 'slots' : select a note and press shift+1 to open the first slot. In this example, this allows you to define the amplitude enveloppe of the note. 
In this basic example, slots are assigned respectively to :   
**1** : Amplitude enveloppe  
**3** : AM modulation amplitude (for AM synth)  
**4** : AM modulation depth (for AM synth)  
**6** : FM harmonicity (for FM synth)  
**7** : FM modulation index (for FM synth)  
**8** : Buffer name to play (for buffer player synth)  
**10** : Synth name (Use to define the synth to use for this note. If empty, current default synth will be used).

You can use bach's *markers* to define the default synth (which will be used if a note's 10th slot is empty) in a section of your score. For this create a marker with the name 'synth [synth_name]'. By default the application supports 4 synths : 'sine', 'am', 'fm', 'buffer'.  

You are now ready to play your composition in the browser.

# Playing sound in your browser
Open your web browser to the page [http://localhost:8000/](http://localhost:8000/) to access soundworks's player interface. Click on the welcome screen to access the audio playing page.  
Once you're ready, press the *play* button in the Max patch to start playback of your composition.  

You should be hearing sound :)

# Controlling the application
