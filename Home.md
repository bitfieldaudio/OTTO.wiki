Welcome to the OTTO wiki!

Use the wiki for tutorials and instructions.

Please use the [issues](https://github.com/topisani/OTTO/issues) for following cases:
* To-do list, so everyone can pick up something to work on next
* A centralized place for bug reports
* Discussions about ideas

And do not hesitate to speak up on our [discord chat](https://discord.gg/4cV9Ucz).


# The software

The software is written in (very) modern C++, and the goal is to be as modular and flexible as possible.

|            | Technology                                                                                                                          |
| :--------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Core       | C++ 17 (you will need a _very_ new compiler.)                                                                                       |
| Graphics   | C++ wrapper on top of [NanoVG](https://github.com/memononen/nanovg), with swappable backends, currently GLFW and EGL are available. |
| Audio/MIDI | Designed to be swappable, though currently the only one available is [jack](http://jackaudio.org).                                  |
| DSP        | C++ and [Faust](http://faust.grame.fr) (compiled down to C++)                                                                       |

It is possible to run the software on the desktop, with [keybinds](https://github.com/topisani/OTTO/wiki/Keyboard-mapping) emulating the physical buttons and encoders.

For build instructions, check out [the wiki](https://github.com/topisani/OTTO/wiki/Compiling-and-Running).
