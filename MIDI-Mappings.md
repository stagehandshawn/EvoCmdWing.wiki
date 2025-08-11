## MIDI Configuration

### Attribute Encoders Mappings
- These are the mappings you will use with Pro Plugins Midi Encoders Plugin
- Use Mode 3

| Encoder | Function   | Channel | CC/Note      |
|---------|-----------|-------------|-----------|
| 1       | Rotate    | 1           | CC 1
| 2       | Rotate    | 1           | CC 2
| 3       | Rotate    | 1           | CC 3
| 4       | Rotate    | 1           | CC 4
| 5       | Rotate    | 1           | CC 5
|         |           |             | 
| 1       | Press    | 1           | Note 1
| 2       | Press    | 1           | Note 2
| 3       | Press    | 1           | Note 3
| 4       | Press    | 1           | Note 4
| 5       | Press    | 1           | Note 5
|         |          |             | 
| Flip    | Press    | 1           | Note 14



### XKey Encoders Mappings

- MIDI is configured automatically for the XKey Encoders
- Below is a reference to the Midi mappings used by EvoCmdWing

| Channel | Direction | Purpose | CC/Note Range |
|---------|-----------|---------|---------------|
| 1       | Output    | Encoder values and button presses | CC 6-13, Notes 1-14 |
| 2       | Input     | XKey status and RGB data | CC 1-64 |
| 3       | Input     | Page change notifications | CC 1 |

### MIDI Mapping Details

**Outgoing (Channel 1):**
- Encoders 6-13: Send CC 6-13 (fader values)
- All buttons: Send Note On/Off 1-14

**Incoming (Channel 2):**
- XKey Status: CC 1-16 (0=empty, 65=off, 127=on)
- XKey RGB: CC 17-64 (3 CCs per XKey for R,G,B values)

**Incoming (Channel 3):**
- Page Changes: CC 1 (page number 1-127)