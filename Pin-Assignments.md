# Teensy 4.1 Encoders and Buttons Pin Assignments - EvoCmdWing

## Overview
The EvoCmdWing uses a Teensy 4.1 mcu to manage 13 encoders with buttons, Inner/outter toggle, NeoPixel LEDs, and MIDI communication for the grandma3. A Teensy 4.0 is used for the custom keyboard. 

## Encoder Pin Assignments

### Attribute Encoders (1-5)

| Encoder | Pin A | Pin B | Button Pin |
|---------|-------|-------|------------|
| 1       | 0     | 1     | 28         |
| 2       | 2     | 3     | 29         |
| 3       | 4     | 5     | 30         |
| 4       | 6     | 7     | 31         |
| 5       | 8     | 9     | 32         |

### XKey Encoders (6-13) 
*Mapped to grandMA3 XKeys 1-8 (Executors 291-298)*

| Encoder | Pin A | Pin B | Button Pin |
|---------|-------|-------|------------|
| 6       | 11    | 12    | 33         |
| 7       | 14    | 15    | 34         |
| 8       | 16    | 17    | 35         |
| 9       | 18    | 19    | 36         |
| 10      | 20    | 21    | 37         |
| 11      | 22    | 23    | 38         |
| 12      | 24    | 25    | 39         |
| 13      | 26    | 27    | 40         |

## Attribute Encoder Inner/Outter Toggle and NeoPixel

| Pin | Function | MIDI Note | Description |
|-----|----------|-----------|-------------|
| 41  | Inner/Outer Toggle | 14 | Switches encoder functions between inner/outer ring. This is a pull-down pin so connect one leg to ground and the other to pin 41 |
| 13  | Button LED || Status LED for Inner/Outer encoder mode. The negative leg (cathode) will attach to a convenient ground location and the positive leg (anode) to pin 41 through a resistor (1kohm or so) depending on brightness level you want, without a resistor the led may burn out. |
| 10  | NeoPixel || XKey Appearance and Executor Status|

## Keyboard Matrix Pin Assignments - Teensy 4.0

### Column Pins

| Column # | Teensy 4.0 Pin |
|----------|----------------|
| 0        | 0              |
| 1        | 1              |
| 2        | 2              |
| 3        | 3              |
| 4        | 4              |
| 5        | 5              |
| 6        | 6              |
| 7        | 7              |
| 8        | 8              |
| 9        | 9              |
| 10       | 10             |
| 11       | 11             |
| 12       | 12             |
| 13       | 14             |

### Row Pins

| Row # | Teensy 4.0 Pin |
|-------|----------------|
| 0     | 15             |
| 1     | 16             |
| 2     | 17             |
| 3     | 18             |
| 4     | 19             |
| 5     | 20             |
| 6     | 21             |
| 7     | 22             |
| 8     | 23             |
| 9     | 24             |

> Pin 24 is located on the bottom of the Teensy 4.0
>
> You can solder a wire lead onto the pad and run it to an unused header if using the Teensy 4.0 breakout