There are a few Midi implementations available: Alsamidi, Coremidi, Fluidsynth, Jackmidi, Netmidi, OSC, ... 

OTTO uses Jackmidi and if you use a software that uses another midi implementation, you need to find a way to bridge the midi events from one to the other.

Here is a list of free virtual midi keyboards:

* Jack Keyboard: http://jack-keyboard.sourceforge.net
* VMPK http://vmpk.sourceforge.net/
* Reaper64 from https://www.reaper.fm

Although you can use multiple virtual keyboards you should look for a native application for your OS if you want to have a decent experience.

### Instructions how to get the virtual keyboard in Reaper to drive the sampler in OTTO on OSX

Download and install Reaper64 (https://www.reaper.fm/download.php), jack2 (http://jackaudio.org/downloads/) and QTJackCtl  (http://www.matthiaskronlachner.com/?p=1700)

in "Audio Midi Setup":
* Window > show Midi Studio
* Double click IAC Driver
* Enable the "Device is online" checkbox

in "Terminal":
* run the following command in a terminal window and leave the window open:
* `/usr/local/bin/jackd -X coremidi -d coreaudio -r 48000 -p 1024`

in "Reaper64":
* Settings > Audio > Midi devices
* In the "Midi outputs" (lower part of the window) right click on "Apple Inc IAC Driver Bus" and "Enable output"
* Track > insert virtual instrument on new track...
* Select f.ex "AUI: Apple AUIMidiSynth"
* On the new track turn the volume all the way down (you want to hear the OTTO sampler!), click on the small "I/O" button and set the "MIDI Hardware Output" to "Apple Inc IAC Driver - bus" 
* View > Virtual Midi Keyboard

in "Terminal" (another window than the jackd window):
* start OTTO, make sure you are in the root directory of otto `./bin/otto`
* go to the sampler with ctrl-j

in "qjackctl":
* (qjackctl is only used to make the connections, you should nor start nor stop jack with it. I didn't know how to enable coremidi, hence it runs with the command line)
* click on "Connections"
* select the Midi Tab
* on the left, select the "system_midi>capture_1", on the right "OTTO>midiin" and click on "connect"

Now you should be able to play on the virtual keyboard and OTTO plays the corresponding sample. Happy composing.


