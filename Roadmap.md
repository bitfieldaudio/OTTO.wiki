
## Core Features
* A synth for live performance with midi effects (arpeggiator, etc.)
* 2 FX slots. Synths and drums send to them as a FX bus.
*  Synths and effects are swappable "engines".
*  For drums, a sampler will run alongside the whole engine-framework - in parallel to the sequencer-synth chain. 
*  The drum sampler has 10 channels (one for each of The Black Keys). These have a simple 1-bar, 16 step volca-style drum-sequencer, with each step corresponding to a white key on the musical keyboard. There might be an LED for showing the sequence and current step below each white key.
*  An audio line input which has FX send and level
*  A simple loop-station-style audio looper that can get audio from line in or synth. It has overdub and one level of Undo.
* 8 save slots which save the state of the entire system. A save button lets you choose the slot to save in. Saves are only performed when you take the action.


When all of that is implemented, we have laid the foundation of everything we want the final OTTO to be able to do. On top of that, stuff like parameter locking, recording of samples, variable-length sequences etc. can all be built, while the hardware and the general interaction model stays the same

# Hardware
After a long back and forth, we decided we want the official/officially supported hardware, to be hand-solderable and largely based on off-the-shelf components.

This means, for the PCB's, we want to do

3 10x10cm PCBs, since those cost like 1$/piece
Minimal features, mainly meaning no battery management, since that can be done with stuff like a powerboost.
No SMD, all hand solderable
Tactile switches
the FE-PI DAC, probably an arduino for the keyboard matrix/encoders/LED's, a header for the raspberry pi

No, this is not the sexy, "finished product" we maybe have been dreaming about, but i think its a lot more in the OTTO spirit, and it has its advantages. Mainly its very easy for anyone to order the PCBs and assemble it, and it can be done for < 100€ including the rPi and everything.
