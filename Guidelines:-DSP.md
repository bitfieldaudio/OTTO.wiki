# OTTO DSP
Making the synthesizer and effects engines for OTTO is done in [Faust](http://faust.grame.fr/). This functional language has (not always completely up-to-date) documentation [here](http://faust.grame.fr/Documentation/).

The signal flow is currently like this:
**Sequencer -> Instrument -> Audio Effect 1 -> Audio Effect 2**
Where all but the instrument can also be a simple bypass. The instrument can so far only be a synthesizer, but drum engine and sampling capabilities will follow.

The instrument must take midi input and output **stereo** audio

The audio effects must be in **stereo**, both for in- and output.

Apart from these fundamental requirements, both must also adhere to the OTTO design. This means that there are only **4** user-adjustable parameters which are changed by the rotary encoders. They should be implemented with hslider in Faust. These can (and should) change several parameters in the inner workings of the engine.

## Faust
A good place to start to learn and use the Faust language is to look at the documentation above. If you do not want to compile the files yourself, use the online Faust [Editor](https://faust.grame.fr/editor/). If you get lost in your code, the Faust [Online Compiler](http://faust.grame.fr/onlinecompiler/) can also be used. This can give you a block-diagram of your code, etc.

The online editor also has Polyphonic Midi support in some browsers (firefox, I think) so it is very good for testing synthesizer engines.

## Audio effects
As mentioned: They should be stereo in, stereo out. Have 4 adjustable parameters. A simple example can be found HERE (Insert example!)

## Synthesizers 
These are a bit more complicated, since we do not use the built-in polyphonic capabilities of Faust. Instead, we rely on our own voice allocation system. We define six independent voices in the Faust code, and then allocate the voices ourselves. Only the code for a single voice is needed. Apart from this, each voice is equipped with its own ADSR envelope. This can all be found in the simple example HERE (another example!)