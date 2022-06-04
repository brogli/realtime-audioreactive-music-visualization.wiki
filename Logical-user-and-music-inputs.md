## Scene scope
### Beat related

* OneInFour: Activate something that reacts to one out of for beats.
* TwoInFour
* FourInFour
* EightInFour
* SixteenInFour
* BPM

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
| OneInFour     | x                         |                               |
| TwoInFour     | x                         |                               |
| FourInFour    | x                         |                               |
| EightInFour   | x                         |                               |
| SixteenInFour | x                         |                               |
| BPM           |                           |                               |


### Volume related
* Volume: Activate something that reacts to the average volume
* (Bass-Volume: Activate something that reacts to low frequencies)

| ****InputName**** | ****Implemented <br>with Midi**** | ****Implemented <br>with Keyboard**** |
|-------------------|-------------------------------|-----------------------------------|
| Volume            |                               |                                   |
| Bass-Volume       |                               |                                   |


### Melodykeys
8 Piano keys that activate something that can represent a melody. Active as long as pressed (toggeled).

* Melodykey0
* Melodykey1
* Melodykey2
* Melodykey3
* Melodykey4
* Melodykey5
* Melodykey6
* Melodykey7

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
| Melodykey0-9  | x                         |                               |

### Dronekeys
8 different piano keys that activate something that can represent continuous sounds or effects like droning. Active as long as pressed (toggeled).

* Dronekey0
* Dronekey1
* Dronekey2
* Dronekey3
* Dronekey4
* Dronekey5
* Dronekey6
* Dronekey7

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
|  Dronekey0-9  | x                         |                               |

### Moodkeys
8 different piano keys that influence the whole image, setting a new mood. Active until a different one is pressed (triggered).

* Moodkey0
* Moodkey1
* Moodkey2
* Moodkey3
* Moodkey4
* Moodkey5
* Moodkey6
* Moodkey7

| **InputName** | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------|---------------------------|-------------------------------|
|   Moodkey0-9  | x                         |                               |

### Explosionkeys
8 pads that trigger something that feels like an explosion of sound. Or drum heavy rythm based stuff. Active until element is finished (triggered).

* Explosionkey0
* Explosionkey1
* Explosionkey2
* Explosionkey3
* Explosionkey4
* Explosionkey5
* Explosionkey6
* Explosionkey7

|   **InputName**   |   **Implemented <br>with Midi**   |   ***Implemented <br>with Keyboard**  |
|-------------------|-------------------------------|-----------------------------------|
| Explosionkey0-9   | x                             |                                   |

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
* switch between <br>beat tapping and <br>beatclock-input (triggered)
* tap in beats (triggered)
* reset all but 1-8
* reset 1-8 (also resets others)

| **InputName**                                                       | **Type**  | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** |
|---------------------------------------------------------------------|-----------|---------------------------|-------------------------------|
| switch between <br>beat tapping and <br>beatclock-input (triggered) | triggered |                           |                               |
| tap in beats                                                        | triggered |                           |                               |
| reset all but 1-8                                                   | triggered |                           |                               |
| reset 1-8                                                           | triggered |                           |                               |

### Scene management
* scroll through scenes (fader)
* pre-load scene (trigger)
* activate scene (trigger)

| **InputName**         | **Type**  | **Implemented with Midi** | **Implemented with Keyboard** |
|-----------------------|-----------|---------------------------|-------------------------------|
| scroll through scenes | fader     |                           |                               |
| pre-load scene        | triggered |                           |                               |
| activate scene        | triggered |                           |                               |


### Input management
* switch between <br>Keyboard-Input <br>and Midicontrolle-Input (triggered)
| **InputName**                                                 | **Type**  | **Implemented with Midi** | **Implemented with Keyboard** |
|---------------------------------------------------------------|-----------|---------------------------|-------------------------------|
| switch between <br>Keyboard-Input <br>and Midicontrolle-Input | triggered |                           |                               |

