# Wiring Diagrams

## Key plate wiring
- The keyboard matrix is wired to a Teensy 4.0, below you will find the wiring for the key switches, the pin assignments page will show you a table of the pins to use on the Teensy 4.0. I used a breakout board for the Teensy 4.0 as I had it laying around already. 
![matrix_wiring](https://github.com/stagehandshawn/EvoCmdWing/blob/main/help_files/EvoCmgWing_keyplate_wiring_diagram.png)
![matrix_wiring](https://github.com/stagehandshawn/EvoCmdWing/blob/main/images/matrix_led_uncovered.png)

# Top plate wiring

## Encoders
- [[Pin Assignments]]
### Prepare
 - Prepare the encoder mount by installing the heat set inserts into the mounts, it is designed so that the M3 screws will screw into the insert opposite the side they are pressed in, this will eliminate the chance that they pull out when we torque down the mount.

- Each encoder will have mounting pins on the bottom, grab a pair of flush or side cutters and bend the pins outwards a little and cut them so that the bottom of the encoder will sit flush against the encoder mount.

- Install all 5 and 8 encoders into their mounting locations.
  - There are 3 pins on one side of the encoder and 2 on the other, the side with 2 pins should be facing down toward the faders. The 3 pins should be facing the top.

- Insert a M3x20 screw into each location on the top plate and screw the mount down, ensure that all encoders are in the correct orientation.



### Wiring Encoder Pins
***
**Looking from the back with the 3 pins facing up the pins are** **`Pin 2 | GND | Pin 1`**

![encoder_close](https://github.com/stagehandshawn/EvoCmdWing/blob/main/images/encoders_lower_2.png)

### Ground Bus bar
 - There are 2 ground bus bars, one connects the center pins on top (encoder) and the other connects one of the 2 switch pins (pick one)

1. Cut 2 sections of bare copper wire the length of each encoder mount.
2. Bend each center pin on the top and one of the pins on the bottom of the encoder up a little.
3. Use helping hands to hold the Top Plate up.
4. Add flux to each pin and then tin each pin with solder.
5. Measure out where the first GND pin will meet the copper wire and add some flux and tin the copper wire.
6. With a glove on or using another helping hand align the bare copper wire with the encoders, solder the first GND to the copper wire, the copper wire will get very hot very quickly so be careful.
7. Cut some heat shrink the length from GND pin to the next GND pin and slide it on.
8. Repeat this process while keeping the bare wire as straight as possible.
9. Once finished with the bus bar cut excess bare wire if needed.

### Encoder pins
- Starting from the top right of the Top Plate (encoder 1) we will wire each 2 pins of the encoder data lines. all encoder wiring should exit the left of the Top Plate so when turned over they are just above the location of the Teensy.
- Remember the far right pin is Pin 1 of each encoder

- The extra length of wire should be about as long as the height of the top plate for installation.

![encoder_wire_length](https://github.com/stagehandshawn/EvoCmdWing/blob/main/images/encoders_all_top.png)

- Solder the wire onto the pin and add heat shrink if you want.

- For the encoder buttons (the 2 pins on the bottom of the encoder, repeat this process for each encoder pin that is not wired to the GND bar.

> Tip: Use as many different colors as you can and keep track of the current XH connector you are wiring for, once you have the number of wires to complete a connector, clean the wires up and cut them all at once nice and flush then crimp and add connector, use a sharpie to label the connector.

- Make sure after soldering and routing the wires that all pins and bus bars are as flat against the encoder as possible, this will make closing the top plate easier.

## Teensy Breakout instructions coming soon for now I have a reference picture of how I routed the wiring.
- I used jst-XH connectors to route the wires to the Teensy but you will notice I also used this prototype board for connecting my LED strip to my 12v power input.
- There are many mounting location if you want to separate the LED power from the Teensy prototype board.

![teensy41](https://github.com/stagehandshawn/EvoCmdWing/blob/main/images/teensy4.1_board_1.jpg)

## Power 
- I am using a 12v input using a female barrel connector.
- I have a 12v to 5v dc-to-dc converter as the LEDs are 12v powered.
- You can route power (5v) from the converter to the USB hub to power both Teensys.
 - WARNING - cut the power connector from the USB-B breakout board so you do not back feed your computer with 5v power. Or use diodes to block any back feeding.
- See photos below, the converter is in the center
- I did initially have success in running the whole project off of USB power and connecting an step up converter to 12v to power the LEDs, I went with the 12v power to make sure that I didn't pull too much power from USB 2.0 ports, the power usage is borderline for USB 2.0 spec.
- You may opt for separating the USB power for the Teensys and running a separate 12v for the LEDS, so that you are not required to also have a 12v power supply to use the control surface, only when you want to use the LEDs, you will still ned a common ground for the LEDS.

**Cut Power lead to the USB-B breakout**

<img src="https://raw.githubusercontent.com/stagehandshawn/EvoCmdWing/main/images/dc_dc_coverter.png" alt="DC-DC Converter" width="45%">
<img src="https://raw.githubusercontent.com/stagehandshawn/EvoCmdWing/main/images/usb_b_nopower.png" alt="USB-B No Power" width="45%">

## USB
- You can use a usb hub breakout board to connect both Teensys together and use just one USB output.
- If you prefer you can use one of the extra D-Type cutouts to run a second USB and have separate outputs.

## Leds
- The leds are 12v so you will need to run 12v and ground plus Pin 10 from the Teensy 4.1 to them.

### Logo Leds (0-5)
 - The first 6 leds are to illuminate the logo section, you can cut 6 leds out and solder a 3 wire lead to each side. The data only runs one direction so make sure you run the 12v, gnd, and data (Pin 10) to the correct side.
 - Leave more wire on the output side to be run to the Xkey leds.
 - you should use connectors for the wire runs so you can work with them apart and connect them later.
 - You can then affix this to the Logo Holder and have the wire leads sticking out of the opening, then screw the logo holder into place
 - These leds will shine through the Logo inserts you printed out and placed inside of the logo cutout of the top plate.

### XKey leds
 - These leds will be connected to the output of the logo leds.
 - The Xkey leds are first ran from Xkey 1 to Xkey 8 (from right to left looking at the back of the keys) in one strip. There are 2 leds for each of the shine through windows on the key switches.
 - The led strip will run under the bare copper runs we ran for our columns, this will hold them in place.
 - The first led in this run is not used, we skip it to allow us to have room to place the leds directly in the key switch window so the first switch will start at the second led of this strip.
 - Once you have skipped the first led the next 2 should line up with the first Xkey, and then run them to the end of Xkey 8, the firmware skips the appropriate leds (including the gap of 2 after Xkey4) so that only the leds lined up will illuminate. 
 - Once the strip is lined up properly you can cut at the end of the strip BUT YOU MUST leave one additional led at the end (this allows us to keep the strip in place and this led will be skipped in software)
 - You can now solder on the wire to reach to the beginning of Xkey 9. Once again you will skip one led and place the second and third leds into the shine through windows of XKey 9, then you can run the rest of the strip to the end of the XKeys leaving an led at the end so you can better attach the strip.
 - You can test that the leds line up by powering on the EvoCmdWing, you will see a rainbow effect at boot, or you can connect to the GMA3 run the plugin and populate all Xkeys with different color sequences and check that they line up.
 - If everything looks good you can use some gaff tape to hold it all together.

![led1](https://github.com/stagehandshawn/EvoCmdWing/blob/main/images/matrix_led_close.png)




# More to come...
- For now checkout the included pictures in `/images/`