# realme Buds T300 Bluetooth protocol

Notes from a Bluetooth log of the official Android app, with firmware 1.1.0.062. Unofficial and incomplete. All numbers are hexadecimal unless they say otherwise.

## Connection

Bluetooth Classic, RFCOMM channel 10 (decimal), Serial Port Profile:

```
00001101-0000-1000-8000-00805f9b34fb
```

## Packets

Example, noise cancelling on:

```
AA | 0A | 00 00 | 04 04 | 7D | 03 00 | 01 01 08
start length      command seq  data     data
                                length
```

- **Length** counts every byte after itself. If its top bit is set, a second byte follows with the higher bits.
- **Command** and **data length** are stored low byte first.
- **Seq** is a number you choose. The reply repeats it.
- A **reply** uses the command + `8000`. Its first data byte is a status, and `00` means success.

## Reading

The replies below leave out the status byte.

| Command | Data | Reply |
|---|---|---|
| `0105` firmware | none | text |
| `0106` battery | none | count, then `id level` for each. Id: `01` left, `02` right, `03` case. The level is in percent, and its top bit means charging. |
| `0108` touch controls | `0E 01 03 04 05 06 0B 0C 08 0D 11 1F 1A 1B 00` | count, then `side 01 gesture action` for each |
| `010C` noise control | `01 01` | `01 01 mode` |
| `010C` modes the gesture switches between | `02 01` | `02 01 modes` |
| `010D` feature | `01 feature` | `01 feature state` |
| `010F` equaliser | none | preset |
| `0110` volume enhancer | none | `01` on, `00` off |
| `0200` list of events | none | count, then the event ids |

## Changing

| Command | Data |
|---|---|
| `0201` get told about an event | `event` |
| `0401` touch control | `01 side 01 gesture action` |
| `0403` feature | `feature state` |
| `0404` noise control | `01 01 mode` |
| `0404` modes the gesture switches between | `02 01 modes` |
| `0406` equaliser | `preset` |
| `0407` volume enhancer | `01` on, `00` off. Not in the log, taken from realme-t300-controls. |

Events arrive as command `0204`.

## Values

**Noise control mode:** `08` noise cancelling, `01` off, `02` transparency. For the gesture, add the modes together: `0B` is all three.

**Equaliser preset:** `00` Balanced, `01` Bass Boost+, `02` Clear Vocals, `03` Pure Bass

**Feature:** `06` game mode, `1B` spatial audio, `26` find my phone

**Side:** `01` left, `02` right

**Gesture:** `02` double tap, `03` triple tap, `04` touch and hold

**Action:**

| Code | Action |
|---|---|
| `00` | None |
| `01` | Play / pause |
| `04` | Voice assistant |
| `05` | Previous track |
| `06` | Next track |
| `08` | Switch noise control |
| `0B` | Volume up |
| `0C` | Volume down |
| `0D` | Switch devices |
| `11` | Game mode |
