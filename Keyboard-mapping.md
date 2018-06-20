This is a general overview of all the required keys and mappings to run the OTTO. Keys or functions not yet implemented are empty or marked with a *.

#### Modifier keys:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| shift | - | - | - | digital in | - | - |   |
| ctrl  | - | - | - | digital in | - | - | only used on the desktop |

#### Main modes:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| U |   | revert to preset* | synth | digital in  |   |   |   |
| J |   | revert to preset* | drum sampler  | digital in  |   |   |  |
| T |   | tape erase function* | tape  | digital in  |   |   |   |
| Y |   | signal flow screen*  | mixer | digital in  |   |   |   |

#### Other modes:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| G |   |   | metronome | digital in  |   |   |   |
| * |   | select sequencer type* | sequencer* | digital in  |   |   |   |


### All the following keys change their behaviour depending on the mode selected (see above):

#### Rotary encoders:

| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| Vol +* | master volume +  |   |   | digital in |   |   |   |
| Vol -* | master volume -  |   |   | digital in |   |   |   |
| Q | red +   |   |  | digital in |   |   |   |
| A | red -   |   |  | digital in |   |   |   |
| W | blue +  |   |  | digital in |   |   |   |
| S | blue -  |   |  | digital in |   |   |   |
| E | white + |   |  | digital in |   |   |   |
| D | white - |   |  | digital in |   |   |   |
| R | green + |   |  | digital in |   |   |   |
| F | green - |   |  | digital in |   |   |   |


#### Edits:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| C* |  | lift all* | lift* | digital in  |   |   |   |
| V* |  | | drop* | digital in  |   |   |   |
| X* |  | | cut*  | digital in  |   |   |   |
| * |  | join* | split* | digital in  |   |   |   |

#### Transport:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| Z     | record  |   |   | digital in  |   |   |   |
| space | start/stop   |   |   | digital in |   |   | might use 2 digital inputs |
| left arrow | rewind  | skip rewind  |   | digital in  |   |   |   |
| right arrow | forward | skip forward |   | digital in  |   |   |   |
| L     | toggle loop |  |   | digital in  |   |   |   |
| I     | go to loop in  | set loop in |   | digital in  |   |   |   |
| O     | go to loop out | set loop out |   | digital in  |   |   |   |

#### Track:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| F1 | select track 1 |   |   | digital in  |   |   |   |
| F2 | select track 2 |   |   | digital in  |   |   |   |
| F3 | select track 3 |   |   | digital in  |   |   |   |
| F4 | select track 4 |   |   | digital in  |   |   |   |

#### Sound:
| key | action | shift+key | ctrl+key | gpio | osc | midi | comment |
|---|---|---|---|---|---|---|---|
| 1 |  |   |   | digital in  |   |   |   |
| 2 |  |   |   | digital in  |   |   |   |
| 3 |  |   |   | digital in  |   |   |   |
| 4 |  |   |   | digital in  |   |   |   |
| 5 |  |   |   | digital in  |   |   |   |
| 6 |  |   |   | digital in  |   |   |   |
| 7 |  |   |   | digital in  |   |   |   |
| 8 |  |   |   | digital in  |   |   |   |

#### Other:
| key | action | shift+key | ctrl+key | gpio | osc | midi | implemented |
|---|---|---|---|---|---|---|---|
|   | input select* |   |   | digital out  |   |   | line-in, microphone, radio  |
|   | album* | com* |   | digital in  |   |   |   |
|   | battery status* |   |   | 6x digital out  |   |   |  |
|   | musical keys* |   |   | 14x digital in  |   |   | use a (virtual) midi keyboard |
|   | 2nd musical keys* |   |   | 10x digital in  |   |   | use a (virtual) midi keyboard |



# Keybindings
These are the keybindings currently emulating the hardware buttons:

| Key         | Action              | Key                 | Action              |
|-------------|---------------------|---------------------|---------------------|
| Ctrl        | (mod) Encoder Click |                     |                     |
| Q           | +Red Encoder        | A                   | -Red Encoder        |
| W           | +Blue Encoder       | S                   | -Blue Encoder       |
| E           | +White Encoder      | D                   | -White Encoder      |
| R           | +Green Encoder      | F                   | -Green Encoder      |
| Left Arrow  | Rewind              | Shift + Left Arrow  | Skip Rewind         |
| Right Arrow | Forward             | Shift + Right Arrow | Skip Forward        |
| Space       | Play                | Z                   | Record              |
| F1          | Track 1             | F2                  | Track 2             |
| F3          | Track 3             | F4                  | Track 4             |
| Ctrl + T    | Tape                | Ctrl + Y            | Mixer               |
| Ctrl + U    | Synth               | Ctrl + G            | Metronome           |
| I           | Go to Loop In       | Shift + I           | Set Loop In         |
| O           | Go to Loop Out      | Shift + O           | Set Loop Out        |
| L           | Toggle Looping      | Ctrl + X            | Cut Tape Selection  |
| Ctrl + C    | Lift Tape Selection | Ctrl + V            | Drop Tape Selection |
