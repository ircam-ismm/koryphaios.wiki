_Koryphaios_ was mainly developed for distributed performance. That means that it's best used when multiple mobile devices are connected to a local network and sound is distributed on these devices.  

Whenever the server receives a chord from Max/MSP, it must decide how to dispatch each singular note of this chord to each connected device. To do this _Koryphaios_ includes different **dispatch strategies**.

You can switch between different strategies by two means : 

- Using the corresponding buttons in the [[controller interface|The-controller-interface]].
- In your composition in the `bach.roll` object you can insert a `dispatch [name_of_dispatch_strategy]` marker. When the playback will pass over the marker the application will immediately switch to this dispatch strategy.




## Default strategies

For the moment _Koryphaios_ includes 3 default strategies.

#### sendAll
This is the most basic strategy. It sends all received notes to every connected device.

#### randomSpread
When the server receives a chord of `n` notes, it will divide all connected devices into `n` random groups of roughly the same size. Each group will receive and play a single note of the chord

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

## Using specific hash ids for dispatching data

When connecting to _Koryphaios_, you have the possibility to add a specific group ID to your client by using a `#` in the URL.
This ID will be accessible as the `hash` parameter in the `player`'s `SharedState` when coding your dispatch strategy. 

For example if you connect to _Koryphaios_ using the following URL `10.10.0.1/#hello`, the corresponding `player`'s hash value will be set to `hello` which you can access with the command `playerState.get('hash')`.


## Example : routing low frequencies to specific devices.

In this example we will create a new dispatch strategy that routes notes with frequencies lower than 200Hz to specific devices. This could prove useful if you want to route those notes to devices connected to better speakers than those found on most of your audience's smartphones.

Start by opening the Koryphaios controller in your web browser [http://127.0.0.1:8000/controller](http://127.0.0.1:8000/controller).
Let's focus on the 'dispatch strategies' section and create a new script named 'low-freqs'.

<figure>
    <img align="center" width="400" alt="template" src="img/dispatch_strategies/low-freqs-1.png">
</figure>

We will start by filtering our `notes` array so that we separate low frequency notes and high frequency notes. This can be done with the `filter` function in javascript.

```
// script low-freqs
function getDispatchStrategy() {
  return (players, notes, syncTime) => {
    const lowFreq = notes.filter(note => note.frequency <= 200);
    const highFreq = notes.filter(note => note.frequency > 200); 

  }
}
```

Then we will iterate over our `players` array and send low frequency notes to players with the `lowfreqs` hash and high frequency notes to all the other players.

```
// script low-freqs
function getDispatchStrategy() {
  return (players, notes, syncTime) => {
    const lowFreqNotes = notes.filter(note => note.frequency <= 200);
    const highFreqNotes = notes.filter(note => note.frequency > 200); 
    
    players.forEach(playerState => {
    	const hash = playerState.get('hash');
    	if (hash === 'lowfreqs') {
    		playerState.set({ notes: lowFreqNotes, startSyncTime: syncTime });
    	} else {
    		playerState.set({ notes: highFreqNotes, startSyncTime: syncTime });
    	}
    });
  }
}
```

This should suffice. Now open two pages in your browser, one with the URL [http://127.0.0.1:8000](http://127.0.0.1:8000) and another with the URL [http://127.0.0.1:8000/#lowfreqs](http://127.0.0.1:8000/#lowfreqs). Don't forget to switch to the `low-freqs` dispatch strategy in your controller. You should notice that low notes are sent to the latter client while higher notes are sent to the former.

## Example : using bach's slots to route specific notes

The same sort of strategy introduced in the previous example can be used for many other cases. Let's do another example where we will use a bach slot containing a label that can be used to route notes to specific clients depending on the label.

Open the `get_started.maxpat` patch in the max/examples folder to have a basic working _Koryphaios_ patch. Create two notes on the `bach.roll`. Then click on the first note and open the 9th slot (shift + 9).

<figure>
    <img align="center" width="400" alt="template" src="img/dispatch_strategies/group-1.png">
</figure>
 
Let's first configure this slot to accept text data. Press `cmd/ctrl+i` to open the slot inspector and change its name to 'label' and its type to 'text'.

Then we will configure _Koryphaios_' mapping to collect the data from the 9th slot and send it to _Koryphaios_ with the 'label' key in the note dictionary.
To do this, send the following messages to the `kp.to_soundworks` bpatcher : 

```
playkeys cents breakpoints velocity duration [slot 1] [slot 9]
dictkeys frequency detune velocity duration envelope label
```

<figure>
    <img align="center" width="600" alt="template" src="img/dispatch_strategies/group-2.png">
</figure>

Enter 'a' in your first note's 9th slot, and 'b' in your second note's 9th slot.

Now when playing the notes, the dictionaries sent to the server should contain a 'label' key and its value should be the text contained in the 9th slot. Finally we just need to create a new dispatch strategy that will dispatch notes with the 'a' label to players with the 'a' hash and notes with the 'b' label to players with the 'b' hash.

Open the controller and create a new dispatch strategy named 'groups'.
Let's filter the notes depending on their label. Don't forget the notes without labels!

```
// script groups
function getDispatchStrategy() {
  return (players, notes, syncTime) => {
    const groupa = notes.filter(note => note.label === 'a');
    const groupb = notes.filter(note => note.label === 'b');
    const noGroup = notes.filter(note => note.label !== 'a' && note.label !== 'b');
    
  }
}
```

Then send notes from the first group to player with the 'a' hash, notes from the second group to player with the 'b' hash and leftover notes to the other players :

```
// script groups
function getDispatchStrategy() {
  return (players, notes, syncTime) => {
    const groupa = notes.filter(note => note.label === 'a');
    const groupb = notes.filter(note => note.label === 'b);
    const noGroup = notes.filter(note => note.label !== 'a' && note.label !== 'b'); 
        
    players.forEach(playerState => {
    	const hash = playerState.get('hash');
    	if (hash === 'a') {
    		playerState.set({ notes: groupa, startSyncTime: syncTime });
    	} else if (hash === 'b') {
    		playerState.set({ notes: groupb, startSyncTime: syncTime });
    	} else {
    		playerState.set({ notes: noGroup, startSyncTime: syncTime });
    	}
    });
  }
}
```

This should work. Try to open two clients with different hash in your browser (using the following adresses : [http://127.0.0.1:8000/#a](http://127.0.0.1:8000/#a) and [http://127.0.0.1:8000/#b](http://127.0.0.1:8000/#b)). First note should be sent to the former and second note to the latter.


## Setting syncTime

When the server receives a note at time `t` (over the synchronized clock), the `syncTime` provided to the dispatch strategy is set to `t + offsetSyncTime` where `offsetSyncTime` is an internal variable which is made to guarantee that the process of distribution of notes and reception by all the devices is complete **before** `syncTime`.   

By default, `offsetSyncTime` is set to 0.1s but you can change its value in the controller interface. For instance you may want to set it higher if your dispatch strategy is very complex and needs longer processing, if your network contains a high number of devices or if you notice that one of your device's latency is higher than the current value of `offsetSyncTime`.