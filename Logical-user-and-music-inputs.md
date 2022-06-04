## Scene scope
### Beat related
Activate something that reacts to x out of y beats.

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
| OneInFour     | x                         |                               |
| TwoInFour     | x                         |                               |
| FourInFour    | x                         |                               |
| EightInFour   | x                         |                               |
| SixteenInFour | x                         |                               |
| BPM           |                           |                               |

### Volume related
Activate something that reacts to the average (low frequency) volume

| ****InputName**** | ****Implemented <br>with Midi**** | ****Implemented <br>with Keyboard**** |
|-------------------|-------------------------------|-----------------------------------|
| Volume            |                               |                                   |
| Bass-Volume       |                               |                                   |

### Melodykeys
8 Piano keys that activate something that can represent a melody. Active as long as pressed (toggeled).

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
| Melodykey0-7  | x                         |                               |

### Dronekeys
8 different piano keys that activate something that can represent continuous sounds or effects like droning. Active as long as pressed (toggeled).

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
|  Dronekey0-7  | x                         |                               |

### Moodkeys
8 different piano keys that influence the whole image, setting a new mood. Active until a different one is pressed (triggered).

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
|   Moodkey0-7  | x                         |                               |

### Explosionkeys
8 pads that trigger something that feels like an explosion of sound. Or drum heavy rythm based stuff. Active until element is finished (triggered).


|   **InputName**   |   **Implemented <br>with Midi**   |   ***Implemented <br>with Keyboard**  |
|-------------------|-------------------------------|-----------------------------------|
| Explosionkey0-7   | x                             |                                   |

## Global scope
### VFX keys
| **InputName**   | **Type** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|-----------------|----------|---------------------------|-------------------------------|
| strobo          | toggeled |                           |                               |
| color offsets   | toggeled |                           |                               |
| color inversion | toggeled |                           |                               |
| kaleidoscope    | toggeled |                           |                               |
| blur            | fader    |                           |                               |
| fade to white   | fader    |                           |                               |
| fade to black   | fader    |                           |                               |

### Beat processing

| **InputName**                                                       | **Type**  | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------------------------------------------------------------|-----------|---------------------------|-------------------------------|
| switch between <br>beat tapping and <br>beatclock-input (triggered) | triggered |                           |                               |
| tap in beats                                                        | triggered |                           |                               |
| reset all but 1-8                                                   | triggered |                           |                               |
| reset 1-8 (also resets others)                                      | triggered |                           |                               |

### Scene management

| **InputName**         | **Type**  | **Implemented with Midi** | **Implemented with Keyboard** |
|-----------------------|-----------|---------------------------|-------------------------------|
| scroll through scenes | fader     |                           |                               |
| pre-load scene        | triggered |                           |                               |
| activate scene        | triggered |                           |                               |


### Input management

| **InputName**                                                 | **Type**  | **Implemented with Midi** | **Implemented with Keyboard** |
|---------------------------------------------------------------|-----------|---------------------------|-------------------------------|
| switch between <br>Keyboard-Input <br>and Midicontrolle-Input | triggered |                           |                               |

