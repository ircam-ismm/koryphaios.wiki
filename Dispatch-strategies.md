_Koryphaios_ was mainly developed for distributed performance. That means that it's best used when multiple mobile devices are connected to a local network and sound is distributed on these devices.  

Whenever the server receives a chord from Max/MSP, it must decide how to dispatch each singular note of this chord to each connected device. To do this _Koryphaios_ includes different **dispatch strategies**.

You can switch between different strategies by two means : 

- Using the corresponding buttons in the [[controller interface|The-controller-interface]].
- In your composition in the `bach.roll` object you can insert a `dispatch [name_of_dispatch_strategy]` marker. When the playback will pass over the marker the application will immediately switch to this dispatch strategy.




## Default strategies

For the moment _Koryphaios_ includes 3 default strategies.

#### sendAll
This is the most basic strategy. It sends all received data to every connected device.

#### randomSpread
When the server receives a chord of `n` notes, it will separated all connected devices into `n` random groups of roughly the same size. Each group will receive and play a single note of the chord

#### randomPoint
This will select a single random device and send the full chord to it.

## Creating your own dispatch strategy

_Koryphaios_ includes the option for you to program your own strategy provided that you are at least familiar with the _JavaScript_ syntax.

For this, open the controller interface in the web browser and take a look at the 'plugin scripting' section. Multiple text editors are available for customizing different part of the application. Let's focus on the 'dispatch strategy' editor.

Create a new strategy script by entering the name of your choice in the field above the editor and pressing `ctrl/cmd + s`.  
A code template should have appeared in the text editor. 

<figure>
    <img align="center" width="400" alt="template" src="img/dispatch_strategies/template.png">
</figure>

Your code is supposed to return a function with instructions on how the different notes of a chord should be distributed to the devices. The function provides 3 different arguments: 

- `players`: an `Array` of all clients connected to the application. Each `player` is a _soundworks_ `SharedState` (cf. [http://collective-soundworks.github.io/soundworks/common.SharedState.html](http://collective-soundworks.github.io/soundworks/common.SharedState.html)).
- `notes`: an `Array` representing a chord sent from Max/MSP. Each element of the array is a javascript `Object` containing all necessary data for sound synthesis when received by a device.
- `syncTime`: a `Float` representing a time in a clock synchronized over the whole network. This time should be provided to each device when sending a note. The device will play the note at `syncTime`. This guarantees that all notes of a chord will be played synchronously, despite different devices having different latencies.

To send an array of notes `myNotesArray` to `player` you need the following syntax:   
```player.set({ notes: myNotesArray, startSyncTime: syncTime };```

Even if you send a single note to a player it should be encapsulated in an `Array`.

## Setting syncTime

When the server receives a note at time `t` (over the synchronized clock), the `syncTime` provided to the dispatch strategy is set to `t + offsetSyncTime` where `offsetSyncTime` is an internal variable which is made to guarantee that the process of distribution of notes and reception by all the devices is complete **before** `syncTime`.   

By default, `offsetSyncTime` is set to 0.1s but you can change its value in the controller interface. For instance you may want to set it higher if your dispatch strategy is very complex and needs longer processing, if your network contains a high number of devices or if you notice that one of your device's latency is higher than the current value of `offsetSyncTime`.