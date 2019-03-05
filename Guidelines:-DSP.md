# OTTO DSP
Making the synthesizer and effects engines for OTTO is done in [Gamma](https://github.com/LancePutnam/Gamma), a C++ library for DSP.

The signal flow is currently like this:
**Sequencer -> Instrument ->(sends to)-> Audio Effects 1, 2**
Where all but the instrument can also be a simple bypass. The instrument is a growing collection of synthesizer engines. Drum sequencer and sample playing will run parallel to the instrument and send to the same audio effects.

The instrument must take midi input and output **mono** audio

The audio effects must be **mono** in and **stereo** out
Apart from these fundamental requirements, both must also adhere to the OTTO design. This means that the number of user-adjustable parameters are kept minimal, preferably at **4**, one for each encoder. Each encoder can adjust multiple internal parameters in the engine.

## Audio effects
As mentioned: They should be mono in, stereo out. Have 4 adjustable parameters. The process() function processes an entire slice of audio (some ~256 samples). An important thing to note is that as little computation as possible should be done in this loop. We therefore equip the user-adjustable parameters with on_change handlers that can change derived values. An example could be a filter frequency. To the other threads, this parameter goes simply from 0 to 1, but the actual frequency derived from this value might require a few multiplies or an expensive exp() calculation. To keep this only on the audio thread and only when needed, we use these event handlers.  

## Synthesizers 
These are controlled by our voice allocation. Three structs are made, 'Pre', 'Voice' and 'Post'. The voice manager processes first the 'Pre' struct, through its call operator. In here are usually put things that are common to all the voices and that they need to function. An example could be an LFO for pitch modulation. 
The voice manager then processes an number of 'Voice' structs in parallel. Here is where the bulk of the magic happens. This struct also has a number of on_note_on/off()-methods for resetting envelopes, clearing filters, etc.
The output from the voices are summed and sent to the 'Post' struct. Here is where you put something like a lowpass filter that only processes the summed output of the voices. The same principles for on_change handlers apply, as in the effects.
An example can be found [here](https://github.com/topisani/OTTO/tree/develop/src/engines/synths/rhodes)