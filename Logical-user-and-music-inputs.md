## Scene scope
### Beat related
Activate something that reacts to x out of y beats.

| **InputName** | Type             | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|---------------|------------------|-------------------------------|-----------------------------------|------------------|
| OneInFour     | ToggeledAndFaded | x                             | x                                 | F3               |
| TwoInFour     | ToggeledAndFaded | x                             | x                                 | F4               |
| FourInFour    | ToggeledAndFaded | x                             | x                                 | F2               |
| EightInFour   | ToggeledAndFaded | x                             | x                                 | F5               |
| SixteenInFour | ToggeledAndFaded | x                             | x                                 | F6               |
| OneInEight    | ToggeledAndFaded | x                             | x                                 | F7               |
| BPM           | ?                |                               |                                   |                  |

### Volume related
Activate something that reacts to the average (low frequency) volume

| **InputName**        | Type             | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|----------------------|------------------|-------------------------------|-----------------------------------|------------------|
| Average Volume       | ToggeledAndFaded | x                             | x                                 | F1               |
| Low Frequency Volume | ToggeledAndFaded | x                             | x                                 | F2               |
| Reset Volume Max     | Triggered        |                               |                                   |                 |

### Melodykeys
8 Piano keys that activate something that can represent a melody. Active as long as pressed (toggeled).

| **InputName** | Type     | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|---------------|----------|-------------------------------|-----------------------------------|------------------|
| Melodykey0-7  | toggeled | x                             | x                                 | uiop jklö        |

### Dronekeys
8 different piano keys that activate something that can represent continuous sounds or effects like droning. Active as long as pressed (toggeled).

| **InputName** | Type     | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|---------------|----------|-------------------------------|-----------------------------------|------------------|
| Dronekey0-7   | toggeled | x                             | x                                 | qwer asdf        |

### Moodkeys
8 different piano keys that influence the whole image, setting a new mood. Active until a different one is pressed (triggered).

| **InputName** | Type      | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|---------------|-----------|-------------------------------|-----------------------------------|------------------|
| Moodkey0-7    | triggered | x                             | x                                 | yxcvbnm,       |

### Explosionkeys
8 pads that trigger something that feels like an explosion of sound. Or drum heavy rythm based stuff. Active until element is finished (triggered).

| **InputName**   | Type      | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|-----------------|-----------|-------------------------------|-----------------------------------|------------------|
| ExplosionKey0-7 | triggered | x                             | x                                 | Num1-8           |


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

| **InputName**         | **Type**  | **Implemented with Midi** | **Implemented with Keyboard** | Keyboard mapping |
|-----------------------|-----------|---------------------------|-------------------------------|------------------|
| scroll through scenes | fader     |                           |                               |                  |
| pre-load scene        | triggered |                           |                               |                  |
| activate scene        | triggered |                           | x                             | space            |
| load scene 0          | triggered |                           | x                             | 1                |
| load scene 1          | triggered |                           | x                             | 2                |

### Input management

| **InputName**                                                 | **Type**  | **Implemented with Midi** | **Implemented with Keyboard** |
|---------------------------------------------------------------|-----------|---------------------------|-------------------------------|
| switch between <br>Keyboard-Input <br>and Midicontrolle-Input | triggered |                           |                               |

### General

| **InputName**                 | Type      | **Implemented <br>with Midi** | **Implemented <br>with Keyboard** | Keyboard mapping |
|-------------------------------|-----------|-------------------------------|-----------------------------------|------------------|
| Reload GameSettings           | triggered |                               | x                                 | Ctrl + r         |
| Reset GameSettings to default | triggered |                               | x                                 | Ctrl + q         |
