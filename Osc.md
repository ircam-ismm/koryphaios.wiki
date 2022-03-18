![SimpleOsc](img/default_synths/osc_schema.png)

A simple synth with just an oscillator. Can be summoned by the name `osc`.

## Parameters 

- **frequency**:   
 	Lets you set the frequency of the oscillator (in Hz).  
 	Must be a fixed value. If you want to provide an automation enveloppe use the 	**detune** parameter.
 	
- **detune**:
	Lets you set a detune value (in cents) to the oscillator's frequency.  
	Must be of the type `function` in Max/MSP.
	
- **oscType**: 
	Lets you set the oscillator type.  
	Available values : _sine_, _triangle_, _sawtooth_, _square_.
