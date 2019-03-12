
***
As of now, there is no recommended hardware design for the **OTTO** yet. The main developers are currently working on a first hardware version, and after testing the boards thoroughly (and fixing all the bugs found), this hardware version will be released, so users can build their own **OTTO**. We decided to go this route as we do not want users to order or manufacture parts that may have bugs, thus making them have a bad first experience with their first **OTTO**.
# **OTTO**_diy_
The main goal for the first hardware version of **OTTO** is to make **OTTO** available to as many people as possible, and at the same time have a common hardware base that is tested and offers everything **OTTO** needs to work. Thus we decided to rely heavily on parts and subcomponents that are readily and easily available through international sellers like AliExpress etc.
It will be quite easy to build, using partly larger SMD components like 1206 and SOIC, partly THT components. Other necessary submodules are connected by internal wires or can be pushed onto female headers that are soldered to the main PCB.
## Feature List
* 4 encoders
* 26 large keyboard keys (also used for the step sequencer)
* 21 function keys
* 2.8-inch IPS screen (320x240, no touch)
* 47 addressable RGB LEDs (one for each key)
* Brightness sensor for automatic brightness control
* Built in LiPo battery (5600mAh) with charger (1A)
* 5V/3A DC barrel power supply (no USB power due to current limitations)
* Power management with automatic switching between DC supply and battery
* MIDI over USB and/or mini TRS jacks, according to the MIDI specs
* USB A port on the Raspberry Pi
* Audio line in, line out and headphone out
* Dimensions (without encoders): 295mm x 93mm x 35mm

![Rendered Image of the OTTO main PCB](https://abload.de/img/ottopcbrenderred1ukmr.png)
## Details
There will be a main PCB onto which all parts are mounted or soldered. We will use a Raspberry Pi 3 A+ (not B+) and a development board with a STM32F103RET6 microcontroller (MCU). There will also be a Fe-Pi Audio Z v2 as sound card and some other small submodules like a DC-DC boost converter and charger for the battery. 
The MCU will control the input keys, the encoders, the LEDs, and the power management and communicate with the Raspberry Pi via I2C. The Raspberry Pi will handle MIDI, drive the screen, and send and receive data to and from the sound card.
There are headers for I2C and SPI accessible on the main PCB, so users can add custom modules with additional features to **OTTO**_diy_.
## Enclosure
The enclosure of the **OTTO**_diy_ will consist of a front and a back panel which are actually also PCBs, so you can order it easily together with the main PCB. All parts will be mounted together with spacers and screws, to make a compact enclosure. If you wish, you can mount some acrylic side panels with 3D printed brackets.

![Exploded view of an OTTOdiy](https://abload.de/img/ottorender5-kopiejhjsu.jpg)

## Availability / How to order
Right now we do not plan to offer (or let offer) "ready to buy" kits for the **OTTO**_diy_. But we will offer all files necessary to build your own, including the Gerber files for the PCBs and a comprehensive Bill of Materials which lists all parts, together with links to order these parts.
These files will be released when we are sure everything works as intended, and the pr**OTTO**type becomes the official **OTTO**_diy_.
As most of these components are cheaper in larger quantities, we'd recommend organizing group buys to get to a amount of at least 10 kits per order.
The price for one complete **OTTO**_diy_ will probably be around 100 € to 200 €.
# Near future
After **OTTO**_diy_ works as intended, we plan to replace the Fe-Pi Audio Z v2 with a custom DSP based audio board. This will offer better and more audio inputs and outputs, so we can add internal microphones and an internal speaker to the **OTTO**_diy_. The main PCB is already prepared for this.
But right now, our main goal is to have **OTTO**_diy_ running with the ready to use sound card.
# Far Future
We also have vague ideas to offer a version of **OTTO** called **OTTO**_pro_, which would have an extended feature list in an even smaller case. This version would then not be that easy to manufacture, as it would have a custom machined aluminium case and custom molded silicone pads, as well as require professional PCB manufacturing and other custom parts.
Until now there are only very rough ideas and sketches, and it is not even sure an **OTTO**_pro_ will ever come to life, so we ask you to have a look at **OTTO**_diy_ if you are interested in **OTTO**.

***

Spatz