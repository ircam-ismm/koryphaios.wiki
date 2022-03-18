![SimpleOsc](img/default_synths/fm_schema.png)

A FM synth. Can be summoned by the name `fm`.

## Parameters 

- **frequency**:   
 	Lets you set the frequency of the carrier (in Hz).  
 	Must be a fixed value. If you want to provide an automation enveloppe use the 	**detune** parameter.
 	
- **detune**:
	Lets you set a detune value (in cents) to the carrier's frequency.  
	Must be of the type `function` in Max/MSP.
	
- **carrType**: 
	Lets you set the carrier type.  
	Available values : _sine_, _triangle_, _sawtooth_, _square_.
	
- **fmHarmonicity**:   
 	Lets you set the harmonicity ratio. Modulator frequency is defined as carrier frequency*harmonicity.  
 	Can be a fixed value or a Max `function`.
 	
- **fmModIndex**:   
 	Lets you set the modulation index. Modulation depth is defined as modulator frequency*mod index    
 	Can be a fixed value or a Max `function`.
 	
- **modType**: 
	Lets you set the modulator type.  
	Available values : _sine_, _triangle_, _sawtooth_, _square_.