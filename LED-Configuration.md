### LED Configuration
> Below is the configuration and routing I used for the XKeys LEDs
>
> To make installation easier I made 3 strips and did not cut out each Xkeys LEDs,
> because of this there are going to be leds that do not line up with the keys and will not be used.
> These LEDs are skipped in the software, you can reconfigure the LEDs in software or follow my routing.

- First strip is used to light up the logo - 6 Pixels
- Second strip is the top XKeys 1-8.       - 25 Pixels (including gaps)
- Third is for the bottom XKeys 9-16       - 25 Pixels (including gaps)

> Note: both XKey strips use "gap" LEDs at the beginning of the strip to help with wiring, and lining up the strip with the switches.
> I Suggest testing the strips before covering them to make sure they are lined up properly, you may even want to test them before cutting them so they will line up correctly.

#### Total LED Count: 56 Pixels

| LED Range | Function | Count | Description |
|-----------|----------|-------|-------------|
| 0-5       | Logo     | 6     | Project logo illumination |
| 6-55      | XKey LEDs| 50    | Status indicators for XKeys |

### XKey LED Mapping
*Each XKey has 2 status LEDs*

| XKey | First LED | Second LED | Executor Range |
|------|-----------|------------|----------------|
| 1    | 7         | 8          | 291 |
| 2    | 10        | 11         | 292 |
| 3    | 13        | 14         | 293 |
| 4    | 16        | 17         | 294 |
| 5    | 20        | 21         | 295 |
| 6    | 23        | 24         | 296 |
| 7    | 26        | 27         | 297 |
| 8    | 29        | 30         | 298 |
| 9    | 32        | 33         | 191 |
| 10   | 35        | 36         | 192 |
| 11   | 38        | 39         | 193 |
| 12   | 41        | 42         | 194 |
| 13   | 45        | 46         | 195 |
| 14   | 48        | 49         | 196 |
| 15   | 51        | 52         | 197 |
| 16   | 54        | 55         | 198 |

**Note:** Pixels 9, 12, 15, 18, 19, 22, 25, 28, 31, 34, 37, 40, 43, 44, 47, 50, 53, are used as spacers/gaps between XKey groups.
