Koryphaios offers multiple options for controlling various levels of the application in real time including volumes, dispatch strategies, concert mode etc..   
These controls are all available in the browser-based controller interface and in Max/MSP.  

To access the browser-based controller interface, use the following link (after launching the server) : [127.0.0.1:8000/controller](127.0.0.1:8000/controller).  
To access the controller interface in Max/MSP, open the subpatch `p controls` found in the `kp.to_soundworks` object

<img width="500" alt="opening_max_controls" src="img/controller_interface/opening_max_controls.png">

# Audio buses controls
<figure>
    <img align="center" width="500" alt="audio_buses" src="img/controller_interface/audio_buses.png">
    <figcaption align = "center"><i>The audio buses controls in the browser (left) and in Max/MSP (right)</i></figcaption>
</figure>

This part allows you to control the master bus and the audio buses dedicated to each individual synthesizer (including user-made ones).  
The master bus controls allow you to control :   

- Mute  
- Volume (from -60dB to 12 dB)   
- Frequency of the lowpass filter (from 20Hz to 20000 Hz)
- Frequency of the highpass filter (from 20Hz to 20000 Hz)

The synth-specific bus controls allow you to control : 

- Mute
- Volume (from -60dB to 12 dB)

The browser interface also allows you to control audio buses dedicated to user-made synths. Unfortunately this is still not possible in the Max/MSP interface.

# Default synth controls
<figure>
    <img align="center" width="300" alt="default synth" src="img/controller_interface/default_synth.png">
    <figcaption align = "center"><i>Default synth controls in the browser (top) and in Max/MSP (bottom)</i></figcaption>
</figure>

This allows you to change the default synthesizer. The default synthesizer will be used whenever Koryphaios receives a note dictionnary with no `synthType` key.  
Note that you can also change the default synthesizer by placing a marker `synth [name_of_synth]` in the `bach.roll`.

# Dispatch strategy controls

<figure>
    <img align="center" width="300" alt="dispatch strategies" src="img/controller_interface/dispatch.png">
    <figcaption align = "center"><i>Dispatch strategies controls in the browser (top) and in Max/MSP (bottom)</i></figcaption>
</figure>

This allows you to change the way notes in an incoming chord will be dispatched to the various clients connected to the server.  
Koryphaios natively provides 3 dispatch strategies : 

- `sendAll` : all notes received will be sent to all connected clients at the same time.
- `randomSpread` : the $n$ notes of a chord are split between $n$ random groups of clients of the same size. 
- `randomPoint`: any incoming chord is sent to a single randomly-chosen client.

Note that you can also change the default synthesizer by placing a marker `dispatch [name_of_dispatch_strategy]` in the `bach.roll`.

# Notes logger

<figure>
    <img align="center" width="300" alt="Notes logger" src="img/controller_interface/notes_logger.png">
</figure>

This is only available in the browser interface. This simply logs any incoming chord on the server.


# Concert mode

<figure>
    <img align="center" width="300" alt="concert mode" src="img/controller_interface/concert_mode.png">
    <figcaption align = "center"><i>Concert mode controls in the browser (top) and in Max/MSP (bottom)</i></figcaption>
</figure>


Koryphaios provides a "concert mode" that can be activated in concert situation that provides a series of interfaces that guide the public through the performance.  
By default, concert mode is not activated and connecting to Koryphaios will bring you automatically to the _performance_ screen on which sound can be played.  
Activating concert mode with the toggle button will allow you to move connected devices between different states/screens : 

- `welcome`: This serves as a welcome screen before starting the event.
- `testing`: This testing page allows you to perform a collective sound check so that every participant sets their device's volume to the desired value.
- `waiting`: This serves as a waiting screen, informing participants that concert will begin shortly.
- `performance`: This is the main performance screen in which participants' devices will receive notes from the server and play them.
- `end`: This serves as an ending screen, thanking the participants.
- `playground`: This screen allows you to play freely with Koryphaios' default synths (useful during working/composing sessions).


### Changing composer and piece name

The web browser interface for participants in concert mode will display composer and piece name. You can modify it in the `config/application.json` file.
