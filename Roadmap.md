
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
Small summary of the current plan:
**OTTOdiy**: A hand solderable PCB with a raspberry pi, a MCU board, a DAC and a few other off the shelf boards.
Features:
 Midi in/out, audio in/out, 4 encoders, Sequencer LEDs, lots of function buttons (small tactile switches), piano-keys (big tactile switches), battery and a 2.8" IPS display
Status:
 first board is designed, we're getting close to ordering a few prototype boards, but it will probably need a few revisions before we'll get it to work. And then theres still a lot of work before the software will actually run on that board